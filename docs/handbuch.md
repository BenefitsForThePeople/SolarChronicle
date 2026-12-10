# Handbuch

SolarChronicle zeigt dir, was deine Solaranlage gerade tut und was sie geleistet hat – heute, im Monat, im Jahr und seit Beginn. Es liest die Werte direkt aus deinem RCT-Power-Wechselrichter im Heimnetz und speichert sie bei dir. Es braucht kein Internet und keine Cloud.

**Inhalt**

1. [Bevor es losgeht](#1-bevor-es-losgeht)
2. [Das Dashboard](#2-das-dashboard)
3. [Die Historie](#3-die-historie)
4. [Gespeicherte Daten und Export](#4-gespeicherte-daten-und-export)
5. [Einstellungen](#5-einstellungen)
6. [Die Begriffe erklärt](#6-die-begriffe-erklärt)
7. [Deine Daten und deine Anlage](#7-deine-daten-und-deine-anlage)
8. [Häufige Fragen](#8-häufige-fragen)

---

## 1. Bevor es losgeht

### Installation

- **Windows-PC:** [Installation unter Windows](installation-windows.md)
- **Docker** (Linux, Raspberry Pi, Server): [Installation mit Docker](installation-docker.md)
- **Synology-NAS:** [Installation auf einer Synology](installation-synology.md)

### SolarChronicle öffnen

SolarChronicle ist eine Webseite, die dein eigener Rechner bereitstellt. Du öffnest sie in jedem Browser:

- auf dem Rechner, auf dem SolarChronicle läuft: **`http://localhost:5007`**
- von Handy, Tablet oder einem anderen PC im Heimnetz: **`http://<IP-Adresse-des-Rechners>:5007`**

Die Seite passt sich an jede Bildschirmgröße an – hochkant wie quer.

### Die Adresse des Wechselrichters

SolarChronicle muss wissen, unter welcher IP-Adresse dein Wechselrichter im Heimnetz erreichbar ist, z. B. `192.168.178.20`.

- **Im Router nachsehen:** Liste der verbundenen Geräte (FRITZ!Box: *Heimnetz → Netzwerk*). Der Wechselrichter ist meist am Namen erkennbar.
- **Feste Adresse:** Stelle im Router ein, dass der Wechselrichter immer dieselbe Adresse bekommt (FRITZ!Box: beim Gerät *„Diesem Netzwerkgerät immer die gleiche IPv4-Adresse zuweisen“*). Sonst kann sie sich nach einem Neustart ändern.
- **RCT Power App:** in den Geräte- bzw. Netzwerkinformationen.

Eingetragen wird die Adresse unter [Einstellungen](#5-einstellungen).

### Die Frage beim Öffnen

Solange nichts anderes eingestellt ist, fragt SolarChronicle beim ersten Öffnen nach jedem Start:

> **Verläufe aus der Anlage abrufen?**

- **Ja, abrufen** – SolarChronicle liest die gespeicherten Verläufe aus dem Wechselrichter und sichert sie. Bis zum nächsten Neustart wird dann alle paar Minuten das Neueste nachgeholt.
- **Nein, diesmal nicht** – es wird nichts abgerufen; du siehst die bereits gespeicherten Daten und die Live-Werte. Bis zum nächsten Neustart fragt SolarChronicle nicht erneut.
- **Künftig ohne Nachfrage abrufen** – mit diesem Haken stellt SolarChronicle dauerhaft auf „Automatisch“ um. Ändern kannst du das jederzeit in den Einstellungen.

---

## 2. Das Dashboard

Das Dashboard zeigt den **aktuellen Zustand** deiner Anlage und den **heutigen Tag**. Die Live-Werte werden alle 5 Sekunden aktualisiert; oben rechts steht „Live · Stand …“ mit der Uhrzeit der letzten Abfrage.

### Bereiche ein- und ausblenden

Die runden Schaltflächen unter der Überschrift (**Energiefluss, Strings, Kennzahlen, Heute, Akku, Netz**) blenden die Bereiche ein und aus. So hältst du das Dashboard übersichtlich – etwa auf dem Handy.

### Energiefluss

Das Bild in der Mitte zeigt, **woher der Strom gerade kommt und wohin er fließt**:

| Kreis | Bedeutung |
|---|---|
| **PV** | Was die Solarmodule gerade erzeugen |
| **Netz** | Bezug aus dem Stromnetz oder Einspeisung ins Netz |
| **Akku** | Laden oder Entladen, dazu der Ladestand in Prozent |
| **Haus** | Was dein Haushalt gerade verbraucht |
| **Wechselrichter** (Mitte) | Die Leistung, die durch den Wechselrichter fließt |

Die wandernden Punkte zeigen die Richtung: Je mehr Leistung, desto schneller. Liegt ein Weg still, fließt dort gerade nichts.

### Strings

Unter dem Energiefluss stehen deine **Strings** – die Gruppen von Solarmodulen, die getrennt am Wechselrichter hängen (meist je Dachseite). Für jeden String: aktuelle Leistung, Spannung und Ertrag heute. In den [Einstellungen](#namen-der-strings) kannst du ihnen Namen geben, z. B. „Südseite“ und „Westseite“.

### Kennzahlen heute

| Kennzahl | Bedeutung |
|---|---|
| **Vermiedener Netzbezug** | Strom, den du heute nicht kaufen musstest, weil deine Anlage ihn geliefert hat (direkt oder über den Akku) |
| **Erzeugt** | Ertrag der Solarmodule heute |
| **Verbraucht** | Verbrauch deines Haushalts heute |
| **Netzbezug** | Aus dem Stromnetz bezogen |
| **Eingespeist** | Ins Stromnetz abgegeben |
| **Autarkie** | Welcher Anteil deines Verbrauchs aus der eigenen Anlage kam |
| **Eigenverbrauch** | Welcher Anteil deines Solarstroms im eigenen Haus geblieben ist |

Genaue Erklärungen unter [Die Begriffe erklärt](#6-die-begriffe-erklärt).

### Heute

Die Tageskurve zeigt **Erzeugung** (gelb, Fläche) und **Verbrauch** (violett) im Verlauf des Tages in 5-Minuten-Schritten. Fährst du mit der Maus oder dem Finger über das Diagramm, siehst du die genauen Werte zur jeweiligen Uhrzeit – in allen Diagrammen des Tages gleichzeitig.

Unter dem Diagramm lässt sich eine **Tabelle** mit Stundenwerten aufklappen.

### Akku

Der **Ladestand** des Akkus im Tagesverlauf (0–100 %). Beim Überfahren siehst du zusätzlich, ob der Akku gerade geladen oder entladen wurde.

### Netz

Ein Balken je Stunde: **nach oben** die Einspeisung (blau), **nach unten** der Netzbezug (rot). So siehst du auf einen Blick, wann du Strom abgegeben und wann du gekauft hast.

> Die Diagramme des heutigen Tages beruhen auf den Verläufen aus dem Wechselrichter. Hast du dem Abruf nicht zugestimmt, bleiben sie leer – die Live-Werte und Tageszähler oben stimmen trotzdem.

---

## 3. Die Historie

Unter **Historie** blickst du zurück.

### Zeitraum wählen

- Oben die **Ansicht**: **Tag**, **Monat**, **Jahr** oder **Gesamt**.
- Mit **‹** und **›** blätterst du einen Zeitraum zurück oder vor.
- Über das Datumsfeld springst du direkt zu einem Zeitraum.
- Ein Klick auf einen Balken oder eine Zeile der Tabelle öffnet den Zeitraum darunter – vom Jahr in den Monat, vom Monat in den Tag.

### Was du siehst

- **Kennzahlen** des Zeitraums: vermiedener Netzbezug, Erzeugung, Verbrauch, Netzbezug, Einspeisung, Autarkie und Eigenverbrauch.
- **Erzeugung und Verbrauch** als Balken je Tag, Monat oder Jahr.
- **Netz** als Balken: Einspeisung nach oben, Netzbezug nach unten.
- Eine **Tabelle** mit allen Werten und einer Summenzeile. In der Monatsansicht steht hinter jedem Datum der Wochentag.
- In der **Tagesansicht** stattdessen die Kurven des Tages wie im Dashboard.

Ein Zeitraum, der noch läuft (z. B. der aktuelle Monat), ist als **„laufend“** gekennzeichnet – seine Werte wachsen noch.

### Export für Excel

Mit **CSV für Excel** lädst du die Tabelle des gewählten Zeitraums herunter. Die Datei öffnet sich in Excel und LibreOffice direkt richtig (Semikolon, deutsches Komma, Umlaute).

---

## 4. Gespeicherte Daten und Export

Die Seite **Gespeicherte Daten** listet alle Datenreihen, die SolarChronicle aus dem Wechselrichter gesichert hat – etwa die 5-Minuten-Werte jedes Strings, den Ladestand des Akkus oder die Tages- und Monatssummen. Zu jeder Reihe siehst du, ab wann und bis wann Werte vorliegen und wie viele es sind.

**Einzelne Reihe exportieren:** Optional oben einen Zeitraum (**von** / **bis**) wählen und auf **Übernehmen** klicken, dann bei der gewünschten Reihe auf **CSV**. Ohne Zeitraum wird die ganze Reihe exportiert; **Alles** setzt den Zeitraum zurück.

---

## 5. Einstellungen

### Darstellung

Gilt nur für das Gerät und den Browser, mit dem du gerade arbeitest – Handy und PC können also verschieden eingestellt sein. Die Änderung wirkt sofort.

- **Farben:** **Wie das Gerät** (folgt der Hell/Dunkel-Einstellung von Handy oder PC), **Hell** oder **Dunkel**. Schneller geht es mit dem Knopf ☀/☾ oben in der Kopfzeile bzw. links in der Seitenleiste.
- **Schriftgröße:** **Klein**, **Mittel** oder **Groß**. Wirkt auf Texte, Tabellen und die Beschriftung der Diagramme.

> **Samsung Internet und andere Browser mit eigenem Dunkelmodus:** Manche Browser färben Webseiten selbst dunkel um – dann sehen z. B. der Wechselrichter blau statt orange und die Kreise im Energiefluss hellgrau aus. SolarChronicle teilt dem Browser mit, dass es seine Farben selbst wählt. Färbt ein Browser trotzdem um, schalte dort den Dunkelmodus für Webseiten aus (Samsung Internet: *Menü → Einstellungen → Layout und Menüs* bzw. *Dunkelmodus*) und wähle die Farben stattdessen hier.

### Wechselrichter

- **IP-Adresse im Heimnetz** eintragen, z. B. `192.168.178.20` – ohne `http://`.
- **Verbindung prüfen** fragt den Wechselrichter testweise ab. Bei Erfolg erscheint z. B. „Verbunden: PV 1.250 W, Akku 64 %“.
- Leer lassen, wenn SolarChronicle nur die bereits gespeicherten Daten zeigen soll.

Eine geänderte Adresse gilt sofort nach dem Speichern – ein Neustart ist nicht nötig.

### Neue Werte aus der Anlage abrufen

Der Wechselrichter speichert seine 5-Minuten-Werte nur rund **90 Tage**, danach überschreibt er sie. SolarChronicle sichert sie dauerhaft – aber nur, wenn du es erlaubst. Geholt wird jeweils alles, was seit dem letzten Abruf neu ist:

| Einstellung | Verhalten |
|---|---|
| **Beim Öffnen fragen** (Vorgabe) | Nach jedem Start fragt SolarChronicle beim ersten Öffnen nach. |
| **Automatisch** | Ruft ohne Nachfrage alle paar Minuten ab, solange SolarChronicle läuft. Empfohlen für Dienst, NAS und Server. |
| **Nur auf Knopfdruck** | Ruft nur ab, wenn du auf **Jetzt abrufen** drückst. |

Unter den Einstellungen siehst du, ob gerade abgerufen wird, **wie lange der Abruf schon läuft** und wie weit er ist (z. B. „Läuft seit 47 Min. – Reihe 12 von 43“, dazu ein Fortschrittsbalken). Danach steht dort, wann zuletzt abgerufen wurde und wie viele Werte neu dazukamen.

> **Der allererste Abruf dauert lange – 1 bis 2 Stunden sind normal.** Ist noch nichts gespeichert, holt SolarChronicle alle Werte der letzten rund 90 Tage, und der Wechselrichter antwortet nur langsam und mit Pausen. Darauf weisen die Abruf-Frage und die Einstellungen hin. Einzelne Reihen können mehrere Minuten brauchen, ohne dass sich der Balken bewegt – solange die Laufzeit weiterzählt, ist alles in Ordnung. Du kannst SolarChronicle währenddessen ganz normal nutzen. Danach dauert jeder Abruf nur noch Sekunden bis wenige Minuten.

### Lücken der letzten 90 Tage prüfen

Antwortet der Wechselrichter beim Abruf zwischendurch nicht, fehlen einzelne Stücke. Die **Lückenprüfung** sucht diese Lücken in den letzten rund 90 Tagen und holt nach, was die Anlage noch hat.

| Einstellung | Verhalten |
|---|---|
| **Nur auf Knopfdruck** (Vorgabe) | Prüft nur, wenn du auf **Lücken jetzt prüfen** drückst. |
| **Einmal am Tag automatisch** | Prüft höchstens einmal in 24 Stunden – auch über Neustarts hinweg, also nicht bei jedem Start. |

Eine Prüfung dauert meist 5 bis 15 Minuten. Hat die Anlage für eine Lücke auch nach **5 Versuchen** keine Werte (zum Beispiel, weil sie in der Zeit aus war), lässt SolarChronicle diese Stelle danach in Ruhe. Sie bleibt leer: SolarChronicle erfindet keine Werte und rechnet auch keine Mittelwerte hinein. In den Diagrammen erscheint sie als Lücke. Die Tages- und Monatssummen kommen ohnehin direkt aus dem Wechselrichter und sind davon nicht betroffen.

### Namen der Strings

Gib jedem String einen Namen, z. B. nach der Dachseite. Ein leeres Feld bedeutet „String A“, „String B“ usw.

### Erreichbarkeit (Port)

SolarChronicle ist standardmäßig unter Port **5007** erreichbar (`http://<Adresse>:5007`). Ist dieser Port auf deinem Rechner schon belegt oder möchtest du einen anderen, trage ihn hier ein (1024–65535).

- Der neue Port gilt **nach einem Neustart** von SolarChronicle. Unter Windows bietet die Seite dafür den Knopf **Jetzt neu starten** und zeigt die neue Adresse an.
- Die Firewall-Freigabe des Windows-Installers gilt nur für Port 5007. Bei einem anderen Port musst du die Freigabe in der Windows-Firewall selbst anpassen, sonst erreichen Handy und Tablet SolarChronicle nicht.
- **Docker und Synology:** Dort wird der Port in der `compose.yaml` festgelegt – die **linke** Zahl bei `ports`, z. B. `"5080:5007"`. Das Feld wird dann nicht angezeigt.

Vergiss nicht, unten auf **Speichern** zu klicken.

---

## 6. Die Begriffe erklärt

**Leistung (W, kW)** – wie viel Strom *in diesem Moment* fließt. Wie die Geschwindigkeit beim Auto.

**Energie (Wh, kWh)** – wie viel Strom *über eine Zeit* geflossen ist. Wie die gefahrenen Kilometer. Abgerechnet wird beim Stromversorger in kWh.

**Netzbezug** – Strom, den du aus dem öffentlichen Netz kaufst.

**Einspeisung** – Strom, den deine Anlage ins öffentliche Netz abgibt.

**Vermiedener Netzbezug** – der Teil deines Verbrauchs, den die eigene Anlage gedeckt hat:

> Vermiedener Netzbezug = Verbrauch − Netzbezug

Das ist der Strom, den du *nicht* kaufen musstest. Multipliziert mit deinem Strompreis ergibt sich, was du gespart hast.

**Autarkie** – wie unabhängig du vom Netz warst:

> Autarkie = (Verbrauch − Netzbezug) ÷ Verbrauch

100 % heißt: kein Strom aus dem Netz gekauft.

**Eigenverbrauch** – wie viel deines Solarstroms du selbst genutzt hast:

> Eigenverbrauch = (Erzeugung − Einspeisung) ÷ Erzeugung

100 % heißt: nichts eingespeist, alles selbst verbraucht oder im Akku gespeichert.

**String** – eine Reihe zusammengeschalteter Solarmodule, die gemeinsam an einem Eingang des Wechselrichters hängen.

**Ladestand (SoC)** – wie voll der Akku ist, in Prozent.

---

## 7. Deine Daten und deine Anlage

**SolarChronicle liest nur.** Es ändert keine Einstellungen am Wechselrichter und löscht dort nichts. Das ist im Programm fest gesperrt: Jede Anfrage, die keine reine Leseabfrage ist, wird verweigert, bevor sie die Anlage erreicht.

**Nichts geht ins Internet.** Alle Werte bleiben auf deinem Rechner bzw. deiner NAS. SolarChronicle meldet nichts „nach Hause“.

**Wo die Daten liegen:**

| Installation | Ordner |
|---|---|
| Windows | `C:\ProgramData\SolarChronicle` |
| Docker | Ordner `data` neben der `compose.yaml` |
| Synology | `docker/solarchronicle/data` |

Darin liegen die Datenbank `solarchronicle.db` und die Einstellungen `solarchronicle.settings.json`. **Diesen Ordner solltest du regelmäßig sichern.**

**Zugriff im Heimnetz:** SolarChronicle hat (noch) keine Anmeldung. Jeder in deinem Heimnetz, der die Adresse kennt, kann die Seite öffnen und die Einstellungen ändern. Gib SolarChronicle deshalb **nicht ins Internet frei** (keine Portfreigabe im Router).

---

## 8. Häufige Fragen

**Die Live-Werte erscheinen nicht – „Wechselrichter nicht erreichbar“.**
Adresse unter Einstellungen mit „Verbindung prüfen“ testen. Ist die RCT Power App gerade auf einem Handy geöffnet, kann der Wechselrichter vorübergehend keine weitere Verbindung annehmen – App schließen und kurz warten. Einzelne Aussetzer sind normal; SolarChronicle versucht es selbstständig weiter.

**Im Diagramm fehlen Stunden oder Tage.**
Diese Zeiten hat SolarChronicle nicht gesichert, z. B. weil der Rechner aus war oder kein Abruf erlaubt war. Liegt der Zeitraum weniger als rund 90 Tage zurück, hat der Wechselrichter die Werte meist noch: Einfach prüfen lassen (Einstellungen → **Lücken jetzt prüfen**), SolarChronicle füllt die Lücken, soweit die Anlage die Werte noch hat.

**Die Werte weichen etwas von der RCT Power App ab.**
Kleine Unterschiede durch Rundung und Zeitpunkt der Abfrage sind normal. Maßgeblich für die Abrechnung ist immer der Zähler deines Netzbetreibers.

**Kann ich SolarChronicle auf mehreren Rechnern gleichzeitig laufen lassen?**
Besser nicht: Der Wechselrichter nimmt nur wenige Verbindungen gleichzeitig an. Lass SolarChronicle an einer Stelle laufen und öffne es von allen anderen Geräten über den Browser.

**Wie wechsle ich von Windows auf Docker oder eine NAS?**
SolarChronicle am alten Ort beenden, den Datenordner (siehe [oben](#7-deine-daten-und-deine-anlage)) in den Datenordner am neuen Ort kopieren, dann dort starten.

**Ist die Datei sicher? Windows warnt vor einem unbekannten Herausgeber.**
Die Dateien sind nicht digital signiert, weil sich ein Zertifikat für ein privates Projekt nicht lohnt. Prüfe die Prüfsumme und den VirusTotal-Bericht, wie in der [Übersicht](../README.md#ist-die-datei-sicher) beschrieben.

**Kostet SolarChronicle etwas?**
Nein. Eine erweiterte Version mit zusätzlichen Funktionen ist geplant; die hier beschriebene Version bleibt kostenlos.
