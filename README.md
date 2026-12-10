# SolarChronicle

**Die Chronik deiner Solaranlage** – Live-Werte, Verläufe und Auswertungen für Wechselrichter von **RCT Power**, ganz ohne Cloud. Alles bleibt bei dir im Heimnetz.

> **Von privat für privat.** SolarChronicle ist ein privates Hobbyprojekt, kostenlos und ohne Gewährleistung – für jeden, der seine eigene Anlage im Blick behalten will, auch auf dem Betriebsdach. Nicht erlaubt ist, damit Geld zu verdienen (verkaufen, vermieten, für Kunden einsetzen). Es steht keine Firma dahinter. Die Dateien sind **nicht digital signiert** – Windows warnt deshalb vor einem „unbekannten Herausgeber“. Wie du selbst prüfst, dass eine Datei echt und virenfrei ist, steht unten unter [Ist die Datei sicher?](#ist-die-datei-sicher).

> 💬 **Fragen, Probleme oder Wünsche?** Schreib uns über **[Issues](../../issues/new/choose)** – dort erreichst du die Entwickler direkt, jede Meldung kommt bei uns an. Wie das geht, steht unter [Fragen und Hilfe](#fragen-und-hilfe).

## Zuerst: Was SolarChronicle **nicht** macht

- **Nichts ins Internet.** SolarChronicle schickt keine Daten ins Netz – keine Cloud, keine Statistik, kein Tracking, keine Werbung. Die Verbindung, die das Programm aufbaut, ist die zu deinem Wechselrichter im Heimnetz.
  *Einzige Ausnahme, nur wenn du sie einschaltest:* Einmal am Tag fragt SolarChronicle bei GitHub nach, ob es eine neue Version gibt. Abgefragt wird nur die neueste Versionsnummer – von dir wird nichts übertragen, und installiert wird nichts von selbst. Du bekommst nur einen Hinweis und entscheidest selbst.
- **Kein Konto, keine Anmeldung** bei irgendeinem Anbieter. Auch nicht bei uns.
- **Nichts an der Anlage verändern.** SolarChronicle *liest* nur. Befehle, die etwas einstellen oder löschen könnten, sind im Programm gesperrt.
- **Nichts ohne dein OK abrufen.** Ob und wann die gespeicherten Verläufe aus dem Wechselrichter geholt werden, bestimmst du (Vorgabe: jedes Mal fragen).
- **Nicht aus dem Internet erreichbar.** Die Seite ist nur in deinem eigenen Heimnetz zu sehen – solange du im Router keine Portfreigabe einrichtest. Bitte tu das nicht (siehe [Von unterwegs zugreifen](docs/handbuch.md#von-unterwegs-zugreifen)).

## Wie es funktioniert

SolarChronicle läuft auf einem Gerät bei dir zu Hause – einem Windows-PC, einem Rechner mit Docker oder einer Synology-NAS. Dort startet es eine kleine Webseite, die nur in deinem Heimnetz erreichbar ist. Die öffnest du im Browser: auf demselben Gerät oder auf Handy und Tablet im WLAN.

SolarChronicle fragt die Werte direkt beim Wechselrichter ab und speichert sie in einer Datenbank-Datei auf diesem Gerät. Die Daten gehören dir: Du kannst sie jederzeit sichern, als CSV exportieren oder mit auf ein anderes Gerät umziehen.

## Was SolarChronicle kann

- **Dashboard** mit Energiefluss (PV, Akku, Netz, Haus), Kennzahlen des Tages und Tageskurven – auch auf Handy und Tablet
- **Vermiedener Netzbezug**: wie viel Strom deine Anlage dir selbst geliefert hat
- **Historie** nach Tag, Monat, Jahr und gesamt, mit Autarkie und Eigenverbrauch
- **Sichert die Verläufe** aus dem Wechselrichter, bevor er sie nach rund 90 Tagen überschreibt
- **Export als CSV** für Excel
- **Nur lesend:** SolarChronicle ändert und löscht nichts in deiner Anlage

## Herunterladen

### Welche Installation passt zu mir?

| Du hast … | Dann nimm … | Anleitung |
|---|---|---|
| einen Windows-PC – **die einfachste Wahl** | den Windows-Installer `SolarChronicle-Setup-<Version>.exe` | [Installation unter Windows](docs/installation-windows.md) |
| eine Synology-NAS, die ohnehin rund um die Uhr läuft | das Docker-Image, eingerichtet per Mausklick im Container Manager | [Installation auf einer Synology](docs/installation-synology.md) |
| einen Raspberry Pi, Linux-Rechner oder Docker Desktop | das Docker-Image `ghcr.io/benefitsforthepeople/solarchronicle` | [Installation mit Docker](docs/installation-docker.md) |

Die Windows-Datei und alle Anleitungen als PDF zum Ausdrucken findest du unter **[Releases](../../releases/latest)** (bei GitHub rechts auf der Seite). Für Docker und Synology musst du nichts herunterladen – das erledigt die Anleitung.

Nach der Installation geht es im **[Handbuch](docs/handbuch.md)** weiter: Einrichten, Bedienung, Zugriff vom Handy, Sichern und Umziehen.

> **Zurück zu dieser Seite** kommst du bei GitHub immer über den Namen **SolarChronicle** oben links oder diesen Link: [github.com/BenefitsForThePeople/SolarChronicle](https://github.com/BenefitsForThePeople/SolarChronicle)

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

## Fragen und Hilfe

Alle Fragen, Probleme und Wünsche laufen über die **[Issues](../../issues)** dieser Seite. Jede neue Meldung kommt direkt bei den Entwicklern an, und die Antwort bekommst du dort – auf Wunsch auch per E-Mail.

**So geht's:**

1. Bei GitHub anmelden. Ein Konto ist kostenlos und schnell angelegt ([github.com/signup](https://github.com/signup)).
2. **[Neue Meldung schreiben](../../issues/new/choose)** und auswählen: *Fehler melden*, *Frage* oder *Idee oder Wunsch*.
3. Die Felder ausfüllen und **Create** klicken.

**Bei einem Fehler** brauchen die Entwickler vier Dinge – die Vorlage fragt sie ab:

- **Wo** ist er aufgetreten? (z. B. Seite Historie, Ansicht Monat)
- **Was** ist passiert? (Fehlermeldung wörtlich, am besten mit Bildschirmfoto)
- **Wie** lässt er sich nachstellen? (was du nacheinander gemacht hast)
- **Was** hättest du erwartet?

Dazu die Version (Einstellungen → Version und Updates) und wie SolarChronicle bei dir läuft (Windows, Docker, Synology). „Da geht was nicht“ hilft leider niemandem weiter.

Vorher lohnt ein Blick in die [vorhandenen Meldungen](../../issues?q=is%3Aissue) und die [häufigen Fragen im Handbuch](docs/handbuch.md#8-häufige-fragen) – vielleicht ist deine Frage schon beantwortet.

> **Bitte keine privaten Daten** in eine Meldung schreiben (Name, Adresse, Telefonnummer, Passwörter). Meldungen sind für alle sichtbar. Die Adresse deines Wechselrichters im Heimnetz (z. B. `192.168.178.20`) ist dagegen unbedenklich.

Da es ein Hobbyprojekt ist, kann eine Antwort ein paar Tage dauern – ein Anspruch auf Support besteht nicht.

## Lizenz und Hinweise

Kostenlos für deine eigene Anlage – die genauen Nutzungsbedingungen stehen in [LIZENZ-UND-HINWEISE.txt](LIZENZ-UND-HINWEISE.txt). Der Quellcode ist nicht öffentlich; dieses Repository enthält nur die fertigen Programme und die Anleitungen.
