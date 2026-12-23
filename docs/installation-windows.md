# Installation unter Windows

Diese Anleitung führt dich Schritt für Schritt durch die Installation auf einem Windows-PC. Du brauchst etwa 10 Minuten.

> 💬 **Fragen oder Probleme?** Die Entwickler erreichst du über die [Issues auf GitHub](https://github.com/BenefitsForThePeople/SolarChronicle/issues/new/choose) oder ohne GitHub-Konto per E-Mail an **SolarChronicle@habmalnefrage.de** ([vorausgefüllte Vorlage](mailto:SolarChronicle@habmalnefrage.de?subject=SolarChronicle%200.4.0%3A%20&body=Bitte%20keine%20Passw%C3%B6rter%20oder%20andere%20privaten%20Daten%20hineinschreiben.%0A%0AWo%20ist%20der%20Fehler%20aufgetreten%3F%20%28z.%20B.%20Installation%2C%20Dashboard%2C%20Historie%2C%20Einstellungen%29%0A%0A%0AWas%20ist%20passiert%3F%20%28Fehlermeldung%20bitte%20w%C3%B6rtlich%2C%20gern%20mit%20Bildschirmfoto%20im%20Anhang%29%0A%0A%0AWie%20l%C3%A4sst%20sich%20der%20Fehler%20nachstellen%3F%20%28was%20hast%20du%20nacheinander%20gemacht%3F%29%0A1.%0A2.%0A3.%0A%0AWas%20h%C3%A4ttest%20du%20erwartet%3F%0A%0A%0AWie%20oft%20passiert%20das%3F%20%28jedes%20Mal%20%2F%20manchmal%20%2F%20einmal%29%0A%0AWie%20l%C3%A4uft%20SolarChronicle%20bei%20dir%3F%20%28Windows%20%2F%20Docker%20%2F%20Synology%29%0A%0AVersion%3A%200.4.0)) – siehe [Wo bekomme ich Hilfe?](handbuch.md#wo-bekomme-ich-hilfe)

> SolarChronicle läuft komplett auf deinem PC. Es schickt nichts ins Internet und braucht kein Konto – nur eine Verbindung zu deinem Wechselrichter im Heimnetz. (Auf Wunsch fragt es einmal am Tag nach der neuesten Versionsnummer, siehe [Handbuch](handbuch.md#version-und-updates).)

## Was du brauchst

- Windows 10 (ab Version 1809) oder Windows 11, 64 Bit
- Einen PC im selben Heimnetz wie dein Wechselrichter
- Die **IP-Adresse des Wechselrichters**, z. B. `192.168.178.20` – siehe [Die Adresse des Wechselrichters finden](#die-adresse-des-wechselrichters-finden)
- Administrator-Rechte für die Installation (Windows fragt einmal nach)

Ein installiertes .NET brauchst du nicht – alles Nötige ist im Installer enthalten.

## Programm oder Dienst?

Der Installer fragt, wie SolarChronicle laufen soll. Beides nutzt dieselben Daten; du kannst später umsteigen, indem du den Installer erneut ausführst.

| | Als Programm | Als Windows-Dienst |
|---|---|---|
| Startet | wenn du es startest | automatisch mit Windows, auch ohne Anmeldung |
| Läuft | bis du das Fenster schließt | dauerhaft im Hintergrund |
| Gut für | gelegentliches Nachsehen | PC, der ohnehin dauernd läuft – sichert die Verläufe lückenlos |
| Sichtbar als | schwarzes Fenster mit Meldungen | nichts; geöffnet wird im Browser |

> **Tipp:** Der Wechselrichter überschreibt seine 5-Minuten-Werte nach rund 90 Tagen. Wer keine Lücken möchte, sollte SolarChronicle mindestens alle paar Wochen laufen lassen – oder als Dienst einrichten.

## 1. Herunterladen

1. Öffne die Seite **[Releases](../../../releases/latest)**.
2. Lade `SolarChronicle-Setup-<Version>.exe` herunter, dazu `SHA256SUMS.txt`.
3. Optional, aber empfohlen: [Prüfsumme kontrollieren](../README.md#ist-die-datei-sicher).

Manche Browser (z. B. Edge) melden „wird selten heruntergeladen“. Klicke dann auf die drei Punkte neben dem Download → **Beibehalten** → **Trotzdem beibehalten**.

## 2. Warnung von Windows bestätigen

Weil die Datei nicht digital signiert ist, zeigt Windows beim Start:

> **Der Computer wurde durch Windows geschützt** – Microsoft Defender SmartScreen hat den Start einer unbekannten App verhindert.

Das ist bei privaten Programmen ohne gekauftes Zertifikat normal. So geht es weiter:

1. Klicke auf **Weitere Informationen**.
2. Prüfe: Bei „App“ steht `SolarChronicle-Setup-<Version>.exe`, bei „Herausgeber“ **Unbekannter Herausgeber**.
3. Klicke auf **Trotzdem ausführen**.
4. Die Frage der Benutzerkontensteuerung („Möchten Sie zulassen, dass…“) mit **Ja** beantworten.

## 3. Installer durchlaufen

1. **Hinweise** lesen („von privat für privat“) → **Weiter**.
2. **Zielordner**: Vorgabe `C:\Program Files\SolarChronicle` übernehmen → **Weiter**.
3. **Weitere Optionen** wählen:
   - **Als Windows-Dienst einrichten** – Haken setzen, wenn SolarChronicle dauerhaft laufen soll (siehe oben).
   - **Zugriff aus dem Heimnetz erlauben** – Haken lassen, wenn du auch mit Handy oder Tablet zugreifen möchtest. Es wird eine Firewall-Regel nur für *private* Netzwerke (Heimnetz) angelegt, nicht für öffentliche WLANs.
   - **Symbol auf dem Desktop** – nach Wunsch.
4. **Installieren** → **Fertigstellen**.

Am Ende startet SolarChronicle und dein Browser öffnet sich mit `http://localhost:5007`. Beim ersten Öffnen erscheint ein kurzer Hinweis zu den Nutzungsbedingungen mit der Frage, ob SolarChronicle nach neuen Versionen sehen darf – mit **Verstanden** bestätigen.

## 4. Wechselrichter eintragen

1. Im Dashboard steht oben „Kein Wechselrichter eingetragen“. Klicke auf **Adresse eintragen** (oder links auf **Einstellungen**).
2. Trage die IP-Adresse ein, z. B. `192.168.178.20`.
3. Klicke auf **Verbindung prüfen**. Erscheint „Verbunden: PV … W, Akku … %“, stimmt alles.
4. Wähle, wann die **Verläufe abgerufen** werden sollen – Vorgabe ist „Beim Öffnen fragen“.
5. Optional: Namen der Eingänge eintragen, z. B. „Südseite“ und „Westseite“.
6. **Speichern**.

Nach kurzer Zeit erscheinen die Live-Werte im Dashboard. Beim ersten Abruf der Verläufe holt SolarChronicle bis zu 90 Tage aus dem Wechselrichter – das kann eine Weile dauern. Du kannst die App währenddessen normal benutzen.

## Mit Handy oder Tablet öffnen

Öffne im Browser des Handys `http://<IP-Adresse-des-PCs>:5007`, z. B. `http://192.168.178.21:5007`.

Die IP-Adresse des PCs findest du so: Startmenü → „cmd“ eingeben → Eingabetaste → `ipconfig` eingeben. Unter deiner Netzwerkverbindung steht sie bei **IPv4-Adresse**.

> Lege dir die Seite auf dem Handy als Lesezeichen oder über „Zum Startbildschirm hinzufügen“ ab.

Klappt es nicht? Meist fehlt die Freigabe in der Windows-Firewall. Wie du sie sicher – nur für dein Heimnetz – einrichtest, steht im Handbuch unter [Mit Handy oder Tablet öffnen](handbuch.md#mit-handy-oder-tablet-öffnen).

> **Bitte keine Portfreigabe im Router einrichten.** Für den Zugriff von unterwegs gibt es einen sicheren Weg: [Von unterwegs zugreifen](handbuch.md#von-unterwegs-zugreifen).

## Wo liegen meine Daten?

Alle Daten – Datenbank und Einstellungen – liegen in **`C:\ProgramData\SolarChronicle`**. Im Startmenü gibt es dafür den Eintrag **SolarChronicle → Datenordner**.

- **Sichern:** In SolarChronicle unter *Einstellungen → Backup* auf **Jetzt sichern** klicken und die neue `.bak`-Datei aus dem Datenordner auf ein anderes Gerät kopieren ([mehr im Handbuch](handbuch.md#backup)). Für eine Kopie des ganzen Ordners samt Einstellungen SolarChronicle vorher beenden (bzw. den Dienst anhalten).
- **Umziehen** auf einen neuen PC oder eine Synology: siehe [Auf ein anderes Gerät umziehen](handbuch.md#auf-ein-anderes-gerät-umziehen).
- **Deinstallieren** lässt den Datenordner absichtlich stehen. Wer ihn nicht mehr braucht, löscht ihn von Hand.

## Aktualisieren

Neue Version herunterladen und einfach installieren – über die alte Version drüber. Der Dienst wird dabei kurz angehalten, die Daten bleiben erhalten.

## Deinstallieren

**Einstellungen → Apps → Installierte Apps → SolarChronicle → Deinstallieren.** Dienst und Firewall-Regel werden entfernt, der Datenordner bleibt (siehe oben).

## Die Adresse des Wechselrichters finden

Eine dieser Möglichkeiten führt meist zum Ziel:

- **Router**: In der Übersicht der verbundenen Geräte (FRITZ!Box: *Heimnetz → Netzwerk*) nach einem Gerät suchen, das nach dem Wechselrichter benannt ist. Tipp: Dort auch „Diesem Netzwerkgerät immer die gleiche IPv4-Adresse zuweisen“ aktivieren, damit sich die Adresse nicht ändert.
- **RCT Power App**: In den Geräte-Informationen bzw. Netzwerkeinstellungen des Wechselrichters.

## Probleme lösen

**„Wechselrichter nicht erreichbar“**
- Stimmt die IP-Adresse? Mit „Verbindung prüfen“ in den Einstellungen testen.
- Ist der Wechselrichter im selben Netz wie der PC? Gäste-WLAN trennt Geräte voneinander.
- Läuft gerade die **RCT Power App** auf einem Handy? Der Wechselrichter nimmt nur wenige gleichzeitige Verbindungen an. App schließen und kurz warten.
- Der Wechselrichter antwortet gelegentlich verzögert. SolarChronicle wiederholt Anfragen selbstständig; einzelne Aussetzer sind normal.

**Handy erreicht die Seite nicht**
- Bei der Installation die Option „Zugriff aus dem Heimnetz erlauben“ gewählt? Sonst den Installer erneut ausführen und den Haken setzen.
- Ist das Netzwerk des PCs als **privat** eingestuft? Windows-Einstellungen → Netzwerk und Internet → Ethernet bzw. WLAN → Netzwerkprofiltyp: **Privates Netzwerk**.
- Handy im selben WLAN (nicht im Gäste-WLAN, nicht über Mobilfunk)?

**Das Programm-Fenster schließt sich sofort**
- Läuft SolarChronicle bereits als Dienst? Dann ist Port 5007 belegt. Öffne einfach `http://localhost:5007` im Browser.

**Dienst prüfen**
- Windows-Taste → „Dienste“ → **SolarChronicle**. Dort lässt er sich anhalten, starten und sehen, ob er läuft. Meldungen des Dienstes stehen in der **Ereignisanzeige** unter *Windows-Protokolle → Anwendung*, Quelle „SolarChronicle“.

**Anderen Port verwenden**
- In SolarChronicle unter **Einstellungen → Erreichbarkeit** den Port eintragen, speichern und auf **Jetzt neu starten** klicken. Achtung: Die Firewall-Regel des Installers gilt nur für 5007 – für den neuen Port die Regel wie im [Handbuch](handbuch.md#mit-handy-oder-tablet-öffnen) beschrieben anlegen.
