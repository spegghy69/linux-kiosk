---
title: "Debian 13 Kiosk Configuration Guide (celeste)"
document_type: "ai-reusable-runbook"
schema_version: "1.1"
language: "en"
target_host:
  hostname: "celeste"
  os: "Debian 13 (Trixie) amd64 minimal"
  ram: "2GB"
  storage: "SATA SSD Crucial/Micron, single ext4 partition (no LVM, no LUKS)"
  input: "local mouse and keyboard"
  timezone: "Europe/Rome (CET/CEST)"
services:
  kiosk_user: "kiosk"
  helper_user: "aiuto"
  kiosk_unit: "/etc/systemd/system/kiosk.service"
  kiosk_script: "/usr/local/bin/start-kiosk.sh"
  kiosk_url_file: "/etc/kiosk/url"
  chromium_policy: "/etc/chromium/policies/managed/kiosk.json"
  vnc_bind: "127.0.0.1:5900 (wayvnc, via SSH tunnel only)"
  helper_tty: "tty2 (Ctrl+Alt+F2, autologin user aiuto)"
  helper_script: "/usr/local/bin/menu-aiuto"
  helper_sudoers: "/etc/sudoers.d/aiuto"
  admin_tty: "tty3 (Ctrl+Alt+F3)"
vpn:
  type: "WireGuard on-demand (disabled at boot)"
  opnsense_instance: "wg_kiosk"
  listen_port_udp: 51821
  tunnel_subnet: "10.98.0.0/24"
  opnsense_tunnel_ip: "10.98.0.1/24"
  kiosk_tunnel_ip: "10.98.0.2/32"
  admin_networks:
    - "192.168.1.0/24"
    - "192.168.241.0/24"
  inbound_from_kiosk_policy: "Block any on WG_KIOSK interface (one-way stateful isolation)"
placeholders:
  - "nomeutente"
  - "CHIAVE_PUBBLICA_ISTANZA_WG_KIOSK"
  - "IP_PUBBLICO_OPNSENSE"
  - "https://esempio.it"
---

# Debian 13 Kiosk Configuration Guide (`celeste`)

## Reuse Instructions for Another AI

- Treat this file as the desired state and complete runbook for the `celeste` workstation.
- Before proposing changes to scripts, `systemd` units, Chromium policies, `sudoers` rules, or OPNsense firewall rules, preserve the architectural constraints listed below.
- Replace the placeholders listed in the YAML frontmatter (`nomeutente`, `CHIAVE_PUBBLICA_ISTANZA_WG_KIOSK`, `IP_PUBBLICO_OPNSENSE`, `https://esempio.it`) when generating ready-to-run commands.
- Run all system commands as `root` (`su -` or with `sudo`).

### Constraints and Established Decisions

- **Hardware**: older laptop with **2 GB of RAM** and a healthy SATA SSD (`ext4` without LVM and without disk encryption, so it boots unattended without a passphrase after power cuts).
- **Minimal graphics stack**: `cage` (Wayland) + `chromium` in `--kiosk --incognito` on `tty1`, with `seatd` and `zram-tools`; no full desktop environment.
- **Translation policy**: disabled via `/etc/chromium/policies/managed/kiosk.json` (`"TranslateEnabled": false`), not via CLI flags.
- **Remote screen assistance**: `wayvnc -r 127.0.0.1 5900` started inside the `kiosk` session, never exposed on LAN or WAN; reachable only over an SSH tunnel (`ssh -L 5900:127.0.0.1:5900`).
- **Local menu**: on `tty2` (`Ctrl+Alt+F2`), the passwordless `aiuto` user logs in automatically with `/usr/local/bin/menu-aiuto` (`dialog`) as its login shell, SSH disabled (`DenyUsers aiuto`), and `sudo` restricted strictly to the commands listed in `/etc/sudoers.d/aiuto`. `tty3` (`Ctrl+Alt+F3`) stays free for admin login.
- **Remote networking**: Tailscale removed; dedicated WireGuard instance `wg_kiosk` on OPNsense (`10.98.0.1/24`, UDP `51821`) separated from the home site-to-site VPN (`192.168.1.0/24` and `192.168.241.0/24`). On the kiosk, `wg-quick@wg0` stays disabled at boot and is started/stopped on demand. On OPNsense, the `WG_KIOSK` interface blocks any new connection initiated by the kiosk (`Block in any -> any`).

---

## 1. USB Drive Preparation and Debian 13 Installation

1. Write the `debian-13-amd64-netinst.iso` image to a USB drive:
   - **On Windows with Rufus**: select the USB drive and ISO, set **MBR** (*BIOS or UEFI*) or **GPT** (*UEFI non CSM*) depending on the laptop, click **START**, and choose **Write in DD Image mode**.
   - **On Linux**:

```bash
sudo dd if=~/Scaricati/debian-13-amd64-netinst.iso of=/dev/sdX bs=4M status=progress conv=fsync
```

2. **Disk partitioning**:
   - Choose **Guided - use entire disk** on the internal SSD (no LVM and no encryption, so the kiosk boots back up unattended after sudden power loss).
   - Select **All files in one partition** with the **`ext4`** filesystem (plus the swap partition created by the installer).
3. **Software selection**:
   - Uncheck all desktop environments.
   - Keep only **SSH server** and **standard system utilities** checked.

---

## 2. Base Configuration, Admin User, and CET/CEST Timezone

1. Log in as `root` (`su -`), install `sudo`, and add your admin user to the `sudo` group (replace `nomeutente` with your actual username):

```bash
apt update && apt install -y sudo
usermod -aG sudo nomeutente
```

2. Set the Italian timezone (`Europe/Rome`, which automatically switches between `CET` and `CEST`) and enable NTP sync:

```bash
apt install -y systemd-timesyncd
timedatectl set-timezone Europe/Rome
timedatectl set-ntp true
timedatectl status
```

3. *(Optional, to reduce SSD writes)* Add `noatime` to the mount options of `/` in `/etc/fstab`.

---

## 3. `kiosk` User, Graphics Packages, and Chromium Policy

1. Create the dedicated passwordless user and install the minimal packages (`cage`, `chromium`, `seatd`, `zram-tools`, `wayvnc`):

```bash
adduser --disabled-password --gecos "" kiosk
apt install -y cage chromium seatd zram-tools wayvnc
groupadd -f seat
usermod -aG seat,video,input,render kiosk
systemctl enable --now seatd.service
loginctl enable-linger kiosk
```

2. Store the public URL in `/etc/kiosk/url` with world-readable permissions (so the diagnostics menu under `aiuto` can read it too):

```bash
mkdir -p /etc/kiosk
echo "https://esempio.it" > /etc/kiosk/url
chmod 644 /etc/kiosk/url
```

3. Disable the Chromium translation prompt via managed policy:

```bash
mkdir -p /etc/chromium/policies/managed
tee /etc/chromium/policies/managed/kiosk.json >/dev/null <<'EOF'
{
  "TranslateEnabled": false
}
EOF
chmod 644 /etc/chromium/policies/managed/kiosk.json
```

---

## 4. Kiosk + `wayvnc` Startup Script and `systemd` Service

1. Create `/usr/local/bin/start-kiosk.sh`: it starts `wayvnc` bound only to `127.0.0.1:5900` (with visible cursor `-r`), waits up to 45 seconds for DNS resolution of the host in `/etc/kiosk/url`, and execs Chromium fullscreen:

```bash
tee /usr/local/bin/start-kiosk.sh >/dev/null <<'EOF'
#!/usr/bin/env bash
set -euo pipefail

URL="$(head -n1 /etc/kiosk/url | tr -d '\r\n')"
HOST="$(printf '%s\n' "$URL" | sed -E 's#^[a-zA-Z]+://([^/:?#]+).*#\1#')"

wayvnc -r 127.0.0.1 5900 &
VNC_PID=$!
trap 'kill "$VNC_PID" 2>/dev/null || true' EXIT

for _ in $(seq 1 45); do
  if getent ahosts "$HOST" >/dev/null 2>&1; then
    break
  fi
  sleep 1
done

exec /usr/bin/chromium \
  --kiosk \
  --noerrdialogs \
  --disable-infobars \
  --no-first-run \
  --incognito \
  "$URL"
EOF
chmod 755 /usr/local/bin/start-kiosk.sh
```

2. Mask `getty@tty1.service` and create `/etc/systemd/system/kiosk.service` (without waiting for `network-online.target`, since the startup script already handles the DNS wait):

```bash
systemctl mask getty@tty1.service

KIOSK_UID=$(id -u kiosk)
tee /etc/systemd/system/kiosk.service >/dev/null <<EOF
[Unit]
Description=Browser Kiosk (cage + Chromium)
After=systemd-user-sessions.service seatd.service
Requires=seatd.service
Conflicts=getty@tty1.service

[Service]
Type=simple
User=kiosk
Group=kiosk
SupplementaryGroups=seat video input render
PAMName=login
TTYPath=/dev/tty1
TTYReset=yes
TTYVHangup=yes
TTYVTDisallocate=yes
StandardInput=tty-fail
StandardOutput=journal
StandardError=journal
UtmpIdentifier=tty1
UtmpMode=user
Environment=XDG_RUNTIME_DIR=/run/user/${KIOSK_UID}
Environment=WLR_LIBINPUT_NO_DEVICES=1
Environment=LIBSEAT_BACKEND=seatd
ExecStart=/usr/bin/cage -s -- /usr/local/bin/start-kiosk.sh
Restart=always
RestartSec=3

[Install]
WantedBy=graphical.target
EOF

systemctl daemon-reload
systemctl enable --now kiosk.service
systemctl set-default graphical.target
```

---

## 5. Boot-Time Optimization and Power Button Handling

1. Lower the GRUB menu timeout to 1 second:

```bash
sed -i 's/^GRUB_TIMEOUT=.*/GRUB_TIMEOUT=1/' /etc/default/grub
update-grub
```

2. Disable network wait services and mask `upower.service` (keeping `apparmor.service` enabled):

```bash
systemctl disable --now NetworkManager-wait-online.service systemd-networkd-wait-online.service 2>/dev/null || true
systemctl mask upower.service
```

3. Trim `initramfs` so it includes only hardware modules needed by this laptop:

```bash
sed -i 's/^MODULES=most/MODULES=dep/' /etc/initramfs-tools/initramfs.conf
update-initramfs -u
```

4. Configure the physical power button for a clean shutdown and ignore lid-close events:

```bash
mkdir -p /etc/systemd/logind.conf.d
tee /etc/systemd/logind.conf.d/kiosk-power.conf >/dev/null <<'EOF'
[Login]
HandlePowerKey=poweroff
HandlePowerKeyLongPress=poweroff
HandleLidSwitch=ignore
EOF
systemctl restart systemd-logind
```

---

## 6. Isolated On-Demand WireGuard (`wg_kiosk` to OPNsense)

### OPNsense Side (on the instance with a public IP)

1. **VPN -> WireGuard -> Instances -> `+`**:
   - **Name**: `wg_kiosk`
   - **Listen Port**: `51821` (separate from the home site-to-site VPN)
   - **Tunnel Address**: `10.98.0.1/24`
   - Save and note the instance **Public Key**.
2. **VPN -> WireGuard -> Peers -> `+`**:
   - **Name**: `celeste-kiosk`
   - **Public Key**: contents of `/etc/wireguard/kiosk.pub`
   - **Allowed IPs**: `10.98.0.2/32`
   - Assign the peer to `wg_kiosk` and save.
3. **Interfaces -> Assignments**: assign the new `wgX` interface as `WG_KIOSK` and enable it (with no static IP or gateway).
4. **Firewall rules**:
   - On **`WAN`**: `Pass`, protocol `UDP`, destination `WAN address`, port `51821`.
   - On **`WG_KIOSK`**: `Block`, direction `in`, protocol `any`, source `any`, destination `any` (blocks any connection initiated by the kiosk; the *stateful* firewall only lets return traffic for your SSH sessions pass).
   - On your **LAN / admin VPN**: `Pass`, protocol `TCP`, source IP of your admin PC, destination `10.98.0.2`, port `22`.
   - On the peer OPNsense of the site-to-site tunnel (if connecting from the second network as well): add `10.98.0.0/24` to the remote peer's `Allowed IPs`.

### Kiosk Side (`celeste`)

1. Install `wireguard-tools`, generate the keypair, and create `/etc/wireguard/wg0.conf` while keeping the tunnel **disabled at boot**:

```bash
apt install -y wireguard-tools
umask 077
wg genkey | tee /etc/wireguard/kiosk.key | wg pubkey > /etc/wireguard/kiosk.pub
cat /etc/wireguard/kiosk.pub

PRIVKEY=$(cat /etc/wireguard/kiosk.key)
tee /etc/wireguard/wg0.conf >/dev/null <<EOF
[Interface]
Address = 10.98.0.2/32
PrivateKey = ${PRIVKEY}

[Peer]
PublicKey = CHIAVE_PUBBLICA_ISTANZA_WG_KIOSK
Endpoint = IP_PUBBLICO_OPNSENSE:51821
AllowedIPs = 192.168.1.0/24, 192.168.241.0/24
PersistentKeepalive = 25
EOF
chmod 600 /etc/wireguard/wg0.conf
systemctl disable wg-quick@wg0
```

2. Create the helper scripts `/usr/local/bin/vpn-on` and `/usr/local/bin/vpn-off`:

```bash
tee /usr/local/bin/vpn-on >/dev/null <<'EOF'
#!/usr/bin/env bash
systemctl start wg-quick@wg0 && wg show wg0
EOF

tee /usr/local/bin/vpn-off >/dev/null <<'EOF'
#!/usr/bin/env bash
systemctl stop wg-quick@wg0 && echo "WireGuard disattivato"
EOF

chmod 755 /usr/local/bin/vpn-on /usr/local/bin/vpn-off
```

---

## 7. `dialog` Support Menu on `tty2` (Passwordless `aiuto` User)

1. Install `dialog`, create the `aiuto` user with the menu script as its login shell, and deny SSH access for it:

```bash
apt install -y dialog
adduser --disabled-password --gecos "" --shell /usr/local/bin/menu-aiuto aiuto

tee /etc/ssh/sshd_config.d/aiuto.conf >/dev/null <<'EOF'
DenyUsers aiuto
EOF
systemctl reload ssh
```

2. Create `/usr/local/bin/menu-aiuto` (enable or disable items by removing or adding `#` in the `OPZIONI` array):

```bash
tee /usr/local/bin/menu-aiuto >/dev/null <<'EOF'
#!/usr/bin/env bash
trap '' INT QUIT TSTP

export DIALOGRC=/etc/dialogrc

OPZIONI=(
  "spegni" "Spegni il computer"
  "riavvia" "Riavvia il computer"
  "rete" "Diagnostica di rete"
  "vpn_on" "Attiva assistenza remota (WireGuard)"
  "vpn_off" "Disattiva assistenza remota (WireGuard)"
  # "kiosk_restart" "Riavvia schermata kiosk"
)

mostra_rete() {
  local ips gw url host dns_res wg_stato report

  ips="$(ip -4 -brief addr show scope global | awk '{printf "  %s: %s\n", $1, $3}')"
  [[ -z "$ips" ]] && ips="  Nessun IP assegnato"

  gw="$(ip -4 route show default | awk '{print $3 " (su " $5 ")"}' | head -n1)"
  [[ -z "$gw" ]] && gw="Assente"

  url="$(head -n1 /etc/kiosk/url 2>/dev/null | tr -d '\r\n')"
  host="$(printf '%s\n' "$url" | sed -E 's#^[a-zA-Z]+://([^/:?#]+).*#\1#')"

  if [[ -n "$host" ]] && getent ahosts "$host" >/dev/null 2>&1; then
    dns_res="OK ($host)"
  elif [[ -n "$host" ]]; then
    dns_res="ERRORE ($host)"
  else
    dns_res="URL non configurato"
  fi

  if ip link show wg0 >/dev/null 2>&1; then
    wg_stato="Attiva (wg0)"
  else
    wg_stato="Spenta"
  fi

  report="$(printf "Indirizzi IP:\n%s\n\nGateway: %s\nDNS kiosk: %s\nWireGuard: %s\n" \
    "$ips" "$gw" "$dns_res" "$wg_stato")"

  dialog --title "Diagnostica di rete" --ok-label "OK" \
    --msgbox "$report" 14 64
}

esegui_azione() {
  case "$1" in
    spegni)
      if dialog --title "Conferma" --yes-label "Sì" --no-label "No" \
        --yesno "Vuoi spegnere il computer?" 7 42; then
        clear
        exec sudo /usr/bin/systemctl poweroff
      fi
      ;;
    riavvia)
      if dialog --title "Conferma" --yes-label "Sì" --no-label "No" \
        --yesno "Vuoi riavviare il computer?" 7 42; then
        clear
        exec sudo /usr/bin/systemctl reboot
      fi
      ;;
    rete)
      mostra_rete
      ;;
    vpn_on)
      output="$(sudo /usr/local/bin/vpn-on 2>&1)"
      dialog --title "Assistenza remota" --ok-label "OK" \
        --msgbox "${output:-WireGuard attivo.}" 12 64
      ;;
    vpn_off)
      output="$(sudo /usr/local/bin/vpn-off 2>&1)"
      dialog --title "Assistenza remota" --ok-label "OK" \
        --msgbox "${output:-WireGuard disattivato.}" 8 50
      ;;
    kiosk_restart)
      sudo /usr/bin/systemctl restart kiosk.service
      dialog --title "Kiosk" --ok-label "OK" \
        --msgbox "Schermata kiosk riavviata." 7 42
      ;;
  esac
}

while true; do
  scelta="$(dialog --clear \
    --backtitle "Postazione Kiosk - Ctrl+Alt+F1 per tornare al browser" \
    --title "Menu Assistenza" \
    --nocancel \
    --ok-label "Seleziona" \
    --menu "Usa le frecce Su/Giu e premi Invio:" \
    15 60 7 \
    "${OPZIONI[@]}" \
    3>&1 1>&2 2>&3)" || continue

  esegui_azione "$scelta"
done
EOF
chmod 755 /usr/local/bin/menu-aiuto
bash -n /usr/local/bin/menu-aiuto
```

3. Configure minimal permissions in `/etc/sudoers.d/aiuto` and autologin on `tty2` (`Ctrl+Alt+F2`; `tty3` on `Ctrl+Alt+F3` stays available for admin login):

```bash
tee /etc/sudoers.d/aiuto >/dev/null <<'EOF'
aiuto ALL=(root) NOPASSWD: /usr/bin/systemctl poweroff, /usr/bin/systemctl reboot, /usr/local/bin/vpn-on, /usr/local/bin/vpn-off
EOF
chmod 440 /etc/sudoers.d/aiuto
visudo -cf /etc/sudoers.d/aiuto

mkdir -p /etc/systemd/system/getty@tty2.service.d
tee /etc/systemd/system/getty@tty2.service.d/autologin.conf >/dev/null <<'EOF'
[Service]
ExecStart=
ExecStart=-/sbin/agetty --autologin aiuto --noclear %I $TERM
EOF
systemctl daemon-reload
systemctl restart getty@tty2.service
```

---

## 8. Daily Operations and Remote Support

- **Change the kiosk URL** (via SSH):

```bash
echo "https://nuovo-sito.it" | sudo tee /etc/kiosk/url
sudo chmod 644 /etc/kiosk/url
sudo systemctl restart kiosk.service
```

- **Enable remote support and connect over SSH + VNC**:
  1. On the laptop, press `Ctrl+Alt+F2` -> **Attiva assistenza remota (WireGuard)** (then `Ctrl+Alt+F1` to return to the browser).
  2. From the admin PC:

```bash
ssh -L 5900:127.0.0.1:5900 nomeutente@10.98.0.2
```

  3. Connect your VNC client to `127.0.0.1:5900`.
  4. When finished, bring the tunnel down with `sudo vpn-off` over SSH or from the menu on `tty2`.

- **Remove Tailscale** (if installed previously):

```bash
tailscale logout
systemctl disable --now tailscaled
apt purge -y tailscale
apt autoremove -y
rm -rf /var/lib/tailscale /etc/default/tailscaled /etc/apt/sources.list.d/tailscale.list /usr/share/keyrings/tailscale-archive-keyring.gpg
apt update
```

---

## 9. Post-Reboot Verification and Quick Troubleshooting

### Quick checks after `reboot`

```bash
timedatectl status
systemctl status seatd.service kiosk.service getty@tty2.service --no-pager
systemctl is-enabled wg-quick@wg0 || true
ss -tlnp | grep 5900
cat /etc/chromium/policies/managed/kiosk.json
systemd-analyze
```

Expected values:
- `Time zone: Europe/Rome` and `System clock synchronized: yes`.
- `seatd.service`, `kiosk.service`, and `getty@tty2.service` reported as `active (running)`.
- `wg-quick@wg0` reported as `disabled` until started from `tty2`.
- `wayvnc` listening only on `127.0.0.1:5900` (never on `0.0.0.0:5900`).

### Logs and diagnostics by symptom

- **Black screen or restart loop on `tty1`**:

```bash
journalctl -u kiosk.service -b -n 50 --no-pager
id kiosk
ls -la /run/user/$(id -u kiosk)
sudo -u kiosk env XDG_RUNTIME_DIR=/run/user/$(id -u kiosk) LIBSEAT_BACKEND=seatd /usr/bin/cage -s -- /usr/local/bin/start-kiosk.sh
```

- **DNS error or page failing to load in Chromium**:

```bash
cat /etc/kiosk/url
ip -4 -brief addr show scope global
ip -4 route show default
getent ahosts "$(sed -E 's#^[a-zA-Z]+://([^/:?#]+).*#\1#' /etc/kiosk/url | head -n1)"
```

- **Translation popup still appears**:

```bash
cat /etc/chromium/policies/managed/kiosk.json
pkill -u kiosk chromium || true
systemctl restart kiosk.service
```

- **`aiuto` menu missing on `tty2`**:

```bash
bash -n /usr/local/bin/menu-aiuto
visudo -cf /etc/sudoers.d/aiuto
journalctl -u getty@tty2.service -b -n 30 --no-pager
systemctl restart getty@tty2.service
```

- **WireGuard started, but SSH to `10.98.0.2` does not respond**:

```bash
wg show wg0
journalctl -u wg-quick@wg0 -n 30 --no-pager
ss -tlnp | grep :22
```

  Check that `latest handshake` in `wg show wg0` is recent (under 2 minutes), that the `WAN` UDP `51821` rule on OPNsense allows the handshake through, and that the `Pass` rule to `10.98.0.2:22` is active on the admin interface (while keeping `Block in any -> any` on `WG_KIOSK`).
