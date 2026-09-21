# Einen Meshtastic-Testknoten einrichten

Um das Notmeldeterminal zu testen, braucht man ein zweites Funkgerät, das als
Gegenstelle spielt — zum Beispiel als Stand-in für die Leitstelle. Dafür wird
keine eigens programmierte Software gebraucht. Ein ganz gewöhnliches
Meshtastic-Gerät mit der offiziellen, unveränderten Meshtastic-Software reicht
völlig aus. Diese Seite erklärt Schritt für Schritt, wie man ein solches Gerät
einrichtet.

## Was man braucht

- Ein Meshtastic-kompatibles Funkgerät. In diesem Projekt wurde dafür ein
  **Seeed XIAO nRF52** verwendet, es funktioniert aber grundsätzlich mit jedem
  von Meshtastic unterstützten Gerät.
- Ein USB-Kabel, das auch Daten überträgt (nicht nur ein reines Ladekabel —
  das ist eine sehr häufige Fehlerquelle).
- Einen Computer mit einem aktuellen Chrome- oder Edge-Browser (für den
  Web-Flasher im nächsten Schritt).
- Optional ein Smartphone mit der Meshtastic-App, um das Gerät bequem per
  Bluetooth zu bedienen.

## Schritt 1: Meshtastic-Software aufspielen

1. Das Funkgerät per USB-Kabel an den Computer anschließen.
2. Im Browser die Seite [flasher.meshtastic.org](https://flasher.meshtastic.org/)
   öffnen.
3. Das eigene Gerätemodell auswählen (bei einem XIAO nRF52 entsprechend
   auswählen).
4. Den Anweisungen der Webseite folgen, um die aktuelle Firmware
   aufzuspielen. Das dauert nur wenige Minuten.

## Schritt 2: Region einstellen

Ganz wichtig: Ohne eine passende Funk-Region sendet das Gerät gar nicht. Das
Notmeldeterminal-Projekt nutzt die Region **EU_868** (Europa, 868 MHz).

Am einfachsten geht das über die Meshtastic-App auf dem Smartphone (per
Bluetooth mit dem Gerät verbinden, dann in den Funk-Einstellungen die Region
"EU_868" auswählen).

Alternativ geht es auch über den Computer mit der Meshtastic-Befehlszeile
(nur nötig, wenn man kein Smartphone benutzen möchte):

```bash
pip3 install --upgrade meshtastic
meshtastic --set lora.region EU_868
```

## Schritt 3: Die eigene Geräte-Adresse (Node-ID) finden

Jedes Meshtastic-Gerät hat eine eigene Adresse, ähnlich einer Hausnummer im
Funknetz — sie sieht aus wie `!ce0ffa28`. Diese Adresse braucht man später, um
sie am Notmeldeterminal als "Leitstelle" einzutragen (siehe
[Einstellungen am SenseCAP-Gerät](SenseCAP-Einstellungen)).

In der Meshtastic-App steht die eigene Adresse oben in der Geräteübersicht.
Über die Befehlszeile zeigt sie folgender Befehl an:

```bash
meshtastic --info
```

## Schritt 4: Erste Verbindung ausprobieren

Am einfachsten testet man zunächst auf dem öffentlichen Standardkanal, den
jedes Meshtastic-Gerät automatisch versteht — dafür ist keine weitere
Einstellung nötig. Eine über das Notmeldeterminal ausgelöste Testmeldung
sollte dann in der Meshtastic-App als eingehende Nachricht erscheinen.

## Schritt 5 (optional): Den privaten Kanal mit einrichten

Das SenseCAP-Gerät schickt echte Notfallmeldungen über einen eigenen,
privaten Kanal namens "kayna-funkt", nicht über den öffentlichen
Standardkanal (siehe [Sicherheit](Sicherheit)). Um auch diesen Kanal mit dem
Testgerät mitzulesen, muss auf dem Testgerät ein zusätzlicher Kanal mit
demselben Namen und demselben Schlüssel angelegt werden. Das geht am
bequemsten über die Meshtastic-App: dort lässt sich ein Kanal über einen
QR-Code oder eine Kanal-URL importieren, die man vom bereits eingerichteten
Gerät exportiert.

## Was ein solcher Testknoten (noch) nicht automatisch kann

Ein gewöhnliches Meshtastic-Gerät empfängt Nachrichten und zeigt sie an — es
antwortet aber nicht von selbst mit der speziellen Bestätigung, die eine
echte Leitstellen-Software später automatisch verschicken würde (siehe
[SenseCAP: Wie eine Meldung ankommt](SenseCAP-Meshtastic)). Diese Bestätigung
braucht eine technische Kennnummer aus der eingehenden Funknachricht selbst,
die in der gewöhnlichen App-Ansicht nicht angezeigt wird — von Hand
nachzustellen ist deshalb unpraktisch. Für einen einfachen Verbindungstest
reicht es aber völlig aus zu sehen, dass die Nachricht überhaupt ankommt. Der
vollständige Ablauf mit echter Bestätigung braucht am Ende eine richtige
Leitstellen-Software, die dieses Format automatisch spricht (siehe
[Was als Nächstes kommt](Roadmap)).
