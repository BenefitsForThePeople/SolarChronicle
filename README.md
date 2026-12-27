# SolarChronicle

**Die Chronik deiner Solaranlage** – Live-Werte, Verläufe und Auswertungen für Wechselrichter von **RCT Power**, ganz ohne Cloud. Alles bleibt bei dir im Heimnetz.

![SolarChronicle – Dashboard mit Energiefluss, Kennzahlen und Tageskurve](docs/bilder/dashboard-hell.png)

<table>
<tr>
<td width="33%" valign="top"><img src="docs/bilder/handy.png" alt="SolarChronicle auf dem Handy"></td>
<td width="33%" valign="top"><img src="docs/bilder/historie.png" alt="Historie: Erzeugung, Verbrauch und Netz im Monatsverlauf"></td>
<td width="33%" valign="top"><img src="docs/bilder/dashboard-dunkel.png" alt="Dashboard in der dunklen Ansicht"></td>
</tr>
</table>

<sub>Beispielbilder mit erfundenen Werten – auf dem Handy, im Monatsverlauf und in der dunklen Ansicht.</sub>

### Neu in 0.4.1

- **„Jahr“ und „Gesamt“ stimmen wieder:** Der laufende Monat und das laufende Jahr blieben auf dem Stand vom ersten Abruf stehen. Jetzt werden sie aus den Tageswerten berechnet, auch rückwirkend. Gespeicherte Daten werden dafür nicht geändert.

### Neu in 0.4.0

- **Bis zu drei Wechselrichter:** Jeder wird getrennt gelesen und gespeichert, Dashboard und Historie zeigen die Summe und jedes Gerät einzeln. Getestet ist das mit nachgebildeten Geräten, **noch nicht an einer echten Anlage**. Wir freuen uns über Rückmeldungen.
- **Schutz vor vermischten Werten:** SolarChronicle erkennt jedes Gerät an seiner Seriennummer und speichert nichts, wenn unter der Adresse ein anderes antwortet.
- **Backup mit einem Klick:** Datenbank im laufenden Betrieb sichern und zurückholen.
- **Historie:** Unsinnige Werte aus dem Wechselrichter führen nicht mehr zu einer Fehlermeldung und zählen nicht mehr mit.
- **„Eingang A/B“ statt „String A/B“**, wie in der RCT Power App. Das gilt auch für die Spalten in den CSV-Dateien.

<img src="docs/bilder/zwei-wechselrichter.png" alt="Dashboard mit zwei Wechselrichtern: Energiefluss, ein Kasten je Gerät und die gemeinsamen Kennzahlen" width="70%">

<sub>Beispielbild mit erfundenen Werten – zwei Wechselrichter mit den frei gewählten Namen „Wohnhaus“ und „Garage“.</sub>

### Anlagenzustand

Gerade jetzt, wo der Hersteller-Service fehlt: SolarChronicle liest auf Knopfdruck den Fehlerspeicher und die Akkuwerte aus dem Wechselrichter – Ladestand, Gesundheit, Ladezyklen und je Akkumodul die niedrigste und höchste Zellspannung und -temperatur sowie jede einzelne Zelle. Auffällige Zellen werden markiert. Es wird nur gelesen; SolarChronicle setzt nichts zurück.

<table>
<tr>
<td width="50%" valign="top"><img src="docs/bilder/anlagenzustand.png" alt="Anlagenzustand: keine Fehler, Akku und Akkumodule"></td>
<td width="50%" valign="top"><img src="docs/bilder/anlagenzustand-fehler.png" alt="Anlagenzustand mit gemeldetem Akkufehler, einzelnen Zellen und einer markierten Zelle"></td>
</tr>
</table>

<sub>Beispielbilder mit erfundenen Werten – links alles in Ordnung, rechts ein gemeldeter Akkufehler mit auffälliger Zellspannung.</sub>

> **Von privat für privat.** SolarChronicle ist ein privates Hobbyprojekt, kostenlos und ohne Gewährleistung – für jeden, der seine eigene Anlage im Blick behalten will, auch auf dem Betriebsdach. Nicht erlaubt ist, damit Geld zu verdienen (verkaufen, vermieten, für Kunden einsetzen). Es steht keine Firma dahinter. Die Dateien sind **nicht digital signiert** – Windows warnt deshalb vor einem „unbekannten Herausgeber“. Wie du selbst prüfst, dass eine Datei echt und virenfrei ist, steht unten unter [Ist die Datei sicher?](#ist-die-datei-sicher).

> 💬 **Fragen, Probleme oder Wünsche?** Schreib uns über **[Issues](../../issues/new/choose)** – dort erreichst du die Entwickler direkt, jede Meldung kommt bei uns an. Ohne GitHub-Konto geht es auch **[per E-Mail](mailto:SolarChronicle@habmalnefrage.de?subject=SolarChronicle%200.4.1%3A%20&body=Bitte%20keine%20Passw%C3%B6rter%20oder%20andere%20privaten%20Daten%20hineinschreiben.%0A%0AWo%20ist%20der%20Fehler%20aufgetreten%3F%20%28z.%20B.%20Installation%2C%20Dashboard%2C%20Historie%2C%20Einstellungen%29%0A%0A%0AWas%20ist%20passiert%3F%20%28Fehlermeldung%20bitte%20w%C3%B6rtlich%2C%20gern%20mit%20Bildschirmfoto%20im%20Anhang%29%0A%0A%0AWie%20l%C3%A4sst%20sich%20der%20Fehler%20nachstellen%3F%20%28was%20hast%20du%20nacheinander%20gemacht%3F%29%0A1.%0A2.%0A3.%0A%0AWas%20h%C3%A4ttest%20du%20erwartet%3F%0A%0A%0AWie%20oft%20passiert%20das%3F%20%28jedes%20Mal%20%2F%20manchmal%20%2F%20einmal%29%0A%0AWie%20l%C3%A4uft%20SolarChronicle%20bei%20dir%3F%20%28Windows%20%2F%20Docker%20%2F%20Synology%29%0A%0AVersion%3A%200.4.1)**. Wie das geht, steht unter [Fragen und Hilfe](#fragen-und-hilfe).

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

**Eine FRITZ!Box brauchst du nicht.** SolarChronicle funktioniert mit jedem Router – es braucht nur ein Heimnetz, in dem Wechselrichter und SolarChronicle-Gerät erreichbar sind. Die FRITZ!Box kommt in den Anleitungen nur als Beispiel vor und als eine von zwei Möglichkeiten, **von unterwegs** nachzusehen; ohne FRITZ!Box geht das genauso, siehe [Von unterwegs nachsehen](docs/von-unterwegs.md).

## Was SolarChronicle kann

- **Dashboard** mit Energiefluss (PV, Akku, Netz, Haus), Kennzahlen des Tages und Tageskurven – auch auf Handy und Tablet
- **Vermiedener Netzbezug**: wie viel Strom deine Anlage dir selbst geliefert hat
- **Historie** nach Tag, Monat, Jahr und gesamt, mit Autarkie und Eigenverbrauch
- **Sichert die Verläufe** aus dem Wechselrichter, bevor er sie nach rund 90 Tagen überschreibt
- **Export als CSV** für Excel
- **Backup** der Datenbank mit einem Klick, auch im laufenden Betrieb
- **Bis zu drei Wechselrichter**, getrennt gespeichert (noch nicht an einer echten Anlage geprüft)
- **Anlagenzustand:** Fehlerspeicher, Akku-Gesundheit (SOH), Ladezyklen, Zellspannungen und -temperaturen je Akkumodul – mit Bericht zum Speichern, z. B. für den Installateur. Nur gelesen, ohne Zurücksetzen
- **Von unterwegs nachsehen** per VPN, ohne Portfreigabe: [Anleitung](docs/von-unterwegs.md)
- **Nur lesend:** SolarChronicle ändert und löscht nichts in deiner Anlage

## Herunterladen

### Welche Installation passt zu mir?

| Du hast … | Dann nimm … | Anleitung |
|---|---|---|
| einen Windows-PC – **die einfachste Wahl** | den Windows-Installer `SolarChronicle-Setup-<Version>.exe` | [Installation unter Windows](docs/installation-windows.md) |
| einen **Mac** (Apple-Chip oder Intel) | Docker Desktop (kostenlos) und das Docker-Image – drei Zeilen im Terminal | [Installation mit Docker – Abschnitt Mac](docs/installation-docker.md#mac) |
| eine Synology-NAS, die ohnehin rund um die Uhr läuft | das Docker-Image, eingerichtet per Mausklick im Container Manager | [Installation auf einer Synology](docs/installation-synology.md) – für ältere Modelle mit dem Paket „Docker“ gibt es einen [eigenen Weg zum Ausprobieren](docs/installation-synology.md#ältere-synology-mit-dem-paket-docker) |
| einen Raspberry Pi, Linux-Rechner oder Docker Desktop | das Docker-Image `ghcr.io/benefitsforthepeople/solarchronicle` | [Installation mit Docker](docs/installation-docker.md) |

Die Windows-Datei und alle Anleitungen als PDF zum Ausdrucken findest du unter **[Releases](../../releases/latest)** (bei GitHub rechts auf der Seite). Für Docker und Synology musst du nichts herunterladen – das erledigt die Anleitung.

Nach der Installation geht es im **[Handbuch](docs/handbuch.md)** weiter: Einrichten, Bedienung, Zugriff vom Handy, Sichern und Umziehen. Unterwegs nachsehen, ohne Portfreigabe: [Von unterwegs nachsehen](docs/von-unterwegs.md).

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

Getestet mit einem **RCT-Power-Wechselrichter mit Akku** (zwei PV-Eingänge). Andere RCT-Power-Geräte mit demselben Netzwerk-Protokoll (Port 8899) sollten ebenfalls funktionieren. Mehrere Wechselrichter konnten wir bisher nur mit nachgebildeten Geräten testen.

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

Dazu die Version (Einstellungen → Updates) und wie SolarChronicle bei dir läuft (Windows, Docker, Synology). „Da geht was nicht“ hilft leider niemandem weiter.

Vorher lohnt ein Blick in die [vorhandenen Meldungen](../../issues?q=is%3Aissue) und die [häufigen Fragen im Handbuch](docs/handbuch.md#9-häufige-fragen) – vielleicht ist deine Frage schon beantwortet.

> **Bitte keine privaten Daten** in eine Meldung schreiben (Name, Adresse, Telefonnummer, Passwörter). Meldungen sind für alle sichtbar. Die Adresse deines Wechselrichters im Heimnetz (z. B. `192.168.178.20`) ist dagegen unbedenklich.

### Ohne GitHub-Konto: per E-Mail

Du möchtest dir kein GitHub-Konto anlegen? Dann schreib an **SolarChronicle@habmalnefrage.de** – am einfachsten über **[diesen Link](mailto:SolarChronicle@habmalnefrage.de?subject=SolarChronicle%200.4.1%3A%20&body=Bitte%20keine%20Passw%C3%B6rter%20oder%20andere%20privaten%20Daten%20hineinschreiben.%0A%0AWo%20ist%20der%20Fehler%20aufgetreten%3F%20%28z.%20B.%20Installation%2C%20Dashboard%2C%20Historie%2C%20Einstellungen%29%0A%0A%0AWas%20ist%20passiert%3F%20%28Fehlermeldung%20bitte%20w%C3%B6rtlich%2C%20gern%20mit%20Bildschirmfoto%20im%20Anhang%29%0A%0A%0AWie%20l%C3%A4sst%20sich%20der%20Fehler%20nachstellen%3F%20%28was%20hast%20du%20nacheinander%20gemacht%3F%29%0A1.%0A2.%0A3.%0A%0AWas%20h%C3%A4ttest%20du%20erwartet%3F%0A%0A%0AWie%20oft%20passiert%20das%3F%20%28jedes%20Mal%20%2F%20manchmal%20%2F%20einmal%29%0A%0AWie%20l%C3%A4uft%20SolarChronicle%20bei%20dir%3F%20%28Windows%20%2F%20Docker%20%2F%20Synology%29%0A%0AVersion%3A%200.4.1)**, dann ist die Vorlage mit den Fragen oben schon in der E-Mail ausgefüllt. In SolarChronicle findest du denselben Link unter *Einstellungen → Updates*.

Da es ein Hobbyprojekt ist, kann eine Antwort ein paar Tage dauern – ein Anspruch auf Support besteht nicht.

## Lizenz und Hinweise

Kostenlos für deine eigene Anlage – die genauen Nutzungsbedingungen stehen in [LIZENZ-UND-HINWEISE.txt](LIZENZ-UND-HINWEISE.txt). Der Quellcode ist nicht öffentlich; dieses Repository enthält nur die fertigen Programme und die Anleitungen.
