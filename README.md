[README.md](https://github.com/user-attachments/files/33049151/README.md)
<div align="center">

# ▚ BLACKICE // HACKER SIMULATOR

**Egal was du tippst — es wird eine Hack-Sequenz daraus.**
Ein eDEX-UI-inspiriertes Hacking-Spiel als einzelne Windows-EXE. Ohne Setup, ohne Abhängigkeiten, offline spielbar.

![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11-0078D4?logo=windows11&logoColor=white)
![Version](https://img.shields.io/badge/version-1.7.0-19ff6a)
![Size](https://img.shields.io/badge/einzelne%20EXE-83%20MB-ffb300)
![Runtime](https://img.shields.io/badge/runtime-WebView2-00ffd5)
![License](https://img.shields.io/badge/license-MIT-ff2d55)

*Dein Terminal. Dein Netz. Deine Legende.*

</div>

---

> [!IMPORTANT]
> **BLACKICE ist ein Spiel.** Es simuliert Hacking komplett fiktiv — es werden keine echten Systeme, Netze oder Personen angegriffen, kontaktiert oder verletzt. Alle IPs, "Exploits" und Ausgaben sind Zufalls-Text. Für Lacher, nicht für Straftaten. 😉

## 📥 Download & Start

1. Gehe zu **[Releases](../../releases)** und lade `BLACKICE.exe` (83 MB) aus dem aktuellen Release
2. Doppelklicken. Fertig.
3. Tippe irgendwas. Drücke Enter. Willkommen im Netz.

- ✅ Keine Installation, keine Runtime zum Nachladen (WebView2 ist in Windows 10/11 integriert)
- ✅ Läuft komplett offline
- ✅ Auto-Save inklusive — siehe [unten](#-autosave)
- ℹ️ SmartScreen meldet sich beim ersten Start möglicherweise (unsignierte EXE) → *„Weitere Informationen" → „Trotzdem ausführen"*

## 🎮 Spielprinzip

**Jede Eingabe ist ein Hack.** Wirklich jedes. Was du eintippst, wird zum Ziel-Server-„Namen" — der Rest ist inszenierte Hack-Sequenz mit Handshake, Portscan, Exploit, Root-Shell und Beute.

Ein paar Wörter lösen Spezial-Missionen aus:

| Eingabe | Mission |
|---|---|
| *(alles andere)* | Standard-Deep-Hack auf dein Ziel — **10 Phasen lang** (siehe unten) |
| `crack` / `passwort` / `hash` | Passwort-Bruteforce mit Hydra & Hashcat (inkl. Hashcat-Regelwerk & Password-Reuse-Pivot) |
| `wlan` / `wifi` / `router` | WLAN-Penetration: Kanal-Scan → Deauth → Handshake → Aircrack → MITM |
| `phish` / `social` / `anruf` | Social Engineering: OSINT → simuliertes Telefonat → MFA-Fatigue |
| `crypto` / `bitcoin` / `wallet` | Blockchain-Deanon, Contract-Reverse-Engineering & Drain mit Wash-Chain |
| `ddos` / `botnet` / `flood` | 🆕 DDoS-Orchester: Botnet aufbauen → Amplifier-Scan → Gbit/s-Flut → Scrubbing-Center |
| `mitm` / `arp` / `sniff` | 🆕 Man-in-the-Middle: ARP-Vergiftung → SSL-Strip → Responder → NTLM-Relay → Shell |
| `ransom` / `verschlüsseln` | 🆕 Ransomware-Kette (fiktiv): RDP-Spray → AD-Klassiker → VSS-Kill → Verschlüsselung → Lösegeld-Portal |
| `xss` / `webseite` / `injection` | 🆕 Web-Attacke: Parameter-Mining → Reflected/Stored-XSS → Admin-Cookie-Hijack |
| `apt` / `0day` / `geheimdienst` | 🆕 APT-Staats-OP: 10 Stufen, still & geduldig — Spear-Phishing → DoH-C2 → Kerberoasting → Anti-Forensik → Dormanz |
| `iot` / `kamera` / `smart-home` | 🆕 IoT-Feldzug: Masscan → Default-Creds → RTSP-Cams → MQTT-Feed → Botnet-Fleet |
| `supply` / `npm` / `update` | 🆕 Supply-Chain: Dependency-Confusion oder CI-Gift → signiertes Malware-Update an die Kundenflotte |
| *Land/Stadt im Befehl* | 🌍 **Weltweites Ziel** — `hack russland`, `ddos tokio`, `apt usa` → Geo-IP, Hops & Latenz passen sich an (27 Zielländer) |
| *Zahl oder MAC* | nmap-Deep-Scan mit Service-Bannern, OS-Fingerprint & Vuln-Scripts |
| `burn` | Spuren löschen → Trace-Anzeige auf 0 |
| `reset` | ⚠ Spielstand komplett löschen (neue Identität) |
| `help` / `hilfe` | das in-game Handbuch |
| `karte` / `map` | Weltenkarte + Regionalstatistik im Terminal |

### Systems

- **🖥️ Echter POST-Boot (neu in 1.7)** — das Hochfahren ist jetzt eine echte BIOS-Sequenz statt einer Textwand: **POST** mit CPU-/RAM-Erkennung, RAM-Countup von 0 auf 131072 K, USB- und IDE-Gerätetabellen, DMI-Pool-Prüfung und dem einen Piep am Ende. Danach ein **GRUB-Bootmenü**, in dem du mit den **Pfeiltasten wirklich den Eintrag wechseln** kannst (Countdown 3…1), anschließend **Kernel-Meldungen mit Zeitstempel** und systemd-Units — deine alten Witze als Dienste (`paranoia-daemon`, `hoodie-calibration`, `webcam-tape.service — Failed (erwartet)`). **ESC überspringt** den Boot, falls es dir zu lang ist
- **🐤 CHICA.EXE — deine Begleiterin (neu in 1.6)** — eine ASCII-Toy-Chica mit vier Mienen (idle, happy, smug, panic) sitzt als Kommentar-Leiste über dem Terminal. Sie meldet sich beim Boot, kommentiert Zielwahl und Op-Ende, gratuliert beim Level-Up, warnt bei Trace und plaudert alle 40–80 Sekunden von allein. Befehle: `chica` (mit Gesicht), `chica tipp` (situationsgerechter Tipp), `chica stats` (Lagebericht), `chica hilfe`. Null KB — reiner Text
- **🗺 Weltkarte im HUD (neu in 1.5)** — links oben steht jetzt eine echte Weltkarte (Kontinent-Silhouetten aus Längen-/Breitengraden projiziert). Jedes gehackte Land leuchtet als Marker mit Treffer-Zähler, das **aktive Ziel pulsiert**, und eine gestrichelte **Angriffsroute** zieht vom Heimat-Relay zum Ziel. Darunter die **Statistik pro Region** (7 Regionen mit Fortschrittsbalken und `4/7`-Zähler, aktive Region hervorgehoben). Alles wird mitgespeichert
- **🌍 Weltweite Ziele (neu in 1.4)** — nenn ein Land, eine Stadt oder eine Region im Befehl (`hack japan`, `ddos usa`, `ransom berlin`) und die Op startet dort: Geo-IP-Banner, Traceroute-Hops mit AS-/Carrier-Namen des Ziellandes, Latenz nach Distanz (Frankfurt ~9 ms, Tokio ~220 ms, Pjöngjang ~420 ms), passende TLD und whois-Daten — aus einem Pool von 27 fiktiven Zielländern
- **🎯 7 neue Angriffsklassen (neu in 1.4)** — DDoS/Botnet, Man-in-the-Middle, Ransomware, XSS/Session-Hijack, APT (10 Stufen, die stillste Op im Spiel), IoT und Supply-Chain — jede mit eigener, realistischer Tool-Kette im Op-Stil, jede weltweit möglich
- **🕵️ Realistische Lang-Hacks (neu in 1.3)** — der Standard-Hack ist eine komplette Operation in **10 Phasen mit Echtzeit-Op-Uhr** (~150 Sekunden, wie ein echter Pentest-Bericht): Recon (traceroute -A, whois, Shodan) → DNS-Enumeration (dig/dnsrecon, SPF/DMARC) → nmap -A (Original-Transkript mit Service-Versionen & OS-Fingerprint) → CVE-Matching + nuclei-Template-Scans → Web-App/SQLi (sqlmap mit DB-Dump-Tabellen, Hashcat) → Meterpreter-Exploit (4 Payload-Stages, sysinfo/getuid) → Privilege Escalation (linpeas, Kernel-LPE, uid=0) → Lateral Movement (secretsdump, PsExec, krbtgt) → Exfiltration über dnscat2-DNS-Tunnel → Log-Wipe. **weiter tippen lohnt sich**: die Queue nimmt bis zu 4 Befehle vorweg
- **⚡ Trace-System** — Zu oft hacken und die Anzeige läuft voll → **Trace-Minispiel**: 12 Tasten in 8 Sekunden hämmern oder S.W.A.T. metaphorisch vor deiner Tür steht (Strafe: -50 ¢, halbe XP)
- **📈 Progression** — XP, 8 Ränge (Script Kiddie → *„Legende — Verboten"*), ¢-Loot, 11 Achievements, Missionsliste
- **🖥️ eDEX-UI-Vibes** — Live-Node-Feed, Traffic-Graph, System-Last, Threat-Meter, News-Ticker, Boot-Sequenz, Scanlines, Glitch-Effekte, WebAudio-Sounds (null Audiodateien)
- **🎬 Hintergrundvideo** — eigenes „Hackersimulator"-Video hinter dem Terminal, mit Matrix-Rain als Fallback
- **🔊 Audio-Fix (v1.5.1)** — Boot-Stinger und Intro-Chime laufen wieder: der Browser blockiert Ton ohne Nutzergeste, deshalb werden beide Sounds beim ersten Klick/Tastendruck zuverlässig nachgeholt (vorher gingen sie stumm verloren). Der Boot-Screen sagt dir jetzt, worauf es ankommt
- **🎵 Terminal-Ambience & SFX** — der Terminal-Sound läuft **synchron zum Hintergrundvideo** (Pause/Play/Ende), dazu Boot-Stinger + **Logged-In-Chime** beim Start, **Tipping-Loop während der ganzen Op**, **Sci-Fi-Radar-Beeps + Reactor-Alarm** im Trace-Minispiel, **Access-Denied** bei getraceten Hacks, **Access-Granted** bei sauberem Abschluss; Mute bleibt gespeichert

## 💾 Auto-Save

Der Spielstand (**XP, Rang, ¢, Achievements, Statistiken, Weltkarte**) speichert sich automatisch nach jedem Hack, Level-Up und Achievement.

- Gespeichert wird nach dem Schließen in **`.storage/blackice_save.neustorage` neben der EXE**
- **Spielstand mitnehmen** = EXE + `.storage`-Ordner zusammen kopieren
- Der Save wird beim Start **niemals** durch einen leeren Stand überschrieben (Schreib-Schutz)
- Im Browser-Build gilt dasselbe via localStorage

## 🛠️ Selbst bauen

```bash
# 1. Node.js (LTS) installieren — oder portable Version nutzen
# 2. Projekt klonen
git clone https://github.com/<DEIN-NAME>/blackice-hacker-simulator.git
cd blackice-hacker-simulator

# 3. Neutralino CLI + Binaries
npm install -g @neutralinojs/neu
cd app-src
neu update

# 4. Single-File-EXE mit eingebetteten Ressourcen bauen
neu build --release --embed-resources
# → dist/BLACKICE/BLACKICE-win_x64.exe
```

Der Quellcode liegt komplett in [`app-src/`](app-src/) — kein Framework, kein Build-Step davor: `index.html`, `style.css`, `game.js`, fertig.

## 📁 Projektstruktur

```
├── BLACKICE.exe          # Spielbare Single-File-EXE (aus dem Release laden)
├── app-src/
│   ├── index.html        # Layout: Terminal, HUD, Overlays
│   ├── style.css         # Cyberpunk-Look (Scanlines, Glitch, CRT)
│   ├── game.js           # Spiel-Logik (Hacks, Trace, XP, Save, Audio)
│   ├── js/neutralino.js  # Neutralino-Client-Library
│   ├── sounds/           # Terminal-Loop, Tipping-Loop, Radar-Loop, Trace-Alarm, Boot-Stinger, Logged-In, Denied, Error-FX
│   └── Hackersimulator background.mp4
└── RELEASE_NOTES.md      # Release-Text
```

## 🧰 Tech-Stack

| | |
|---|---|
| **Runtime** | [Neutralino.js](https://neutralino.js.org) v6.9 — 2,4 MB Native-Shell statt 200 MB Electron |
| **Renderer** | Windows WebView2 (Edge/Chromium, in Windows integriert) |
| **Frontend** | Vanilla HTML/CSS/JS — kein Framework, keine Dependencies |
| **Audio** | WebAudio-API (prozedural generierte Sounds) |
| **Packaging** | `neu build --release --embed-resources` → eine EXE, alles drin |

## 📜 Lizenz

[MIT](LICENSE) — mach damit, was du willst.

<div align="center">

**Wenn dir das Spiel gefällt, lass einen ⭐ im Repo da.**

*„regel #1: es gibt keine regeln. tipp einfach los."*

</div>
