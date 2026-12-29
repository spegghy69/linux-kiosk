---
title: "Configurazione Kiosk Debian 13 (celeste)"
document_type: "ai-reusable-runbook"
schema_version: "1.1"
language: "it"
target_host:
  hostname: "celeste"
  os: "Debian 13 (Trixie) amd64 minimal"
  ram: "2GB"
  storage: "SSD SATA Crucial/Micron, ext4 singola partizione (no LVM, no LUKS)"
  input: "mouse e tastiera locali"
  timezone: "Europe/Rome (CET/CEST)"
services:
  kiosk_user: "kiosk"
  helper_user: "aiuto"
  kiosk_unit: "/etc/systemd/system/kiosk.service"
  kiosk_script: "/usr/local/bin/start-kiosk.sh"
  kiosk_url_file: "/etc/kiosk/url"
  chromium_policy: "/etc/chromium/policies/managed/kiosk.json"
  vnc_bind: "127.0.0.1:5900 (wayvnc, solo via tunnel SSH)"
  helper_tty: "tty2 (Ctrl+Alt+F2, autologin utente aiuto)"
  helper_script: "/usr/local/bin/menu-aiuto"
  helper_sudoers: "/etc/sudoers.d/aiuto"
  admin_tty: "tty3 (Ctrl+Alt+F3)"
vpn:
  type: "WireGuard on-demand (disabilitato al boot)"
  opnsense_instance: "wg_kiosk"
  listen_port_udp: 51821
  tunnel_subnet: "10.98.0.0/24"
  opnsense_tunnel_ip: "10.98.0.1/24"
  kiosk_tunnel_ip: "10.98.0.2/32"
  admin_networks:
    - "192.168.1.0/24"
    - "192.168.241.0/24"
  inbound_from_kiosk_policy: "Block any su interfaccia WG_KIOSK (isolamento stateful monodirezionale)"
placeholders:
  - "nomeutente"
  - "CHIAVE_PUBBLICA_ISTANZA_WG_KIOSK"
  - "IP_PUBBLICO_OPNSENSE"
  - "https://esempio.it"
---

# Guida di configurazione Kiosk Debian 13 (`celeste`)

## Istruzioni di riuso per un'altra AI

- Considera questo file come stato desiderato e runbook completo della postazione `celeste`.
- Prima di proporre modifiche a script, unit `systemd`, policy Chromium, regole `sudoers` o firewall OPNsense, rispetta i vincoli architetturali elencati sotto.
- Sostituisci i segnaposto elencati nel frontmatter YAML (`nomeutente`, `CHIAVE_PUBBLICA_ISTANZA_WG_KIOSK`, `IP_PUBBLICO_OPNSENSE`, `https://esempio.it`) quando generi comandi pronti all'esecuzione.
- Tutti i comandi di sistema vanno eseguiti come `root` (`su -` oppure con `sudo`).

### Vincoli e decisioni consolidate

- **Hardware**: portatile datato con **2 GB di RAM** e SSD SATA sano (`ext4` senza LVM e senza cifratura disco, per riavvio autonomo senza passphrase dopo interruzioni di corrente).
- **Stack grafico minimale**: `cage` (Wayland) + `chromium` in `--kiosk --incognito` su `tty1`, con `seatd` e `zram-tools`; nessun ambiente desktop completo.
- **Policy traduzione**: disabilitata tramite `/etc/chromium/policies/managed/kiosk.json` (`"TranslateEnabled": false`), non tramite flag CLI.
- **Assistenza grafica**: `wayvnc -r 127.0.0.1 5900` avviato dentro la sessione di `kiosk`, mai esposto su LAN o WAN; raggiungibile solo tramite tunnel SSH (`ssh -L 5900:127.0.0.1:5900`).
- **Menu locale**: su `tty2` (`Ctrl+Alt+F2`) parte in autologin l'utente `aiuto` senza password, con shell impostata su `/usr/local/bin/menu-aiuto` (`dialog`), senza accesso SSH (`DenyUsers aiuto`) e con `sudo` limitato ai soli comandi autorizzati in `/etc/sudoers.d/aiuto`. `tty3` (`Ctrl+Alt+F3`) resta libero per login amministrativo.
- **Rete remota**: Tailscale rimosso; istanza WireGuard dedicata `wg_kiosk` su OPNsense (`10.98.0.1/24`, UDP `51821`) separata dalla site-to-site domestica (`192.168.1.0/24` e `192.168.241.0/24`). Sul kiosk `wg-quick@wg0` resta disabilitato al boot e viene acceso/spento a richiesta. Su OPNsense l'interfaccia `WG_KIOSK` blocca qualsiasi nuova connessione in ingresso dal kiosk (`Block in any -> any`).

---

## 1. Preparazione chiavetta USB e installazione di Debian 13

1. Scrivi la ISO `debian-13-amd64-netinst.iso` su chiavetta USB:
   - **Da Windows con Rufus**: seleziona chiavetta e ISO, imposta **MBR** (*BIOS o UEFI*) oppure **GPT** (*UEFI non CSM*) in base al portatile, clicca **AVVIA** e scegli **Scrivi in modalità immagine DD**.
   - **Da Linux**:

```bash
sudo dd if=~/Scaricati/debian-13-amd64-netinst.iso of=/dev/sdX bs=4M status=progress conv=fsync
```

2. **Partizionamento del disco**:
   - Scegli **Guidato - usa l'intero disco** sull'SSD interno (senza LVM e senza cifratura, così il kiosk riparte da solo dopo eventuali spegnimenti bruschi).
   - Seleziona **Tutti i file in una partizione** con filesystem **`ext4`** (più la partizione di swap creata dall'installer).
3. **Selezione software**:
   - Deseleziona tutti gli ambienti desktop.
   - Lascia selezionati solo **SSH server** e **standard system utilities**.

---

## 2. Configurazione base, utente amministrativo e orario CET/CEST

1. Entra come `root` (`su -`), installa `sudo` e aggiungi il tuo utente amministrativo al gruppo `sudo` (sostituisci `nomeutente` con il tuo utente reale):

```bash
apt update && apt install -y sudo
usermod -aG sudo nomeutente
```

2. Imposta il fuso orario italiano (`Europe/Rome`, che passa automaticamente tra `CET` e `CEST`) e la sincronizzazione NTP:

```bash
apt install -y systemd-timesyncd
timedatectl set-timezone Europe/Rome
timedatectl set-ntp true
timedatectl status
```

3. *(Opzionale per ridurre le scritture sull'SSD)* Aggiungi `noatime` alle opzioni della partizione `/` in `/etc/fstab`.

---

## 3. Utente `kiosk`, pacchetti grafici e policy Chromium

1. Crea l'utente dedicato senza password e installa i pacchetti minimi (`cage`, `chromium`, `seatd`, `zram-tools`, `wayvnc`):

```bash
adduser --disabled-password --gecos "" kiosk
apt install -y cage chromium seatd zram-tools wayvnc
groupadd -f seat
usermod -aG seat,video,input,render kiosk
systemctl enable --now seatd.service
loginctl enable-linger kiosk
```

2. Salva l'URL pubblico in `/etc/kiosk/url` con permessi di lettura per tutti (così anche la diagnostica di `aiuto` può leggerlo):

```bash
mkdir -p /etc/kiosk
echo "https://esempio.it" > /etc/kiosk/url
chmod 644 /etc/kiosk/url
```

3. Disabilita il popup di traduzione di Chromium tramite policy gestita:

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

## 4. Script di avvio Kiosk + `wayvnc` e servizio `systemd`

1. Crea `/usr/local/bin/start-kiosk.sh`: avvia `wayvnc` in ascolto solo su `127.0.0.1:5900` (con cursore visibile `-r`), attende fino a 45 secondi che il DNS risolva l'host di `/etc/kiosk/url` ed esegue Chromium a schermo intero:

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

2. Maschera `getty@tty1.service` e crea `/etc/systemd/system/kiosk.service` (senza attendere `network-online.target`, perché lo script gestisce già l'attesa DNS):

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

## 5. Ottimizzazione del tempo di avvio e gestione tasto di accensione

1. Riduci il timeout del menu di GRUB a 1 secondo:

```bash
sed -i 's/^GRUB_TIMEOUT=.*/GRUB_TIMEOUT=1/' /etc/default/grub
update-grub
```

2. Disabilita i servizi di attesa di rete e maschera `upower.service` (mantenendo attivo `apparmor.service`):

```bash
systemctl disable --now NetworkManager-wait-online.service systemd-networkd-wait-online.service 2>/dev/null || true
systemctl mask upower.service
```

3. Snellisci `initramfs` caricando solo i moduli hardware del portatile:

```bash
sed -i 's/^MODULES=most/MODULES=dep/' /etc/initramfs-tools/initramfs.conf
update-initramfs -u
```

4. Configura il tasto fisico di accensione per uno spegnimento ordinato e ignora la chiusura del coperchio:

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

## 6. WireGuard isolato su richiesta (`wg_kiosk` verso OPNsense)

### Lato OPNsense (sull'istanza con IP pubblico)

1. **VPN -> WireGuard -> Instances -> `+`**:
   - **Name**: `wg_kiosk`
   - **Listen Port**: `51821` (separata dalla site-to-site domestica)
   - **Tunnel Address**: `10.98.0.1/24`
   - Salva e annota la **Public Key** dell'istanza.
2. **VPN -> WireGuard -> Peers -> `+`**:
   - **Name**: `celeste-kiosk`
   - **Public Key**: contenuto di `/etc/wireguard/kiosk.pub`
   - **Allowed IPs**: `10.98.0.2/32`
   - Associa il peer a `wg_kiosk` e salva.
3. **Interfaces -> Assignments**: assegna la nuova interfaccia `wgX` come `WG_KIOSK` e abilitala (senza IP statico né gateway).
4. **Regole firewall**:
   - Su **`WAN`**: `Pass`, protocollo `UDP`, destinazione `WAN address`, porta `51821`.
   - Su **`WG_KIOSK`**: `Block`, direzione `in`, protocollo `any`, sorgente `any`, destinazione `any` (blocca qualsiasi connessione iniziata dal kiosk; il firewall *stateful* lascia tornare solo le risposte alle tue sessioni SSH).
   - Sulla tua **LAN / VPN admin**: `Pass`, protocollo `TCP`, sorgente IP del tuo PC di amministrazione, destinazione `10.98.0.2`, porta `22`.
   - Sull'altro OPNsense della site-to-site (se ti colleghi anche dalla seconda rete): aggiungi `10.98.0.0/24` negli `Allowed IPs` del peer remoto.

### Lato Kiosk (`celeste`)

1. Installa `wireguard-tools`, genera le chiavi e crea `/etc/wireguard/wg0.conf` lasciando il tunnel **spento all'avvio**:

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

2. Crea gli script rapidi `/usr/local/bin/vpn-on` e `/usr/local/bin/vpn-off`:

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

## 7. Menu di assistenza `dialog` su `tty2` (utente `aiuto` senza password)

1. Installa `dialog`, crea l'utente `aiuto` con shell impostata sullo script menu e vietagli l'accesso SSH:

```bash
apt install -y dialog
adduser --disabled-password --gecos "" --shell /usr/local/bin/menu-aiuto aiuto

tee /etc/ssh/sshd_config.d/aiuto.conf >/dev/null <<'EOF'
DenyUsers aiuto
EOF
systemctl reload ssh
```

2. Crea `/usr/local/bin/menu-aiuto` (per abilitare o disabilitare una voce basta togliere o mettere `#` nell'array `OPZIONI`):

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

3. Configura i permessi minimi in `/etc/sudoers.d/aiuto` e l'autologin su `tty2` (`Ctrl+Alt+F2`; `tty3` su `Ctrl+Alt+F3` resta disponibile per il login amministrativo):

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

## 8. Operazioni quotidiane e assistenza remota

- **Cambiare l'URL del kiosk** (da SSH):

```bash
echo "https://nuovo-sito.it" | sudo tee /etc/kiosk/url
sudo chmod 644 /etc/kiosk/url
sudo systemctl restart kiosk.service
```

- **Attivare assistenza remota e collegarsi in SSH + VNC**:
  1. Sul portatile, premere `Ctrl+Alt+F2` -> **Attiva assistenza remota (WireGuard)** (poi `Ctrl+Alt+F1` per tornare al browser).
  2. Dal PC di amministrazione:

```bash
ssh -L 5900:127.0.0.1:5900 nomeutente@10.98.0.2
```

  3. Aprire il client VNC verso `127.0.0.1:5900`.
  4. Al termine, chiudere il tunnel con `sudo vpn-off` da SSH oppure dal menu su `tty2`.

- **Rimozione di Tailscale** (se era stato installato in precedenza):

```bash
tailscale logout
systemctl disable --now tailscaled
apt purge -y tailscale
apt autoremove -y
rm -rf /var/lib/tailscale /etc/default/tailscaled /etc/apt/sources.list.d/tailscale.list /usr/share/keyrings/tailscale-archive-keyring.gpg
apt update
```

---

## 9. Verifica post-riavvio e troubleshooting rapido

### Controlli rapidi dopo `reboot`

```bash
timedatectl status
systemctl status seatd.service kiosk.service getty@tty2.service --no-pager
systemctl is-enabled wg-quick@wg0 || true
ss -tlnp | grep 5900
cat /etc/chromium/policies/managed/kiosk.json
systemd-analyze
```

Valori attesi:
- `Time zone: Europe/Rome` e `System clock synchronized: yes`.
- `seatd.service`, `kiosk.service` e `getty@tty2.service` in stato `active (running)`.
- `wg-quick@wg0` in stato `disabled` finché non viene attivato da `tty2`.
- `wayvnc` in ascolto solo su `127.0.0.1:5900` (mai su `0.0.0.0:5900`).

### Log e diagnostica per sintomo

- **Schermo nero o loop di riavvio su `tty1`**:

```bash
journalctl -u kiosk.service -b -n 50 --no-pager
id kiosk
ls -la /run/user/$(id -u kiosk)
sudo -u kiosk env XDG_RUNTIME_DIR=/run/user/$(id -u kiosk) LIBSEAT_BACKEND=seatd /usr/bin/cage -s -- /usr/local/bin/start-kiosk.sh
```

- **Errore DNS o pagina non caricata in Chromium**:

```bash
cat /etc/kiosk/url
ip -4 -brief addr show scope global
ip -4 route show default
getent ahosts "$(sed -E 's#^[a-zA-Z]+://([^/:?#]+).*#\1#' /etc/kiosk/url | head -n1)"
```

- **Il popup di traduzione compare ancora**:

```bash
cat /etc/chromium/policies/managed/kiosk.json
pkill -u kiosk chromium || true
systemctl restart kiosk.service
```

- **Menu `aiuto` non compare su `tty2`**:

```bash
bash -n /usr/local/bin/menu-aiuto
visudo -cf /etc/sudoers.d/aiuto
journalctl -u getty@tty2.service -b -n 30 --no-pager
systemctl restart getty@tty2.service
```

- **WireGuard attivato ma SSH su `10.98.0.2` non risponde**:

```bash
wg show wg0
journalctl -u wg-quick@wg0 -n 30 --no-pager
ss -tlnp | grep :22
```

  Verifica che `latest handshake` su `wg show wg0` sia recente (meno di 2 minuti), che la regola `WAN` UDP `51821` su OPNsense lasci passare il traffico e che la regola `Pass` verso `10.98.0.2:22` sia attiva sull'interfaccia di amministrazione (mantenendo `Block in any -> any` su `WG_KIOSK`).
