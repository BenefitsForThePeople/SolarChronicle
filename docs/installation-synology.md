# Installation auf einer Synology

Diese Anleitung zeigt Schritt für Schritt, wie SolarChronicle auf einer Synology-NAS im **Container Manager** (Docker) läuft. Du brauchst kein Terminal und keine Befehle – alles geht über die Oberfläche der NAS. Rechne mit etwa 15 Minuten.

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
3. Optional: Namen der Strings eintragen.
4. **Speichern**.

Fertig! Mehr zur Bedienung im [Handbuch](handbuch.md).

## Ältere Synology mit dem Paket „Docker“

> **Ein Versuch mit vorsichtigem Optimismus:** Dieser Weg ist für ältere Synology-Modelle, auf denen es statt „Container Manager“ nur das Paket **„Docker“** gibt (DSM 6 oder DSM 7.1). Er ist **noch nicht auf allen Geräten erprobt**. Gut möglich, dass es klappt – aber versprechen können wir es nicht. Wenn es nicht funktioniert, freuen wir uns über eine [Meldung](https://github.com/BenefitsForThePeople/SolarChronicle/issues/new/choose) mit Modell und DSM-Version.

**Voraussetzungen**

- Synology mit **Intel- oder AMD-Prozessor** (64 Bit) und dem Paket **Docker** im Paket-Zentrum. Den Prozessor zeigt *Systemsteuerung → Info-Center*.
- Möglichst **1 GB Arbeitsspeicher** oder mehr.

Im alten Docker-Paket gibt es keinen Menüpunkt „Projekt“. Deshalb wird SolarChronicle hier aus einer Datei geladen und von Hand eingerichtet – ebenfalls ganz ohne Terminal.

**1. Ordner anlegen und Schreibrechte geben**

1. **File Station** → Ordner **docker** → Ordner `solarchronicle` und darin `data` anlegen (wie in [Schritt 2](#2-ordner-für-solarchronicle-anlegen)).
2. Rechtsklick auf `data` → **Eigenschaften → Berechtigung → Erstellen**.
3. Benutzer oder Gruppe: **Everyone** (bzw. „Jeder“) → Haken bei **Lesen** und **Schreiben** → **OK** → **OK**.

> Das ist nötig, weil SolarChronicle sonst nicht in den Ordner schreiben darf. Die Freigabe gilt nur für diesen einen Ordner.

**2. Programm-Datei herunterladen**

Auf der [Download-Seite](https://github.com/BenefitsForThePeople/SolarChronicle/releases/latest) die Datei `solarchronicle-<Version>-amd64.tar` auf deinen PC laden (gut 70 MB).

**3. In Docker laden**

**Docker** öffnen → links **Image** → **Hinzufügen → Aus Datei hinzufügen** → die heruntergeladene `.tar`-Datei auswählen. Das Hochladen dauert einen Moment.

**4. Container einrichten und starten**

1. Das Image `solarchronicle` auswählen → **Starten**.
2. Containername: `solarchronicle` → **Erweiterte Einstellungen**:
   - Reiter **Erweiterte Einstellungen**: **Automatischen Neustart aktivieren** anhaken.
   - Reiter **Volume**: **Ordner hinzufügen** → `docker/solarchronicle/data` → Mount-Pfad: `/data`
   - Reiter **Port-Einstellungen**: Lokaler Port `5007`, Container-Port `5007`, Typ TCP
   - Reiter **Umgebung**: Variable `TZ` mit dem Wert `Europe/Berlin` hinzufügen
3. **Übernehmen** → **Weiter** → **Fertig**.

Danach im Browser **`http://<IP-der-NAS>:5007`** öffnen und weiter wie unter [5. Einrichten](#5-einrichten).

**Klappt es nicht?** Unter **Docker → Container → solarchronicle → Details → Protokoll** stehen die Meldungen. Schick sie uns gern mit Modell und DSM-Version – entweder als [Meldung bei GitHub](https://github.com/BenefitsForThePeople/SolarChronicle/issues/new/choose) oder per E-Mail an **SolarChronicle@habmalnefrage.de**.

**Aktualisieren** geht bei diesem Weg so: neue `.tar`-Datei herunterladen und wie oben in Docker laden, den alten Container stoppen und löschen, dann einen neuen mit denselben Einstellungen anlegen. Deine Daten im Ordner `data` bleiben dabei erhalten.

## Bestehende Daten übernehmen (z. B. vom Windows-PC)

Du hast SolarChronicle bisher auf dem PC genutzt? Deine Werte kommen mit:

1. **Am PC:** SolarChronicle beenden (Fenster schließen bzw. Dienst anhalten). Dann den Datenordner öffnen (Startmenü → **SolarChronicle → Datenordner**, das ist `C:\ProgramData\SolarChronicle`) und die Dateien `solarchronicle.db` und `solarchronicle.settings.json` kopieren, z. B. auf den Desktop.
2. **Auf der NAS:** Container Manager → **Projekt** → `solarchronicle` → **Aktion → Stoppen**.
3. **File Station** → `docker/solarchronicle/data` öffnen → **Hochladen – Überschreiben** → die beiden Dateien auswählen. Lagen auf dem PC noch Dateien mit `-wal` oder `-shm` am Ende, diese mit hochladen.
4. Container Manager → Projekt → `solarchronicle` → **Aktion → Starten**.

Alle Werte und deine Einstellungen sind jetzt auf der NAS. Lass SolarChronicle auf dem PC danach aus, damit nicht zwei Geräte gleichzeitig den Wechselrichter abfragen.

## Aktualisieren

Wenn eine neue Version erscheint:

1. **Container Manager → Projekt** → `solarchronicle` auswählen.
2. **Aktion → Stoppen**.
3. Links auf **Image** → bei `ghcr.io/…/solarchronicle` erscheint „Aktualisierung verfügbar“ → **Aktualisieren**.
4. Zurück zu **Projekt** → `solarchronicle` → **Aktion → Erstellen** (bzw. **Starten**).

Deine Daten im Ordner `data` bleiben dabei erhalten.

## Sichern

Alles Wichtige liegt in **`docker/solarchronicle/data`**.

- Mit **Hyper Backup** den gemeinsamen Ordner `docker` (oder nur `docker/solarchronicle`) in die Sicherung aufnehmen.
- Oder von Hand: Projekt stoppen, den Ordner `data` per File Station kopieren, Projekt wieder starten.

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
