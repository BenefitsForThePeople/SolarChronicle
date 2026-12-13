# Von unterwegs nachsehen

Mit dieser Anleitung siehst du SolarChronicle auch von der Arbeit oder aus dem Urlaub, live wie zu Hause, auf dem Handy oder Laptop. Du brauchst etwa 10 Minuten. Es kostet nichts, und die Verbindung ist verschlüsselt.

> 💬 **Fragen oder Probleme?** Siehe [Wo bekomme ich Hilfe?](handbuch.md#wo-bekomme-ich-hilfe)

> Diese Anleitung brauchst du **nur für den Zugriff von unterwegs**. Zu Hause im WLAN funktioniert SolarChronicle mit jedem Router – auch ohne FRITZ!Box.

## Wie das funktioniert – und warum keine Portfreigabe

SolarChronicle ist absichtlich nur in deinem Heimnetz erreichbar. **Richte im Router keine Portfreigabe dafür ein** – sonst könnte jeder im Internet deine Werte sehen und die Einstellungen ändern.

Stattdessen baut dein Handy unterwegs ein **VPN** auf: eine verschlüsselte Leitung nach Hause. Für SolarChronicle sieht das Handy dann so aus, als wäre es im heimischen WLAN. Es gibt keinen Server dazwischen, der deine Werte speichert – sie kommen wie zu Hause direkt im Sekundentakt vom Wechselrichter.

## Welcher Weg passt?

| Du hast … | Dann nimm … |
|---|---|
| eine **FRITZ!Box** (ab FRITZ!OS 7.50) | [Weg A: VPN der FRITZ!Box](#weg-a-vpn-der-fritzbox) – alles bleibt bei dir |
| einen anderen Router, oder Weg A klappt nicht (siehe [Wenn es nicht klappt](#wenn-es-nicht-klappt)) | [Weg B: Tailscale](#weg-b-tailscale) – keine Router-Einstellungen nötig |

Viele andere Router (z. B. von Telekom, Vodafone, ASUS, TP-Link) haben ebenfalls ein VPN eingebaut, oft unter dem Namen *WireGuard* oder *OpenVPN*. Das funktioniert genauso wie Weg A; die Schritte stehen im Handbuch des Routers.

## Weg A: VPN der FRITZ!Box

### 1. Verbindung in der FRITZ!Box anlegen

1. Am PC im Heimnetz `http://fritz.box` öffnen und anmelden.
2. **Internet → Freigaben →** Reiter **VPN (WireGuard)** → **Verbindung hinzufügen**.
3. **Einzelnes Gerät verbinden** wählen, als Namen z. B. `Handy` eintragen und weiter.
4. Die FRITZ!Box fragt eventuell nach einer Bestätigung (Taste an der FRITZ!Box drücken oder am angeschlossenen Telefon bestätigen) oder schlägt vor, ein kostenloses **MyFRITZ!-Konto** einzurichten, damit das Handy deine FRITZ!Box im Internet findet. Beides ist normal – einfach den Anweisungen folgen.
5. Am Ende zeigt die FRITZ!Box einen **QR-Code**. Das Fenster offen lassen.

Diesen Menüpunkt gibt es nicht? Dann im Menü **System → Update** das FRITZ!OS aktualisieren. Die Modelle *FRITZ!Box 6490 Cable* und *6590 Cable* können kein WireGuard – dort [Weg B](#weg-b-tailscale) nehmen.

### 2. Handy einrichten

1. Die kostenlose App **WireGuard** installieren (App Store bzw. Google Play, Anbieter „WireGuard Development Team“).
2. In der App auf **+** tippen → **QR-Code scannen** → den QR-Code am PC-Bildschirm abfotografieren.
3. Einen Namen vergeben, z. B. `Zuhause`, und das Anlegen des VPN erlauben.

Für einen Laptop geht es genauso: Dort in der FRITZ!Box eine zweite Verbindung anlegen, die Datei mit **Einstellungen herunterladen** speichern und im WireGuard-Programm für Windows bzw. Mac mit **Tunnel aus Datei importieren** laden.

### 3. Ausprobieren

1. Am Handy das **WLAN ausschalten** (damit du wirklich „von unterwegs“ kommst).
2. In der WireGuard-App den Schalter bei `Zuhause` einschalten.
3. SolarChronicle öffnen – **mit derselben Adresse und demselben Symbol wie zu Hause**, z. B. `http://192.168.178.21:5007`.

Siehst du deine Werte, ist alles fertig. Ab jetzt gilt unterwegs: VPN einschalten, SolarChronicle antippen. Wenn du fertig bist, kannst du das VPN wieder ausschalten.

## Weg B: Tailscale

**Tailscale** ist ein Dienst, der deine Geräte über ein verschlüsseltes VPN miteinander verbindet – ganz ohne Router-Einstellungen. Für Privatleute ist er kostenlos.

Gut zu wissen, bevor du dich entscheidest:

- Du brauchst ein Konto bei Tailscale (Anmeldung z. B. mit deinem Google-, Microsoft- oder Apple-Konto).
- Die Werte von SolarChronicle laufen verschlüsselt **direkt** zwischen deinen Geräten. Tailscale vermittelt aber, welche Geräte zusammengehören, und kennt deshalb deine Geräteliste.
- SolarChronicle selbst hat mit Tailscale nichts zu tun und schickt Tailscale nichts.

### 1. Auf dem Gerät mit SolarChronicle installieren

- **Windows-PC:** Tailscale von [tailscale.com/download](https://tailscale.com/download) installieren, starten und anmelden.
- **Synology:** Im **Paket-Zentrum** nach *Tailscale* suchen, installieren und im Paket auf **Anmelden** klicken. Bei älteren Synology mit DSM 6 gibt es das Paket nicht im Paket-Zentrum; dort wird es von Hand installiert – Tailscale beschreibt das in seiner [Synology-Anleitung](https://tailscale.com/kb/1131/synology).
- **Raspberry Pi oder Linux:** wie auf [tailscale.com/download](https://tailscale.com/download) beschrieben (ein Befehl), danach `sudo tailscale up` und anmelden.

### 2. Auf dem Handy installieren

Die kostenlose App **Tailscale** installieren und mit **demselben Konto** anmelden. Das VPN in der App einschalten.

### 3. Adresse herausfinden und öffnen

In der Tailscale-App siehst du alle deine Geräte. Beim Gerät mit SolarChronicle steht eine Adresse, die mit `100.` beginnt, z. B. `100.101.102.103`. Diese im Browser des Handys öffnen, mit dem Port dahinter:

`http://100.101.102.103:5007`

Diese Adresse funktioniert zu Hause und unterwegs gleich. Lege sie am besten wie gewohnt auf den Startbildschirm (siehe [Handbuch](handbuch.md#mit-handy-oder-tablet-öffnen)).

**Seite lädt nicht, obwohl Tailscale verbunden ist?** Läuft SolarChronicle auf einem Windows-PC, muss das Netzwerk *Tailscale* dort als **privat** gelten, denn die Firewall-Regel von SolarChronicle gilt absichtlich nur für private Netzwerke. Dazu am PC PowerShell **als Administrator** öffnen und eingeben:

```powershell
Set-NetConnectionProfile -InterfaceAlias "Tailscale" -NetworkCategory Private
```

## Wenn es nicht klappt

**Das VPN verbindet sich nicht (Weg A).** Viele Kabel- und Glasfaseranschlüsse haben keine eigene IPv4-Adresse (*DS-Lite*). Die FRITZ!Box ist dann von außen nur über IPv6 erreichbar – das klappt im Mobilfunk meist, in manchen WLANs (Hotel, Firma) aber nicht. Ob dein Anschluss DS-Lite hat, zeigt die FRITZ!Box unter **Übersicht** bzw. **Internet → Online-Monitor**. In diesem Fall ist [Weg B](#weg-b-tailscale) die einfachere Lösung, weil Tailscale damit zurechtkommt.

**VPN verbunden, aber SolarChronicle lädt nicht (Weg A).** Bist du gerade im WLAN eines Bekannten, der ebenfalls eine FRITZ!Box hat? Dann haben beide Netze oft dieselben Adressen (`192.168.178.…`), und das Handy weiß nicht, wohin. Abhilfe: das WLAN am Handy ausschalten und Mobilfunk nutzen.

**Zu Hause klappt es, unterwegs nicht – auch ohne VPN-Fehler.** Prüfe, ob das VPN in der App wirklich eingeschaltet ist und ob SolarChronicle zu Hause läuft (PC an, nicht im Ruhezustand). Ein PC im Ruhezustand ist auch unterwegs nicht erreichbar – darum eignet sich eine NAS oder ein Raspberry Pi besonders gut.

**Brauche ich HTTPS?** Nein. Das VPN verschlüsselt die ganze Strecke vom Handy bis nach Hause. Dass der Browser „Nicht sicher“ anzeigt, liegt nur an der Adresse mit `http://` – siehe [Häufige Fragen](handbuch.md#9-häufige-fragen).
