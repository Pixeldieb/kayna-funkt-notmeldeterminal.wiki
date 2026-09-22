# kayna-funkt Notmeldeterminal — Wiki

Willkommen! Diese Seiten erklären das kayna-funkt Notmeldeterminal für alle,
die nicht selbst programmieren. Jede Seite behandelt ein Thema, in einfachen
Sätzen.

## Worum geht es?

Das Notmeldeterminal ist ein Gerät für Orte ohne Handynetz und ohne Internet.
Man wählt am Bildschirm eine Notfall-Art aus (zum Beispiel Feuerwehr, Polizei
oder Krankenwagen), bestätigt, und das Gerät schickt die Meldung per Funk an
eine Leitstelle. Der Funk läuft über **Meshtastic**, ein System, das Nachrichten
von Gerät zu Gerät weiterreicht — ganz ohne Mobilfunkmast oder WLAN.

Das Projekt gehört zum größeren Notmeldestellen-Vorhaben **kayna-funkt**.

## Zwei Geräte, ein gemeinsamer Kern

Es gibt zwei Geräte-Varianten. Beide teilen sich dieselbe Grundlogik
(Meldungen speichern, Absender prüfen, echte Bestätigung abwarten) — nur wie
sie funken und wie sie bedient werden, unterscheidet sich.

**SenseCAP Indicator** — das aktuelle Hauptgerät. Ein Tablet-ähnliches Gerät
mit Touchscreen und eingebautem Funkmodul. Alles (Bildschirm, Bedienung,
Speicher, Funk) steckt in einem Gehäuse. Daran wird gerade weitergearbeitet.

**XIAO-Prototyp** — der ursprüngliche Testaufbau, mit dem alles anfing. Zwei
kleine Platinen auf einem Steckbrett, über ein Kabel verbunden: eine führt die
Software aus, die andere ist ein gewöhnliches Meshtastic-Funkgerät. Funktioniert
grundsätzlich, ist aber nicht so zuverlässig wie das SenseCAP-Gerät und wird
deshalb gerade nicht weiterentwickelt. Er bleibt als Referenz bestehen, und
weil sich später vielleicht noch andere Geräte anschließen lassen sollen —
das Projekt ist bewusst so gebaut, dass die Grundlogik nicht an ein bestimmtes
Gerät gebunden ist.

## Die Themenseiten

- **[Meshtastic im Überblick](Meshtastic-Ueberblick)** — was Meshtastic ist und wie gut es auf beiden Geräten funktioniert.
- **[SenseCAP: Wie eine Meldung ankommt](SenseCAP-Meshtastic)** — was genau passiert, wenn eine Notfallmeldung losgeschickt wird.
- **[Einstellungen am SenseCAP-Gerät](SenseCAP-Einstellungen)** — was man auf der Einstellungen-Seite ändern kann.
- **[Hardware und Technik am Gerät](Hardware-Bringup)** — was am Gerät selbst schon funktioniert und was noch fehlt.
- **[Bedienung am Bildschirm](UI-Bedienkonzept)** — wie das Menü aufgebaut ist.
- **[Zustände und Betrieb](Zustandsmodell-Betrieb)** — Betriebszustände, Lebenszeichen, Protokoll.
- **[Sicherheit](Sicherheit)** — wie verhindert wird, dass Fremde Meldungen fälschen.
- **[Einen Meshtastic-Testknoten einrichten](Meshtastic-Testknoten-einrichten)** — Anleitung, um ein gewöhnliches Meshtastic-Gerät als Gegenstelle zum Testen aufzusetzen.
- **[Testaufbau "Leitstellentest"](Testaufbau-Leitstellentest)** — aktueller Stand des eingerichteten Testgeräts, wie man damit testet, Rückbau-Infos.
- **[Was als Nächstes kommt](Roadmap)** — der Plan für die nächsten Schritte.

## Wo finde ich noch mehr?

Für technische Details (Quellcode, genaue Bauteile, Fehlersuche) gibt es die
README-Dateien direkt im Repository:

- [Haupt-README](https://github.com/Pixeldieb/kayna-funkt-notmeldeterminal/blob/main/README.md)
- [SenseCAP-Gerät im Detail](https://github.com/Pixeldieb/kayna-funkt-notmeldeterminal/blob/main/src/sensecap/README.md)
- [Alle offenen Aufgaben (Issues)](https://github.com/Pixeldieb/kayna-funkt-notmeldeterminal/issues)
