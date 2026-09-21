# Bedienung am Bildschirm

## Das Hauptmenü

Am Bildschirm wählt man zuerst eine Kategorie (Feuerwehr, Polizei,
Krankenwagen oder Info), dann eine genauere Notfall-Art. Ausgelöst wird eine
Meldung erst, wenn man eine Bestätigung eine kurze Zeit lang festhält — ein
einzelnes versehentliches Antippen reicht nicht, um eine Meldung abzuschicken.
Danach zeigt der Bildschirm den Sendevorgang, und am Ende Erfolg oder
Fehlschlag mit Vorgangsnummer, Uhrzeit und Ort.

Unter "Info" lassen sich eingegangene Lagemeldungen ansehen. Eine geplante
Anzeige für den Krisenstab gibt es auch, sie zeigt aber ehrlich "noch nicht
angebunden", weil es dafür noch keine echte Verbindung gibt — lieber das, als
erfundene Beispieldaten zu zeigen.

## Einstellungen und Sprache

Zwei weitere Knöpfe im Hauptmenü: Sprache und Einstellungen. Details dazu
stehen auf der Seite [Einstellungen am SenseCAP-Gerät](SenseCAP-Einstellungen).
Der Sprache-Knopf zeigt aktuell ehrlich, dass es noch keine andere Sprache als
Deutsch gibt.

## Was noch geplant ist

- **Bild- statt Textsprache**: Symbole statt Wörter, damit die Bedienung auch
  ohne Deutschkenntnisse oder unter Stress schneller verständlich ist.
- **Barrierefreiheit**: größere Tasten, eine durchdachte Einbauhöhe, und später
  auch Sprachausgabe und Blindenschrift-Beschriftung.
- **Ein Standby-Bildschirm** mit Blinksignal im Notfall und einer Anzeige für
  Akku/Solar/Netzstatus — dafür fehlt aber noch die passende Sensorik am
  Gerät (siehe [Hardware und Technik](Hardware-Bringup)), deshalb gibt es hier
  bewusst noch keine Anzeige, statt erfundener Werte.
- **Eine Ordnung für Meldungsarten** (Kategorien-System für Lagemeldungen), die
  über die bisherigen vier Grundkategorien hinausgeht.

Das grundsätzliche Bedienkonzept (welche Taste macht was, wie ist ein Bildschirm
aufgebaut) ist unabhängig von der genauen Hardware beschrieben und liegt im
Repository unter `ui/ui.yaml` und `ui/README.md` — das SenseCAP-Gerät ist die
erste Umsetzung davon.
