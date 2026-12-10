# SolarChronicle

**Die Chronik deiner Solaranlage** – Live-Werte, Verläufe und Auswertungen für Wechselrichter von **RCT Power**, ganz ohne Cloud. Alles bleibt bei dir im Heimnetz.

> **Von privat für privat.** SolarChronicle ist ein privates Hobbyprojekt, kostenlos und ohne Gewährleistung. Es steht keine Firma dahinter. Die Dateien sind **nicht digital signiert** – Windows warnt deshalb vor einem „unbekannten Herausgeber“. Wie du selbst prüfst, dass eine Datei echt und virenfrei ist, steht unten unter [Ist die Datei sicher?](#ist-die-datei-sicher).

## Was SolarChronicle kann

- **Dashboard** mit Energiefluss (PV, Akku, Netz, Haus), Kennzahlen des Tages und Tageskurven – auch auf Handy und Tablet
- **Vermiedener Netzbezug**: wie viel Strom deine Anlage dir selbst geliefert hat
- **Historie** nach Tag, Monat, Jahr und gesamt, mit Autarkie und Eigenverbrauch
- **Sichert die Verläufe** aus dem Wechselrichter, bevor er sie nach rund 90 Tagen überschreibt
- **Export als CSV** für Excel
- **Nur lesend:** SolarChronicle ändert und löscht nichts in deiner Anlage

## Herunterladen

Alle Dateien findest du rechts unter **[Releases](../../releases/latest)**.

| Wofür | Datei | Anleitung |
|---|---|---|
| Windows 10/11 | `SolarChronicle-Setup-<Version>.exe` | [Installation unter Windows](docs/installation-windows.md) |
| Docker (PC, Linux, Raspberry Pi) | Image `ghcr.io/benefitsforthepeople/solarchronicle` | [Installation mit Docker](docs/installation-docker.md) |
| Synology NAS | dasselbe Image | [Installation auf einer Synology](docs/installation-synology.md) |
| Zum Ausdrucken | `SolarChronicle-*.pdf` | alle Anleitungen als PDF |

Danach geht es im **[Handbuch](docs/handbuch.md)** weiter.

## Ist die Datei sicher?

Zu jeder Version gibt es zwei Nachweise:

1. **Prüfsumme (SHA-256)** in der Datei `SHA256SUMS.txt`. Sie ist wie ein Fingerabdruck: Stimmt sie mit deiner heruntergeladenen Datei überein, wurde die Datei unterwegs nicht verändert.
2. **Virenprüfung bei [VirusTotal](https://www.virustotal.com)** – dort wird jede Datei mit rund 70 Virenscannern geprüft. Der Link zum Bericht steht in der Beschreibung der jeweiligen Version.

So prüfst du die Prüfsumme unter Windows (PowerShell im Download-Ordner):

```powershell
Get-FileHash .\SolarChronicle-Setup-0.1.0.exe -Algorithm SHA256
```

Die angezeigte Zahlen-Buchstaben-Folge muss mit der Zeile in `SHA256SUMS.txt` übereinstimmen. Du kannst die Prüfsumme auch selbst bei VirusTotal ins Suchfeld eingeben.

> Ein einzelner Fund bei VirusTotal kommt bei unsignierten Programmen gelegentlich vor („Fehlalarm“). Schlagen mehrere bekannte Scanner an, installiere die Datei nicht und melde es bitte.

## Unterstützte Geräte

Getestet mit einem **RCT-Power-Wechselrichter mit Akku** (zwei PV-Strings). Andere RCT-Power-Geräte mit demselben Netzwerk-Protokoll (Port 8899) sollten ebenfalls funktionieren.

SolarChronicle steht in keiner Verbindung zur RCT Power GmbH. „RCT Power“ wird nur zur Beschreibung der unterstützten Geräte genannt.

## Fragen und Fehler

Fehler und Wünsche gerne über **[Issues](../../issues)** melden. Da es ein Hobbyprojekt ist, kann eine Antwort dauern – Anspruch auf Support besteht nicht.

## Lizenz und Hinweise

Siehe [LIZENZ-UND-HINWEISE.txt](LIZENZ-UND-HINWEISE.txt). Der Quellcode ist nicht öffentlich; dieses Repository enthält nur die fertigen Programme und die Anleitungen.
