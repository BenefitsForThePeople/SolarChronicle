# Installation mit Docker

Docker ist ideal, wenn SolarChronicle dauerhaft auf einem Rechner laufen soll, der ohnehin immer an ist: ein kleiner Server, ein Raspberry Pi, ein Linux-PC oder eine NAS. Für die **Synology** gibt es eine eigene, bebilderte Schritt-für-Schritt-Anleitung: [Installation auf einer Synology](installation-synology.md).

> 💬 **Fragen oder Probleme?** Die Entwickler erreichst du über die [Issues auf GitHub](https://github.com/BenefitsForThePeople/SolarChronicle/issues/new/choose) oder ohne GitHub-Konto per E-Mail an **SolarChronicle@habmalnefrage.de** ([vorausgefüllte Vorlage](mailto:SolarChronicle@habmalnefrage.de?subject=SolarChronicle%200.4.0%3A%20&body=Bitte%20keine%20Passw%C3%B6rter%20oder%20andere%20privaten%20Daten%20hineinschreiben.%0A%0AWo%20ist%20der%20Fehler%20aufgetreten%3F%20%28z.%20B.%20Installation%2C%20Dashboard%2C%20Historie%2C%20Einstellungen%29%0A%0A%0AWas%20ist%20passiert%3F%20%28Fehlermeldung%20bitte%20w%C3%B6rtlich%2C%20gern%20mit%20Bildschirmfoto%20im%20Anhang%29%0A%0A%0AWie%20l%C3%A4sst%20sich%20der%20Fehler%20nachstellen%3F%20%28was%20hast%20du%20nacheinander%20gemacht%3F%29%0A1.%0A2.%0A3.%0A%0AWas%20h%C3%A4ttest%20du%20erwartet%3F%0A%0A%0AWie%20oft%20passiert%20das%3F%20%28jedes%20Mal%20%2F%20manchmal%20%2F%20einmal%29%0A%0AWie%20l%C3%A4uft%20SolarChronicle%20bei%20dir%3F%20%28Windows%20%2F%20Docker%20%2F%20Synology%29%0A%0AVersion%3A%200.4.0)) – siehe [Wo bekomme ich Hilfe?](handbuch.md#wo-bekomme-ich-hilfe)

Keine Angst vor Docker: Du brauchst nur **eine Datei** (`compose.yaml`) und **zwei Befehle**.

> Auch mit Docker bleibt alles bei dir: Aus dem Internet wird nur einmal das Programm geladen (und später Updates, wenn du sie anstößt). SolarChronicle selbst schickt nichts ins Netz (auf Wunsch fragt es nur einmal am Tag nach der neuesten Versionsnummer).

## Was ist Docker – in einem Satz

Docker startet Programme in einem abgeschlossenen „Container“, der alles mitbringt, was das Programm braucht. Du installierst also kein .NET und nichts anderes – nur Docker selbst.

## Was du brauchst

- Einen Rechner mit 64-Bit-System, der im selben Heimnetz wie der Wechselrichter ist
  - Intel/AMD (**amd64**) oder ARM (**arm64**, z. B. Raspberry Pi 4/5 mit 64-Bit-System – das gilt auch für jeden Mac: Apple-Chip = arm64, Intel = amd64)
- Etwa 200 MB Speicher für das Programm, dazu rund 50 MB Daten pro Jahr
- Die **IP-Adresse des Wechselrichters** (siehe [Handbuch](handbuch.md#die-adresse-des-wechselrichters))

## 1. Docker installieren

### Linux (Ubuntu, Debian, Raspberry Pi OS)

Im Terminal:

```bash
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker $USER
```

Danach einmal ab- und wieder anmelden (oder neu starten), damit du Docker ohne `sudo` nutzen kannst. Testen:

```bash
docker --version
docker compose version
```

Beide Befehle sollten eine Versionsnummer zeigen.

### Windows (Docker Desktop)

> Unter Windows ist der [Windows-Installer](installation-windows.md) meist die einfachere Wahl. Docker Desktop lohnt sich, wenn du ohnehin damit arbeitest.

Docker Desktop braucht das **Windows-Subsystem für Linux (WSL)**. Beides ist in etwa 15 Minuten eingerichtet:

1. **WSL installieren:** Windows-Taste → `PowerShell` eingeben → Rechtsklick → **Als Administrator ausführen**. Dann eingeben:

   ```powershell
   wsl --install
   ```

2. **Den PC neu starten.** Das ist nötig – vorher läuft Docker nicht, auch wenn die Installation schon „erfolgreich“ meldet.
3. **Docker Desktop installieren:** wieder PowerShell als Administrator öffnen und eingeben:

   ```powershell
   winget install Docker.DockerDesktop
   ```

   Alternativ den Installer von [docker.com](https://www.docker.com/products/docker-desktop/) herunterladen und ausführen.
4. **Docker Desktop starten** (Startmenü) und die Lizenzbedingungen bestätigen. Eine Anmeldung bei Docker ist nicht nötig – einfach überspringen.
5. Warten, bis unten links **„Engine running“** steht. Beim ersten Mal kann das ein, zwei Minuten dauern.

> Docker Desktop ist für private Nutzung kostenlos. Für größere Firmen verlangt Docker eine Lizenz – das betrifft dich als Privatperson nicht.

Unter Windows legst du den Ordner aus Schritt 2 so an (normale PowerShell, kein Administrator nötig):

```powershell
mkdir $HOME\solarchronicle; cd $HOME\solarchronicle
notepad compose.yaml
```

Den Inhalt aus Schritt 2 in den Editor kopieren, **Speichern**, Editor schließen. Die Befehle aus Schritt 3 und „Alltag“ funktionieren in der PowerShell genauso, immer im Ordner `solarchronicle`.

Damit Handy und Tablet SolarChronicle erreichen, braucht es eventuell noch eine Freigabe in der Windows-Firewall – siehe [Handbuch](handbuch.md#mit-handy-oder-tablet-öffnen).

### Mac

SolarChronicle läuft auf jedem Mac mit **Docker Desktop** – auf neueren Macs mit Apple-Chip (M1, M2, M3, M4 …) genauso wie auf älteren Intel-Macs. Docker wählt automatisch die passende Fassung. Eine Mac-App aus dem App Store gibt es nicht und braucht es nicht.

**1. Welcher Mac?** Apple-Menü  → **Über diesen Mac**. Steht dort „Chip: Apple M…“, ist es ein Mac mit Apple-Chip; steht dort „Prozessor: … Intel …“, ein Intel-Mac.

**2. Docker Desktop installieren:** Auf [docker.com](https://www.docker.com/products/docker-desktop/) **Download for Mac** wählen – „Apple Silicon“ bzw. „Apple Chip“ oder „Intel Chip“, je nach Schritt 1. Die heruntergeladene Datei `Docker.dmg` öffnen und das Docker-Symbol in den Ordner **Programme** ziehen.

**3. Docker Desktop starten** (Programme → Docker), die Rückfrage zum Öffnen und die Lizenzbedingungen bestätigen. Eine Anmeldung bei Docker ist nicht nötig – einfach überspringen. Warten, bis unten links **„Engine running“** steht.

> Damit SolarChronicle nach einem Neustart des Macs von selbst wieder läuft: in Docker Desktop **Einstellungen (Zahnrad) → General → „Start Docker Desktop when you sign in to your computer“** anhaken. SolarChronicle startet dann automatisch mit.

**4. SolarChronicle einrichten:** Das Programm **Terminal** öffnen (Programme → Dienstprogramme → Terminal, oder `⌘ + Leertaste` und „Terminal“ eingeben). Diese drei Zeilen nacheinander hineinkopieren und jeweils mit der Eingabetaste bestätigen:

```bash
mkdir -p ~/solarchronicle && cd ~/solarchronicle
curl -fsSLo compose.yaml https://raw.githubusercontent.com/BenefitsForThePeople/SolarChronicle/main/compose.yaml
docker compose up -d
```

Die erste Zeile legt in deinem Benutzerordner den Ordner `solarchronicle` an, die zweite lädt die fertige Datei `compose.yaml` hinein (dieselbe wie in Schritt 2 unten), die dritte startet SolarChronicle. Beim ersten Mal lädt Docker das Programm herunter, das dauert ein, zwei Minuten.

**5. Öffnen:** im Browser **`http://localhost:5007`** – weiter mit [4. Einrichten](#4-einrichten). Vom Handy im selben WLAN geht es mit `http://<Adresse-des-Macs>:5007`; die Adresse steht unter *Systemeinstellungen → WLAN → Details*. Fragt der Mac, ob Docker eingehende Verbindungen annehmen darf, mit **Erlauben** antworten.

Deine Daten liegen danach im Ordner **`solarchronicle/data`** in deinem Benutzerordner (im Finder: *Gehe zu → Benutzerordner*). Schritt 2 und 3 unten kannst du überspringen, die Abschnitte „Alltag“ und „Aktualisieren“ gelten auch für den Mac – immer im Terminal im Ordner `solarchronicle` (`cd ~/solarchronicle`).

## 2. Ordner und compose.yaml anlegen

Lege einen Ordner für SolarChronicle an, z. B. `~/solarchronicle`, und darin die Datei **`compose.yaml`**:

```bash
mkdir -p ~/solarchronicle && cd ~/solarchronicle
nano compose.yaml
```

Inhalt (zum Kopieren; dieselbe Datei liegt auch im Repository als [compose.yaml](../compose.yaml)):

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

Speichern mit `Strg+O`, Eingabetaste, Beenden mit `Strg+X`.

Was die Zeilen bedeuten:

| Zeile | Bedeutung |
|---|---|
| `image` | Welches Programm geladen wird. `latest` = immer die neueste Version. |
| `restart: unless-stopped` | Startet automatisch mit dem Rechner und nach Abstürzen neu. |
| `ports: "5007:5007"` | Unter diesem Port ist SolarChronicle erreichbar. Wenn 5007 belegt ist, nur die **linke** Zahl ändern, z. B. `"5080:5007"`. |
| `volumes: ./data:/data` | Datenbank und Einstellungen landen im Ordner `data` neben der compose.yaml. **Das ist alles, was du sichern musst.** |
| `TZ=Europe/Berlin` | Zeitzone deiner Anlage. Wichtig für richtige Uhrzeiten. |
| `user: "0:0"` | Damit SolarChronicle in den Ordner `data` schreiben darf. |

## 3. Starten

```bash
docker compose up -d
```

Beim ersten Mal lädt Docker das Programm herunter (rund 80 MB). `-d` heißt: im Hintergrund laufen lassen.

Öffne danach im Browser **`http://<Adresse-des-Rechners>:5007`**, z. B. `http://192.168.178.30:5007`. Auf dem Rechner selbst geht auch `http://localhost:5007`.

## 4. Einrichten

Links auf **Einstellungen**:

1. IP-Adresse des Wechselrichters eintragen → **Verbindung prüfen**.
2. Festlegen, wann die Verläufe abgerufen werden. Für einen Server, der immer läuft, ist **Automatisch** sinnvoll – dann sichert SolarChronicle die Daten lückenlos.
3. **Speichern**.

Mehr zur Bedienung im [Handbuch](handbuch.md).

## Alltag

| Was | Befehl (im Ordner der compose.yaml) |
|---|---|
| Läuft es? | `docker compose ps` |
| Meldungen ansehen | `docker compose logs -f` (beenden mit `Strg+C`) |
| Anhalten | `docker compose stop` |
| Wieder starten | `docker compose start` |
| **Aktualisieren** | `docker compose pull && docker compose up -d` |
| Entfernen (Daten bleiben) | `docker compose down` |

### Sichern

Am einfachsten in SolarChronicle: *Einstellungen → Backup → Jetzt sichern*. Das geht im laufenden Betrieb. Die geprüfte `.bak`-Datei liegt danach im Ordner `data`; kopiere sie auf ein anderes Gerät ([mehr im Handbuch](handbuch.md#backup)).

Der Ordner `data` enthält alles. Am sichersten kurz anhalten, kopieren, weiterlaufen lassen:

```bash
docker compose stop
cp -a data "data-sicherung-$(date +%F)"
docker compose start
```

### Bestehende Daten übernehmen

Du hattest SolarChronicle vorher schon unter Windows oder auf einem anderen Gerät? Deine Werte kommen mit: Die Dateien `solarchronicle.db` und `solarchronicle.settings.json` in den Ordner `data` legen, während der Container gestoppt ist. Schritt für Schritt: [Auf ein anderes Gerät umziehen](handbuch.md#auf-ein-anderes-gerät-umziehen).

### Bestimmte Version statt „latest“

Wer Updates lieber selbst steuert, schreibt statt `latest` eine Versionsnummer, z. B. `ghcr.io/benefitsforthepeople/solarchronicle:0.1.0`.

## Ohne Internetzugang installieren

Jede Version gibt es unter [Releases](../../../releases/latest) auch als Datei `solarchronicle-<Version>-amd64.tar` bzw. `-arm64.tar`. So lädst du sie:

```bash
docker load -i solarchronicle-0.1.0-amd64.tar
```

Danach in der compose.yaml `image: solarchronicle:0.1.0` eintragen und `docker compose up -d` ausführen.

## Probleme lösen

**Seite lädt nicht**
- `docker compose ps` – steht dort „Up“? Wenn nicht: `docker compose logs` zeigt den Grund.
- Läuft auf dem Rechner eine Firewall (z. B. `ufw`)? Port freigeben: `sudo ufw allow 5007/tcp`.

**„permission denied“ beim Ordner data**
- Die Zeile `user: "0:0"` fehlt oder wurde geändert.

**Falsche Uhrzeiten**
- `TZ=Europe/Berlin` prüfen. Danach `docker compose up -d`.

**„no matching manifest for linux/arm/v7“**
- Dein System ist 32 Bit. SolarChronicle braucht ein 64-Bit-System (beim Raspberry Pi: Raspberry Pi OS 64-bit).
