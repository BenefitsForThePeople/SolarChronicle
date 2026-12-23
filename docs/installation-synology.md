# Installation auf einer Synology

Diese Anleitung zeigt Schritt für Schritt, wie SolarChronicle auf einer Synology-NAS im **Container Manager** (Docker) läuft. Du brauchst kein Terminal und keine Befehle – alles geht über die Oberfläche der NAS. Rechne mit etwa 15 Minuten.

> 💬 **Fragen oder Probleme?** Die Entwickler erreichst du über die [Issues auf GitHub](https://github.com/BenefitsForThePeople/SolarChronicle/issues/new/choose) oder ohne GitHub-Konto per E-Mail an **SolarChronicle@habmalnefrage.de** ([vorausgefüllte Vorlage](mailto:SolarChronicle@habmalnefrage.de?subject=SolarChronicle%200.4.0%3A%20&body=Bitte%20keine%20Passw%C3%B6rter%20oder%20andere%20privaten%20Daten%20hineinschreiben.%0A%0AWo%20ist%20der%20Fehler%20aufgetreten%3F%20%28z.%20B.%20Installation%2C%20Dashboard%2C%20Historie%2C%20Einstellungen%29%0A%0A%0AWas%20ist%20passiert%3F%20%28Fehlermeldung%20bitte%20w%C3%B6rtlich%2C%20gern%20mit%20Bildschirmfoto%20im%20Anhang%29%0A%0A%0AWie%20l%C3%A4sst%20sich%20der%20Fehler%20nachstellen%3F%20%28was%20hast%20du%20nacheinander%20gemacht%3F%29%0A1.%0A2.%0A3.%0A%0AWas%20h%C3%A4ttest%20du%20erwartet%3F%0A%0A%0AWie%20oft%20passiert%20das%3F%20%28jedes%20Mal%20%2F%20manchmal%20%2F%20einmal%29%0A%0AWie%20l%C3%A4uft%20SolarChronicle%20bei%20dir%3F%20%28Windows%20%2F%20Docker%20%2F%20Synology%29%0A%0AVersion%3A%200.4.0)) – siehe [Wo bekomme ich Hilfe?](handbuch.md#wo-bekomme-ich-hilfe)

Die Bezeichnungen beziehen sich auf **DSM 7.2**. In anderen Versionen können Menüpunkte leicht anders heißen.

> Auch auf der NAS bleibt alles bei dir: Aus dem Internet wird nur einmal das Programm geladen (und später Updates, wenn du sie anstößt). SolarChronicle selbst schickt nichts ins Netz (auf Wunsch fragt es nur einmal am Tag nach der neuesten Versionsnummer), und die Daten liegen in einem Ordner auf deiner NAS.

## Was du brauchst

- Eine Synology, auf der das Paket **Container Manager** verfügbar ist. Das sind die meisten Plus-Modelle (z. B. DS220+, DS224+, DS923+) und einige andere. Ob dein Modell dabei ist, zeigt das Paket-Zentrum: Findest du dort „Container Manager“, passt es.
  - Gibt es bei dir nur das Paket **„Docker“** (ältere Synology mit DSM 6 oder 7.1)? Dann versuch es mit dem Weg unter [Ältere Synology mit dem Paket „Docker“](#ältere-synology-mit-dem-paket-docker).
- Ein Benutzerkonto mit Administrator-Rechten auf der NAS
- Die **IP-Adresse des Wechselrichters** (siehe [Handbuch](handbuch.md#die-adresse-des-wechselrichters))
- Die NAS im selben Heimnetz wie der Wechselrichter

## 1. Container Manager installieren

1. Im Browser bei der NAS anmelden (DSM).
2. **Paket-Zentrum** öffnen.
3. Nach **Container Manager** suchen → **Installieren**.

Dabei legt die NAS automatisch einen gemeinsamen Ordner namens **docker** an.

## 2. Ordner für SolarChronicle anlegen

1. **File Station** öffnen.
2. Den Ordner **docker** öffnen.
3. **Erstellen → Ordner erstellen** → Name: `solarchronicle` → **OK**.
4. In `solarchronicle` noch einen Ordner **`data`** anlegen.

Ergebnis: `docker/solarchronicle/data`. In `data` legt SolarChronicle später Datenbank und Einstellungen ab.

## 3. Projekt anlegen

1. **Container Manager** öffnen.
2. Links auf **Projekt** → **Erstellen**.
3. Ausfüllen:
   - **Projektname:** `solarchronicle`
   - **Pfad:** über **Festlegen** den Ordner `docker/solarchronicle` wählen
   - **Quelle:** **docker-compose.yml erstellen**
4. In das Textfeld diesen Inhalt kopieren:

```yaml
services:
  solarchronicle:
    image: ghcr.io/benefitsforthepeople/solarchronicle:latest
    container_name: solarchronicle
    restart: unless-stopped
    ports:
      - "5007:5007"
    volumes:
      - ./data:/data
    environment:
      - TZ=Europe/Berlin
    user: "0:0"
```

> **Wichtig:** Die Einrückungen (Leerzeichen am Zeilenanfang) gehören dazu. Am besten den Text komplett kopieren und nichts daran ändern.

> **Warum `user: "0:0"`?** Diese Zeile sorgt dafür, dass SolarChronicle in den Ordner `data` schreiben darf. Ohne sie scheitert es auf vielen NAS an fehlenden Schreibrechten – das ist der häufigste Fehler. Du musst dafür an den Ordnerrechten in DSM nichts ändern. SolarChronicle kommt trotzdem nur an diesen einen Ordner heran, nicht an deine anderen Dateien.

5. **Weiter**.
6. **Webportal-Einstellungen**: nichts ankreuzen → **Weiter**.
7. Zusammenfassung prüfen, **„Projekt nach der Erstellung starten“** angehakt lassen → **Fertig**.

Die NAS lädt jetzt das Programm herunter (rund 80 MB) und startet es. Im Fenster erscheinen dabei Meldungen; am Ende steht „Exit Code: 0“ bzw. das Projekt wird als **Wird ausgeführt** angezeigt.

## 4. SolarChronicle öffnen

Im Browser: **`http://<IP-der-NAS>:5007`** – z. B. `http://192.168.178.10:5007`.

Die IP-Adresse der NAS ist dieselbe, mit der du dich bei DSM anmeldest (ohne `:5000` bzw. `:5001`).

### Firewall der NAS

Nur nötig, wenn du in DSM die Firewall eingeschaltet hast:

**Systemsteuerung → Sicherheit → Firewall → Regeln bearbeiten → Erstellen**
- Ports: **Benutzerdefiniert** → **Ziel-Port** `5007`, Protokoll **TCP**
- Quell-IP: **Spezifische IP** → **Subnetz** deines Heimnetzes, z. B. `192.168.178.0` / `255.255.255.0`
- Aktion: **Zulassen** → **OK**, Regel ganz nach oben schieben → **Speichern**

## 5. Einrichten

In SolarChronicle links auf **Einstellungen**:

1. **IP-Adresse des Wechselrichters** eintragen → **Verbindung prüfen**. Es sollte „Verbunden: PV … W, Akku … %“ erscheinen.
2. **Verläufe abrufen**: Für eine NAS, die ohnehin rund um die Uhr läuft, ist **Automatisch** die beste Wahl – dann sichert SolarChronicle die Werte lückenlos, bevor der Wechselrichter sie nach rund 90 Tagen überschreibt.
3. Optional: Namen der Eingänge eintragen.
4. **Speichern**.

Fertig! Mehr zur Bedienung im [Handbuch](handbuch.md).

## Ältere Synology mit dem Paket „Docker“

> **Ein Versuch mit vorsichtigem Optimismus:** Dieser Weg ist für ältere Synology-Modelle, auf denen es statt „Container Manager“ nur das Paket **„Docker“** gibt (DSM 6 oder DSM 7.1). Er ist **noch nicht auf allen Geräten erprobt**. Gut möglich, dass es klappt – aber versprechen können wir es nicht. Wenn es nicht funktioniert, freuen wir uns über eine [Meldung](https://github.com/BenefitsForThePeople/SolarChronicle/issues/new/choose) mit Modell und DSM-Version.

**Voraussetzungen**

- Synology mit **Intel- oder AMD-Prozessor** (64 Bit) und dem Paket **Docker** im Paket-Zentrum. Den Prozessor zeigt *Systemsteuerung → Info-Center*.
- Möglichst **1 GB Arbeitsspeicher** oder mehr.

Im alten Docker-Paket gibt es keinen Menüpunkt „Projekt“. Deshalb wird SolarChronicle hier aus einer Datei geladen und von Hand eingerichtet – ebenfalls ganz ohne Terminal.

> **„Von URL hinzufügen“ funktioniert hier nicht.** Das alte Docker-Paket lädt Programme nur von Docker Hub und meldet bei unserer Adresse „Registrierung hat schlechtes Ergebnis zurückgegeben“. Deshalb der Weg über die Datei.

**1. Ordner anlegen und Schreibrechte geben**

1. **File Station** → Ordner **docker** → Ordner `solarchronicle` und darin `data` anlegen (wie in [Schritt 2](#2-ordner-für-solarchronicle-anlegen)).
2. Rechtsklick auf `data` → **Eigenschaften → Berechtigung → Erstellen**.
3. Benutzer oder Gruppe: **Everyone** (bzw. „Jeder“) → Haken bei **Lesen** und **Schreiben**, bei **„Anwenden auf“** die Einstellung **„Diesen Ordner, Unterordner und Dateien“** → **OK**.
4. Unten **„Auf diesen Ordner, Unterordner und Dateien anwenden“** anhaken → **OK**.

> Das ist nötig, weil SolarChronicle sonst nicht in den Ordner schreiben darf. Die Freigabe gilt nur für diesen einen Ordner. Fehlt sie, steht im Protokoll „SQLite Error 14: unable to open database file“ und der Container startet immer wieder neu.

**2. Programm-Datei herunterladen und auf die Synology kopieren**

1. Am PC auf der [Download-Seite](https://github.com/BenefitsForThePeople/SolarChronicle/releases/latest) die Datei `solarchronicle-<Version>-amd64.tar` herunterladen (gut 70 MB). Sie landet im Download-Ordner deines PCs.
2. Die Synology kann nicht auf deinen PC zugreifen – die Datei muss also erst auf die NAS: In DSM die **File Station** öffnen → Ordner `docker/solarchronicle` öffnen → **Hochladen – Überspringen** → die heruntergeladene Datei auswählen. Warten, bis das Hochladen fertig ist.

**3. In Docker laden**

**Docker** öffnen → links **Image** → **Hinzufügen → Aus Datei hinzufügen** → im Ordner `docker/solarchronicle` die `.tar`-Datei auswählen. Das Einlesen dauert einen Moment.

Danach kannst du die `.tar`-Datei in der File Station wieder löschen – Docker hat sich das Programm gemerkt.

**4. Container einrichten und starten**

1. Das Image `solarchronicle` mit dem Tag **`latest`** auswählen → **Starten**. (Wichtig für spätere Updates – siehe unten.)
2. Containername: `solarchronicle` → **Erweiterte Einstellungen**:
   - Reiter **Erweiterte Einstellungen**: **Automatischen Neustart aktivieren** anhaken.
   - Reiter **Volume**: **Ordner hinzufügen** → `docker/solarchronicle/data` → Mount-Pfad: `/data`
   - Reiter **Port-Einstellungen**: Der Assistent schlägt als lokalen Port „Automatisch“ vor. **Unbedingt einen festen Port eintragen – empfohlen `5007`** (Container-Port `5007`, Typ TCP). Sonst vergibt Docker eine zufällige Nummer wie 49190, und unter Port 5007 kommt „Verbindung verweigert“. Außerdem ändert sich die Nummer dann bei jedem Aktualisieren – gespeicherte Lesezeichen und Startbildschirm-Symbole auf Handy, Tablet und PC funktionieren danach nicht mehr.
   - Reiter **Umgebung**: Dort steht schon `TZ` mit `Europe/Berlin`. Wohnst du in einer anderen Zeitzone, den Wert hier ändern.
3. **Übernehmen** → **Weiter** → **Fertig**.

Danach im Browser **`http://<IP-der-NAS>:5007`** öffnen und weiter wie unter [5. Einrichten](#5-einrichten).

**Klappt es nicht?** Unter **Docker → Container → solarchronicle → Details → Protokoll** stehen die Meldungen. Schick sie uns gern mit Modell und DSM-Version – entweder als [Meldung bei GitHub](https://github.com/BenefitsForThePeople/SolarChronicle/issues/new/choose) oder per E-Mail an **SolarChronicle@habmalnefrage.de**.

**Aktualisieren** sollte bei diesem Weg so gehen – deine Daten im Ordner `data` bleiben dabei immer erhalten:

1. Neue `.tar`-Datei herunterladen, per File Station nach `docker/solarchronicle` kopieren und wie in Schritt 3 in Docker laden. Sie übernimmt den Namen `solarchronicle:latest`.
2. **Container** → `solarchronicle` auswählen → **stoppen**.
3. **Aktion → Zurücksetzen** wählen (nicht „Löschen“). Docker baut den Container dann mit allen bisherigen Einstellungen neu auf – diesmal mit der neuen Version.
4. Container wieder **starten**.

> **Andere Portnummer nach dem Zurücksetzen?** Dann steht der lokale Port noch auf „Automatisch“. Einmal fest einstellen: Container **stoppen** → **Bearbeiten** → Reiter **Port-Einstellungen** → beim Container-Port `5007` als lokalen Port `5007` eintragen → **Übernehmen** → **starten**. Ab dann bleibt die Adresse `http://<IP-der-NAS>:5007` immer gleich.

Klappt das „Zurücksetzen“ bei deinem Gerät nicht, geht es auch von Hand: alten Container stoppen und löschen, dann wie in Schritt 4 einen neuen mit denselben Einstellungen anlegen. Tipp: Unter **Container → Einstellungen → Exportieren** kannst du die Einstellungen vorher sichern und später mit **Importieren** wiederherstellen.

> Container, die mit Version 0.1.0 angelegt wurden, kennen den Namen `latest` noch nicht. Sie müssen beim Umstieg auf 0.1.1 **einmal** von Hand neu angelegt werden. Danach geht es mit „Zurücksetzen“.

## Bestehende Daten übernehmen (z. B. vom Windows-PC)

Du hast SolarChronicle bisher auf dem PC genutzt? Deine Werte kommen mit:

1. **Am PC:** SolarChronicle beenden (Fenster schließen bzw. Dienst anhalten). Dann den Datenordner öffnen (Startmenü → **SolarChronicle → Datenordner**, das ist `C:\ProgramData\SolarChronicle`) und die Dateien `solarchronicle.db` und `solarchronicle.settings.json` kopieren, z. B. auf den Desktop.
2. **Auf der NAS:** Container Manager → **Projekt** → `solarchronicle` → **Aktion → Stoppen**.
3. **File Station** → `docker/solarchronicle/data` öffnen → **Hochladen – Überschreiben** → die beiden Dateien auswählen. Lagen auf dem PC noch Dateien mit `-wal` oder `-shm` am Ende, diese mit hochladen.
4. Container Manager → Projekt → `solarchronicle` → **Aktion → Starten**.

Alle Werte und deine Einstellungen sind jetzt auf der NAS. Lass SolarChronicle auf dem PC danach aus, damit nicht zwei Geräte gleichzeitig den Wechselrichter abfragen.

**Mit dem alten Paket „Docker“** geht es genauso, nur heißen die Schritte anders: statt „Projekt stoppen/starten“ unter **Docker → Container** den Container `solarchronicle` stoppen bzw. starten. Zusätzlich vor dem Start:

- Liegen in `data` noch `solarchronicle.db-wal` und `solarchronicle.db-shm` vom ersten Test, diese **löschen** – sie gehören zur leeren Test-Datenbank.
- Rechtsklick auf `data` → **Eigenschaften → Berechtigung** → **„Auf diesen Ordner, Unterordner und Dateien anwenden“** anhaken → **OK**. Sonst darf SolarChronicle die hochgeladenen Dateien nicht öffnen („Access to the path is denied“).

## Aktualisieren

Wenn eine neue Version erscheint:

1. **Container Manager → Projekt** → `solarchronicle` auswählen.
2. **Aktion → Stoppen**.
3. Links auf **Image** → bei `ghcr.io/…/solarchronicle` erscheint „Aktualisierung verfügbar“ → **Aktualisieren**.
4. Zurück zu **Projekt** → `solarchronicle` → **Aktion → Erstellen** (bzw. **Starten**).

Deine Daten im Ordner `data` bleiben dabei erhalten.

## Sichern

Alles Wichtige liegt in **`docker/solarchronicle/data`**.

- Am einfachsten in SolarChronicle: *Einstellungen → Backup → Jetzt sichern*. Das geht im laufenden Betrieb. Die geprüfte `.bak`-Datei liegt danach im Ordner `data`; kopiere sie auf ein anderes Gerät ([mehr im Handbuch](handbuch.md#backup)).
- Mit **Hyper Backup** den gemeinsamen Ordner `docker` (oder nur `docker/solarchronicle`) in die Sicherung aufnehmen. Für eine zuverlässige Sicherung das Projekt vorher stoppen und danach wieder starten.
- Oder von Hand: Projekt stoppen, den Ordner `data` per File Station kopieren, Projekt wieder starten.

Warum stoppen? Solange SolarChronicle läuft, liegen die neuesten Werte teilweise noch in Nebendateien (`solarchronicle.db-wal`, `-shm`). Eine Kopie der Datenbank selbst kann im laufenden Betrieb deshalb unvollständig oder unbrauchbar sein. Durch die kurze Pause geht normalerweise nichts verloren: Der Wechselrichter behält die 5-Minuten-Werte rund 90 Tage, SolarChronicle holt sie beim nächsten Abruf nach.

## Meldungen ansehen

**Container Manager → Container** → `solarchronicle` → **Details** → Reiter **Protokoll**. Dort steht z. B., ob der Wechselrichter erreichbar ist und wie viele Werte beim Abgleich gespeichert wurden.

## Probleme lösen

**„Image nicht gefunden“ / Download schlägt fehl**
- Hat die NAS Internetzugang? (Systemsteuerung → Netzwerk → Allgemein: Standard-Gateway und DNS gesetzt?)
- Ist die Zeile `image:` genau so übernommen?

**Projekt startet, Seite lädt aber nicht**
- Richtige Adresse mit `:5007` am Ende? `http://`, nicht `https://`.
- Firewall der NAS (siehe oben)?
- Port 5007 schon belegt? Dann in der Projekt-Konfiguration die **linke** Zahl ändern, z. B. `"5080:5007"`, und `http://<IP-der-NAS>:5080` öffnen.

**„Wechselrichter nicht erreichbar“**
- Adresse in den Einstellungen mit „Verbindung prüfen“ testen.
- Ist die RCT Power App gerade auf einem Handy offen? Der Wechselrichter nimmt nur wenige Verbindungen gleichzeitig an.

**„Permission denied“ in den Meldungen**
- Die Zeile `user: "0:0"` fehlt. Projekt stoppen, **Aktion → Bearbeiten**, Zeile ergänzen, speichern und neu erstellen.

**Falsche Uhrzeiten**
- `TZ=Europe/Berlin` in der Projekt-Konfiguration prüfen.
