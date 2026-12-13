# Handbuch

SolarChronicle zeigt dir, was deine Solaranlage gerade tut und was sie geleistet hat – heute, im Monat, im Jahr und seit Beginn. Es liest die Werte direkt aus deinem RCT-Power-Wechselrichter im Heimnetz und speichert sie bei dir. Es braucht kein Internet und keine Cloud.

> 💬 **Fragen oder Probleme?** Die Entwickler erreichst du über die [Issues auf GitHub](https://github.com/BenefitsForThePeople/SolarChronicle/issues/new/choose) oder ohne GitHub-Konto [per E-Mail](mailto:SolarChronicle@habmalnefrage.de?subject=SolarChronicle%200.2.0%3A%20&body=Bitte%20keine%20Passw%C3%B6rter%20oder%20andere%20privaten%20Daten%20hineinschreiben.%0A%0AWo%20ist%20der%20Fehler%20aufgetreten%3F%20%28z.%20B.%20Installation%2C%20Dashboard%2C%20Historie%2C%20Einstellungen%29%0A%0A%0AWas%20ist%20passiert%3F%20%28Fehlermeldung%20bitte%20w%C3%B6rtlich%2C%20gern%20mit%20Bildschirmfoto%20im%20Anhang%29%0A%0A%0AWie%20l%C3%A4sst%20sich%20der%20Fehler%20nachstellen%3F%20%28was%20hast%20du%20nacheinander%20gemacht%3F%29%0A1.%0A2.%0A3.%0A%0AWas%20h%C3%A4ttest%20du%20erwartet%3F%0A%0A%0AWie%20oft%20passiert%20das%3F%20%28jedes%20Mal%20%2F%20manchmal%20%2F%20einmal%29%0A%0AWie%20l%C3%A4uft%20SolarChronicle%20bei%20dir%3F%20%28Windows%20%2F%20Docker%20%2F%20Synology%29%0A%0AVersion%3A%200.2.0) – siehe [Wo bekomme ich Hilfe?](#wo-bekomme-ich-hilfe)

**Inhalt**

1. [Bevor es losgeht](#1-bevor-es-losgeht)
2. [Das Dashboard](#2-das-dashboard)
3. [Die Historie](#3-die-historie)
4. [Gespeicherte Daten und Export](#4-gespeicherte-daten-und-export)
5. [Anlagenzustand](#5-anlagenzustand)
6. [Einstellungen](#6-einstellungen)
7. [Die Begriffe erklärt](#7-die-begriffe-erklärt)
8. [Deine Daten und deine Anlage](#8-deine-daten-und-deine-anlage)
9. [Häufige Fragen](#9-häufige-fragen)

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

### Mit Handy oder Tablet öffnen

Handy oder Tablet müssen im **selben WLAN** sein wie der Rechner, auf dem SolarChronicle läuft – nicht im Gäste-WLAN und nicht über Mobilfunk.

**1. Die Adresse des Rechners herausfinden**

- **Windows:** Windows-Taste → `cmd` eingeben → Eingabetaste → `ipconfig` eingeben. Die Adresse steht bei **IPv4-Adresse**, z. B. `192.168.178.21`.
- **Synology:** dieselbe Adresse, mit der du dich bei der NAS anmeldest (ohne `:5000`).
- **FRITZ!Box:** *Heimnetz → Netzwerk* zeigt alle Geräte mit ihren Adressen. Tipp: Dort beim Rechner „Diesem Netzwerkgerät immer die gleiche IPv4-Adresse zuweisen“ anhaken, dann ändert sich die Adresse nie.

**2. Im Browser des Handys öffnen:** `http://192.168.178.21:5007` (mit deiner Adresse). Am besten gleich als Lesezeichen speichern oder wie eine App auf den Startbildschirm legen: in Chrome über das Menü ⋮ → **Zum Startbildschirm hinzufügen**, auf dem iPhone in Safari über Teilen → **Zum Home-Bildschirm**. Das Symbol (weißes „S“ mit Sonne auf dunkelblauem Grund) und der Name „SolarChronicle“ kommen dabei von selbst mit.

**3. Klappt es nicht? Dann blockiert meist die Windows-Firewall.**

Der Windows-Installer bietet dafür die Option **„Zugriff aus dem Heimnetz erlauben“**. Sie öffnet Port 5007 **nur für private Netzwerke** – also für dein Heimnetz, nicht für öffentliche WLANs im Café oder Hotel. Hast du den Haken nicht gesetzt, führe den Installer einfach noch einmal aus.

Von Hand geht es so (auch für Docker Desktop oder einen anderen Port):

1. Windows-Taste → `PowerShell` eingeben → Rechtsklick → **Als Administrator ausführen**.
2. Diesen Befehl einfügen (bei anderem Port die `5007` ersetzen) und mit der Eingabetaste bestätigen:

   ```powershell
   New-NetFirewallRule -DisplayName "SolarChronicle" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 5007 -Profile Private
   ```

3. Prüfen, dass dein Heimnetz in Windows als **privat** gilt: *Einstellungen → Netzwerk und Internet → WLAN bzw. Ethernet → dein Netzwerk → Netzwerkprofiltyp: Privates Netzwerk*. Bei „Öffentlich“ greift die Regel absichtlich nicht.

Die Regel lässt sich jederzeit wieder entfernen: `Remove-NetFirewallRule -DisplayName "SolarChronicle"` (ebenfalls als Administrator). Beim Deinstallieren von SolarChronicle wird sie automatisch entfernt.

**Synology:** Nur wenn du die Firewall der NAS eingeschaltet hast, braucht es eine Regel – siehe [Installation auf einer Synology](installation-synology.md#firewall-der-nas).

### Von unterwegs zugreifen

**Richte im Router keine Portfreigabe für SolarChronicle ein.** SolarChronicle hat (noch) keine Anmeldung – mit einer Portfreigabe könnte jeder im Internet deine Werte sehen und die Einstellungen ändern.

Wer unterwegs nachsehen möchte, nutzt stattdessen das **VPN seines Routers**. **Schritt für Schritt erklärt in der Anleitung [Von unterwegs nachsehen](von-unterwegs.md)** – mit FRITZ!Box oder ohne. Damit ist das Handy unterwegs so, als wäre es zu Hause im WLAN, und die Verbindung ist verschlüsselt. Bei der FRITZ!Box heißt das *Internet → Freigaben → VPN (WireGuard)*; AVM beschreibt die Einrichtung Schritt für Schritt. Danach öffnest du SolarChronicle unterwegs mit derselben Adresse wie zu Hause. Ein HTTPS-Zertifikat brauchst du dafür nicht – das VPN verschlüsselt die Verbindung bereits (siehe [Häufige Fragen](#9-häufige-fragen)).

**Ohne FRITZ!Box:** Viele andere Router haben ebenfalls ein VPN eingebaut (oft *WireGuard* oder *OpenVPN*) – im Handbuch des Routers nach „VPN“ suchen. Läuft SolarChronicle auf einer Synology, geht es auch mit dem kostenlosen Paket **VPN Server** aus dem Paket-Zentrum; dafür braucht es allerdings eine Portfreigabe für das VPN (nicht für SolarChronicle). Bequemer, aber über einen fremden Dienst vermittelt, sind Lösungen wie *Tailscale*: keine Portfreigabe, die Verbindung bleibt verschlüsselt, für Privatleute kostenlos – der Anbieter vermittelt aber, welche Geräte sich verbinden dürfen.

### Die Adresse des Wechselrichters

SolarChronicle muss wissen, unter welcher IP-Adresse dein Wechselrichter im Heimnetz erreichbar ist, z. B. `192.168.178.20`.

- **Im Router nachsehen:** Liste der verbundenen Geräte (FRITZ!Box: *Heimnetz → Netzwerk*). Der Wechselrichter ist meist am Namen erkennbar.
- **Feste Adresse:** Stelle im Router ein, dass der Wechselrichter immer dieselbe Adresse bekommt (FRITZ!Box: beim Gerät *„Diesem Netzwerkgerät immer die gleiche IPv4-Adresse zuweisen“*). Sonst kann sie sich nach einem Neustart ändern.
- **RCT Power App:** in den Geräte- bzw. Netzwerkinformationen.

Eingetragen wird die Adresse unter [Einstellungen](#6-einstellungen).

### Der Hinweis beim ersten Öffnen

Beim allerersten Öffnen begrüßt dich SolarChronicle mit einem kurzen Hinweis: kostenlos für deine eigene Anlage, nicht erlaubt ist, damit Geld zu verdienen (die [Nutzungsbedingungen](../LIZENZ-UND-HINWEISE.txt) im Wortlaut).

Dort fragt SolarChronicle auch, ob es **nach neuen Versionen sehen** darf. Setzt du den Haken, fragt es einmal am Tag bei GitHub nach der neuesten Versionsnummer – das ist die einzige Anfrage ins Internet, von dir wird dabei nichts übertragen. Ohne Haken wird nie nachgesehen. Ändern kannst du das jederzeit unter [Version und Updates](#version-und-updates).

Mit **Verstanden** verschwindet der Hinweis und erscheint nicht wieder.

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

Genaue Erklärungen unter [Die Begriffe erklärt](#7-die-begriffe-erklärt).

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

## 5. Anlagenzustand

Die Seite **Anlagenzustand** (auf dem Handy **Zustand**) zeigt, ob dein Wechselrichter gerade Fehler meldet und wie es dem Akku geht. SolarChronicle liest dafür den Fehlerspeicher, den Akku-Status und die Zellwerte – **nur lesend und nur, wenn du auf „Jetzt aus der Anlage lesen“ drückst**. Die Abfrage dauert meist unter einer Minute.

**Was du siehst**

- **Oben:** „Keine Fehler gemeldet“ (grün) oder die Zahl der gemeldeten Fehler (rot), dazu der Betriebszustand, z. B. *Einspeisen*.
- **Gemeldete Fehler:** jeder aktive Eintrag aus dem Fehlerspeicher mit deutschem Text. Fehler, die den Akku betreffen, sind mit **Akku** markiert.
- **Akku:** Ladestand, Gesundheit (SOH), Ladezyklen sowie die niedrigste und höchste Zellspannung und -temperatur im Moment.
- **Akkumodule:** je Modul die Seriennummer, die Zyklen und der niedrigste und höchste Wert, den eine Zelle bisher gemeldet hat – mit Zellnummer und Zeitpunkt. Spannungen außerhalb von 2,50 bis 3,65 V (dem üblichen Bereich von LFP-Zellen) sind mit ⚠ markiert. Das ist ein Hinweis, kein Urteil.
- **Technische Angaben und Rohwerte:** Seriennummern, Softwarestände und die Rohwerte, so wie die Anlage sie liefert.

Jede Abfrage wird gespeichert. Über **Abfrage** wählst du eine frühere aus – so siehst du, seit wann ein Fehler anliegt. **Bericht speichern** lädt alle Werte als Textdatei herunter, zum Beispiel für deinen Installateur.

> Die Bedeutungen der Fehler stammen aus der freien Dokumentation des RCT-Protokolls und sind nicht vom Hersteller bestätigt. Darum stehen die Rohwerte immer mit im Bericht.

**Akkufehler wie „Error Class 3“**

Meldet die RCT-App „BAT_INTERN – Error Class 3“, hat meist eine Zelle eine unplausible Spannung gemeldet, und die Akku-Steuerung sperrt den Akku. Diese Sperre schützt dich: Eine Zelle mit falscher Spannung kann ein echter Defekt sein. SolarChronicle bietet deshalb bewusst **keine** Funktion zum Zurücksetzen an. Mach eine Abfrage, speichere den Bericht und ein Bildschirmfoto der Meldung in der RCT-App und wende dich damit an deinen Installateur.

---

## 6. Einstellungen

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

### Version und Updates

Hier steht, welche Version installiert ist.

- **Täglich nachsehen** – SolarChronicle fragt einmal am Tag bei GitHub nach der neuesten Versionsnummer. Von dir wird dabei nichts übertragen: keine Werte, keine Einstellungen, keine Kennung.
- **Nicht nachsehen** – SolarChronicle geht nie ins Internet. Neue Versionen findest du dann selbst auf der [Download-Seite](https://github.com/BenefitsForThePeople/SolarChronicle/releases/latest).
- **Jetzt nachsehen** – fragt einmalig sofort nach, auch wenn die tägliche Prüfung aus ist.

Gibt es eine neue Version, erscheint oben ein Hinweis mit Link zur Download-Seite. **Installiert wird nichts von selbst** – du entscheidest, ob und wann:

- **Windows:** den neuen Installer herunterladen und über die alte Version installieren.
- **Docker:** im Ordner der `compose.yaml` `docker compose pull` und dann `docker compose up -d`.
- **Synology:** wie in der [Synology-Anleitung](installation-synology.md#aktualisieren) beschrieben.

Deine Daten bleiben bei jedem Update erhalten. Mit **Ausblenden** verschwindet der Hinweis; erst eine noch neuere Version wird wieder angezeigt.

Diese Einstellung wirkt sofort, ohne Speichern.

---

## 7. Die Begriffe erklärt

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

## 8. Deine Daten und deine Anlage

**SolarChronicle liest nur.** Es ändert keine Einstellungen am Wechselrichter und löscht dort nichts. Das ist im Programm fest gesperrt: Jede Anfrage, die keine reine Leseabfrage ist, wird verweigert, bevor sie die Anlage erreicht.

**Nichts geht ins Internet.** Alle Werte bleiben auf deinem Rechner bzw. deiner NAS. SolarChronicle meldet nichts „nach Hause“. Einzige Ausnahme, nur wenn du sie einschaltest: die tägliche Frage nach der neuesten Versionsnummer (siehe [Version und Updates](#version-und-updates)).

**Wo die Daten liegen:**

| Installation | Ordner |
|---|---|
| Windows | `C:\ProgramData\SolarChronicle` |
| Docker | Ordner `data` neben der `compose.yaml` |
| Synology | `docker/solarchronicle/data` |

Darin liegen die Datenbank `solarchronicle.db` und die Einstellungen `solarchronicle.settings.json`. **Diesen Ordner solltest du regelmäßig sichern.**

### Auf ein anderes Gerät umziehen

Deine gesammelten Werte kannst du jederzeit mitnehmen – zum Beispiel vom Windows-PC auf eine Synology. Es sind nur zwei Dateien.

1. **SolarChronicle am alten Ort beenden.** Das ist wichtig: Solange es läuft, liegen die neuesten Werte noch in Nebendateien (`solarchronicle.db-wal`, `-shm`). Beim Beenden schreibt SolarChronicle sie in die Datenbank zurück.
   - Windows als Programm: das schwarze Fenster schließen.
   - Windows als Dienst: Windows-Taste → „Dienste“ → **SolarChronicle** → **Beenden**.
   - Docker: `docker compose stop` · Synology: Container Manager → Projekt → **Aktion → Stoppen**.
2. **Die Dateien kopieren:** `solarchronicle.db` und `solarchronicle.settings.json` aus dem alten Datenordner (siehe Tabelle oben). Liegen dort noch `-wal`/`-shm`-Dateien, kopiere sie mit.
3. **Am neuen Ort installieren**, einmal starten und wieder beenden bzw. stoppen. Dabei entsteht der Datenordner.
4. **Die Dateien in den neuen Datenordner legen** und vorhandene Dateien ersetzen. Auf der Synology geht das mit der **File Station**: Ordner `docker/solarchronicle/data` öffnen → **Hochladen → Überschreiben**.
5. **Am neuen Ort starten.** Alle Werte und Einstellungen sind wieder da.

Lass SolarChronicle danach am alten Ort aus (bzw. deinstalliere es dort), damit nicht zwei Geräte gleichzeitig den Wechselrichter abfragen.

**Zugriff im Heimnetz:** SolarChronicle hat (noch) keine Anmeldung. Jeder in deinem Heimnetz, der die Adresse kennt, kann die Seite öffnen und die Einstellungen ändern. Gib SolarChronicle deshalb **nicht ins Internet frei** (keine Portfreigabe im Router).

---

## 9. Häufige Fragen

**Die Live-Werte erscheinen nicht – „Wechselrichter nicht erreichbar“.**
Adresse unter Einstellungen mit „Verbindung prüfen“ testen. Ist die RCT Power App gerade auf einem Handy geöffnet, kann der Wechselrichter vorübergehend keine weitere Verbindung annehmen – App schließen und kurz warten. Einzelne Aussetzer sind normal; SolarChronicle versucht es selbstständig weiter.

**Im Diagramm fehlen Stunden oder Tage.**
Diese Zeiten hat SolarChronicle nicht gesichert, z. B. weil der Rechner aus war oder kein Abruf erlaubt war. Liegt der Zeitraum weniger als rund 90 Tage zurück, hat der Wechselrichter die Werte meist noch: Einfach prüfen lassen (Einstellungen → **Lücken jetzt prüfen**), SolarChronicle füllt die Lücken, soweit die Anlage die Werte noch hat.

**Die Werte weichen etwas von der RCT Power App ab.**
Kleine Unterschiede durch Rundung und Zeitpunkt der Abfrage sind normal. Maßgeblich für die Abrechnung ist immer der Zähler deines Netzbetreibers.

**Kann ich SolarChronicle auf mehreren Rechnern gleichzeitig laufen lassen?**
Besser nicht: Der Wechselrichter nimmt nur wenige Verbindungen gleichzeitig an. Lass SolarChronicle an einer Stelle laufen und öffne es von allen anderen Geräten über den Browser.

**Wie wechsle ich von Windows auf Docker oder eine NAS?**
Ganz einfach, die Werte kommen mit – siehe [Auf ein anderes Gerät umziehen](#auf-ein-anderes-gerät-umziehen).

**Ist die Datei sicher? Windows warnt vor einem unbekannten Herausgeber.**
Die Dateien sind nicht digital signiert, weil sich ein Zertifikat für ein privates Projekt nicht lohnt. Prüfe die Prüfsumme und den VirusTotal-Bericht, wie in der [Übersicht](../README.md#ist-die-datei-sicher) beschrieben.

**Der Browser zeigt „Nicht sicher“ – warum kein HTTPS?**
SolarChronicle läuft nur in deinem Heimnetz und ist bewusst nicht aus dem Internet erreichbar. Dort ist eine unverschlüsselte Verbindung (http) üblich und unbedenklich – Router, Drucker oder NAS werden im Heimnetz genauso aufgerufen. Ein Zertifikat für eine Adresse im Heimnetz würde jeder Browser ohnehin als „nicht vertrauenswürdig“ melden. SolarChronicle fragt auch keine Passwörter ab, die jemand mitlesen könnte. **Unterwegs per VPN** gilt dasselbe: Das VPN verschlüsselt die ganze Strecke vom Handy bis nach Hause, ein zusätzliches HTTPS braucht es nicht. Tipp: Gäste ins Gäste-WLAN des Routers lassen, dann sehen sie dein Heimnetz gar nicht erst.

**Brauche ich eine FRITZ!Box?**
Nein. SolarChronicle läuft mit jedem Router, zu Hause im WLAN oder per Netzwerkkabel. Die FRITZ!Box wird in den Anleitungen nur als Beispiel genannt (etwa, wo man die Adresse des Wechselrichters findet). Eine Rolle spielt sie nur, wenn du **von unterwegs** nachsehen möchtest: Dann ist das VPN der FRITZ!Box ein bequemer Weg. Ohne FRITZ!Box geht es genauso, z. B. mit dem kostenlosen Tailscale. Siehe [Von unterwegs nachsehen](von-unterwegs.md).

**Kostet SolarChronicle etwas?**
Nein. Eine erweiterte Version mit zusätzlichen Funktionen ist geplant; die hier beschriebene Version bleibt kostenlos.


### Wo bekomme ich Hilfe?

Über die **[Issues auf GitHub](https://github.com/BenefitsForThePeople/SolarChronicle/issues/new/choose)**. Jede Meldung kommt direkt bei den Entwicklern an, die Antwort erscheint dort und auf Wunsch auch per E-Mail. Du brauchst dafür ein kostenloses GitHub-Konto. **Ohne Konto** schreibst du an **SolarChronicle@habmalnefrage.de** – über [diesen Link](mailto:SolarChronicle@habmalnefrage.de?subject=SolarChronicle%200.2.0%3A%20&body=Bitte%20keine%20Passw%C3%B6rter%20oder%20andere%20privaten%20Daten%20hineinschreiben.%0A%0AWo%20ist%20der%20Fehler%20aufgetreten%3F%20%28z.%20B.%20Installation%2C%20Dashboard%2C%20Historie%2C%20Einstellungen%29%0A%0A%0AWas%20ist%20passiert%3F%20%28Fehlermeldung%20bitte%20w%C3%B6rtlich%2C%20gern%20mit%20Bildschirmfoto%20im%20Anhang%29%0A%0A%0AWie%20l%C3%A4sst%20sich%20der%20Fehler%20nachstellen%3F%20%28was%20hast%20du%20nacheinander%20gemacht%3F%29%0A1.%0A2.%0A3.%0A%0AWas%20h%C3%A4ttest%20du%20erwartet%3F%0A%0A%0AWie%20oft%20passiert%20das%3F%20%28jedes%20Mal%20%2F%20manchmal%20%2F%20einmal%29%0A%0AWie%20l%C3%A4uft%20SolarChronicle%20bei%20dir%3F%20%28Windows%20%2F%20Docker%20%2F%20Synology%29%0A%0AVersion%3A%200.2.0) ist die Vorlage mit allen nötigen Angaben schon ausgefüllt. Bitte keine privaten Daten wie Name, Adresse oder Passwörter hineinschreiben – Meldungen sind öffentlich. Wie es Schritt für Schritt geht, steht in der [Übersicht](../README.md#fragen-und-hilfe).
