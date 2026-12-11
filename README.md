# Atemschutz-Verwaltung – Mobil-Dienst

Der Mobil-Dienst verbindet die Atemschutz-Apps an Handys und Laptops mit der Datenbank der Atemschutz-Verwaltung:
Atemschutzüberwachung, ASLT und Werkstatt kommen von den Geräten direkt in die Datenbank. Er läuft als Dienst unter
Linux (systemd) oder Windows, am einfachsten in einem Container auf Proxmox – auf Wunsch gleich mit der
PostgreSQL-Datenbank für die Programme an den PCs.

Hier liegen nur die fertigen Pakete und das Proxmox-Skript – unter [Releases](../../releases/latest).

## Proxmox: ein Befehl

In der Shell des Proxmox-Hosts als root (Datacenter → Knoten → Shell):

```bash
bash -c "$(curl -fsSL https://github.com/SnowfallA/atemschutz-mobil-dienst/releases/latest/download/atemschutz-mobil-dienst-proxmox.sh)"
```

Das Skript fragt zuerst nach der Variante:

| Variante | Wann | Im Container |
|---|---|---|
| Mobil-Dienst mit Datenbank | es gibt noch keinen Datenbankserver | PostgreSQL und Mobil-Dienst; die Programme an den PCs verbinden sich dorthin |
| Nur Mobil-Dienst | die Datenbank läuft schon woanders | nur der Mobil-Dienst; das Skript fragt Server, Port, Datenbank, Benutzer und Passwort |

Dann Standardeinstellungen (Debian 12, unprivilegiert, Nesting an, startet mit dem Host, DHCP) oder Erweitert
(ID, Name, Speicher, Größe, Netzbrücke, feste IP, Gateway, VLAN). Am Ende stehen Adresse und Port für die Apps und –
mit Datenbank – die Zugangsdaten für die Programme; sie liegen auch im Container in `/root/atemschutz-zugang.txt`.

```bash
pct exec <ID> -- atemschutz-mobil-dienst koppeln "Handy 1"   # oder im Programm: Einstellungen → Mobile Geräte
pct exec <ID> -- atemschutz-mobil-dienst pruefen
pct exec <ID> -- atemschutz-update                           # neueste Version holen, Dienst neu starten
```

Voraussetzungen: Proxmox VE 8 oder 9, Internet am Host und im Container.

Programme, Apps und Mobil-Dienst gehören zur selben Version. Der Mobil-Dienst bringt eine vorhandene Datenbank beim
Start auf seinen Stand, wenn sein Benutzer das darf – ältere Programme öffnen sie danach nicht mehr.

## Linux ohne Proxmox (systemd)

Debian, Ubuntu, Fedora; es braucht nur Python 3.9 oder neuer:

```bash
tar -xzf atemschutz-mobil-dienst-<version>-linux.tar.gz
cd atemschutz-mobil-dienst-<version>
sudo sh packaging/linux/mobil-dienst.sh      # installieren bzw. aktualisieren, beim ersten Mal einrichten
sudo atemschutz-mobil-dienst pruefen
```

## Windows

`Atemschutz-Mobil-Dienst-Setup-<version>.exe` als Administrator ausführen. Beim ersten Mal fragt es die
Datenbankverbindung ab und trägt den Windows-Dienst „Atemschutz Mobil-Dienst“ ein.

## Dateien eines Releases

| Datei | Zweck |
|---|---|
| `atemschutz-mobil-dienst-proxmox.sh` | Container auf dem Proxmox-Host anlegen; im Container `atemschutz-update` |
| `atemschutz-mobil-dienst-<version>-linux.tar.gz` | Mobil-Dienst für Linux (systemd) |
| `atemschutz-mobil-dienst-linux.tar.gz` | dasselbe ohne Version im Namen, für den Download per Skript |
| `Atemschutz-Mobil-Dienst-Setup-<version>.exe` | Mobil-Dienst für Windows mit Setup |
| `Atemschutz-Mobil-Dienst-<version>-windows-x64.zip` | Mobil-Dienst für Windows ohne Setup |

© David Luger. Es gelten die [Nutzungsbedingungen](NUTZUNGSBEDINGUNGEN.txt), sie liegen jedem Paket bei. Versionen bis 2.16.0 stehen
unter der EUPL-1.2.
