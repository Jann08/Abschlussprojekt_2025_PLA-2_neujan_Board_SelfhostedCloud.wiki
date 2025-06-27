# 🧠 Willkommen zum Abschlussprojekt 2025 – Selfhosted Cloud

Dies ist das zentrale Wiki für das Projekt **"PLA-2 SelfhostedCloud auf Raspberry Pi, in dem alle technischen Details, Setups und Entscheidungen dokumentiert sind.

---

## 🔧 Projektziel
Ein Raspberry Pi hostet eine vollständig autonome, sichere und wartbare Selfhosted Cloud mit mehreren Diensten – vollständig per Docker orchestriert.

---

## 📦 Verwendete Dienste
| Dienst         | Zweck                                 |
|----------------|----------------------------------------|
| **Traefik**    | Reverse Proxy + TLS-Zertifikate        |
| **Filebrowser**| Web-Dateimanager                       |
| **Uptime Kuma**| Dienstüberwachung / Monitoring         |
| **AdGuard Home**| DNS-Filter + DHCP-Server             |
| **Bookstack**  | Selfhosted Wiki / Wissensdatenbank     |
| **Homer**      | Übersichtliches Dashboard              |
| **Netdata**    | Live System-Monitoring                 |

---

## 🔐 Sicherheitsfeatures
- SSH-Zugang gehärtet (Port 2121, nur SSH-Key)
- UFW-Firewall & Fail2Ban aktiv
- Traefik mit self-signed TLS
- Zugriff nur über internes Netz

---

## ⚙️ Automatisierung & Backup
- `start_script.sh` + `stop_script.sh` zur Containersteuerung
- Tägliche Restic-Backups (verschlüsselt, 7-Tage-Rotation via Cronjob)

---

## 📂 Projektstruktur (vereinfacht)
cloudcore-project/
├── adguard/ # DNS & DHCP
├── filebrowser/ # Web-Dateimanager
├── uptime-kuma/ # Monitoring
├── homer/ # Dashboard
├── netdata/ # Systemüberwachung
├── bookstack/ # Wissensdatenbank
├── reverse-proxy/ # Traefik & Nginx
├── scripts/ # Start/Stop + Backup
└── README.md

---

## 📎 Links
- [📘 Readme](../blob/main/README.md)
- [🖼️ Bilder/Media](../tree/main/media)
- [🧠 Projektbeschreibung im Detail (PDF)](../blob/main/Dokumentation_Projekt.pdf)

---