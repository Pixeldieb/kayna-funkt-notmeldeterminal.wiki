# Hardware-Bring-up & Feldtauglichkeit

Stand: 2026-09-21. Status der physischen Hardware — Bring-up-Fortschritt und
Feldtauglichkeits-Anforderungen (Stromversorgung, Gehäuse, Schutz), die noch nicht
angegangen wurden.

| Thema | Status |
|---|---|
| SenseCAP Display/Touch/LoRa-Bring-up | ✅ Abgeschlossen, ausführlich dokumentiert im [SenseCAP-README](https://github.com/Pixeldieb/kayna-funkt-notmeldeterminal/blob/feature/sensecap-indicator/src/sensecap/README.md) (Bootloop-Ursachen, Rendering-Glitches, SX1262-Reset-Timing — alles gelöst). |
| Netzausfallerkennung, Akku/Solar-Backup, Autonomiezeit | 📋 Geplant, nicht begonnen — [#4](https://github.com/Pixeldieb/kayna-funkt-notmeldeterminal/issues/4), [#5](https://github.com/Pixeldieb/kayna-funkt-notmeldeterminal/issues/5), [#9](https://github.com/Pixeldieb/kayna-funkt-notmeldeterminal/issues/9) |
| Wetterfestes Gehäuse, Blitzschutz, Sabotageerkennung | 📋 Geplant, nicht begonnen — [#6](https://github.com/Pixeldieb/kayna-funkt-notmeldeterminal/issues/6), [#7](https://github.com/Pixeldieb/kayna-funkt-notmeldeterminal/issues/7), [#8](https://github.com/Pixeldieb/kayna-funkt-notmeldeterminal/issues/8) |
| Speicher-Backend (SPIFFS + Micro-SD-Backup) | ✅ Micro-SD-**Spiegel** live verifiziert 2026-09-21 (siehe unten) — SPIFFS/SQLite bleibt die führende Datenquelle, die SD-Karte ist ein Backup, kein Ersatz (noch keine volle Migration). |
| LVGL-Bildwiederholrate | ✅ Am 2026-09-18 korrigiert (siehe unten). |

Da bewusst keine Sensorik für Batterie/Solar/Netzstatus existiert, zeigt die UI dafür
auch keine (Fake-)Werte an — siehe [UI-Bedienkonzept](UI-Bedienkonzept).

## Zwei Plattform-Bugs gefunden (2026-09-18)

- **SQLite/SPIFFS bricht bei bestimmten Query-Formen**: Queries mit WHERE-Klausel
  (selbst trivial) oder `ORDER BY` ohne `LIMIT` schlagen auf diesem Sqlite3Esp32-Setup
  mit "disk I/O error" fehl, sobald eine Tabelle ein paar Dutzend Zeilen hat — nur
  `ORDER BY x DESC LIMIT n` ganz ohne WHERE ist zuverlässig. Ausführlich dokumentiert
  als Kommentar in `src/common/lage_db.cpp`. Direkter Auslöser für den
  Micro-SD-Wunsch oben.
- **LVGL-Refreshrate war zu aggressiv für das Panel**: `full_refresh=1` (siehe
  SenseCAP-README Abschnitt 2) bedeutet jede UI-Änderung löst einen kompletten Flush
  aus, der auf die reale Panel-Framerate (~23ms) synchronisiert wartet — bei einer
  LVGL-Zielrate von 10ms ("100fps") hat LVGL ständig schneller geflusht als die
  Hardware liefern konnte, was sichtbares Flackern begünstigt hat. Auf 33ms (~30fps)
  korrigiert.

## Micro-SD-Backup über den RP2040-Co-Prozessor (2026-09-21)

Wichtiger Fund vor der Umsetzung: die Micro-SD-Karte auf diesem Board hängt am
**RP2040-Sensor-Co-Prozessor**, nicht am ESP32-S3 — bestätigt gegen Seeeds eigenen
Schaltplan und offizielle RP2040-Entwicklungs-Doku (SPI1 am RP2040: SCK=GP10,
MOSI=GP11, MISO=GP12, CS=GP13). Es gibt keinen Zugriffsweg vom ESP32-S3 aus.

Statt einer vollen bidirektionalen SQLite-über-SD-Bridge (hohe Komplexität,
ungeklärte Performance über eine serielle Verbindung) zunächst ein **Spiegel**:
SPIFFS/SQLite bleibt die führende Datenquelle, jede neue Lagemeldung und jedes
Ereignis wird zusätzlich als Zeile an den RP2040 geschickt und dort auf die SD-Karte
angehängt — best effort, blockiert nie den echten Schreibvorgang. Neue RP2040-Firmware
(ersetzt Seeeds Werks-Sensor-Firmware, die vom ESP32-Code nie ausgelesen wurde —
nichts verloren) über eine neue `env:sensecap_rp2040`-Umgebung.

Live verifiziert: RP2040 erfolgreich geflasht (automatischer Bootloader-Reset, kein
manueller Knopf nötig), SD-Karte erfolgreich gemountet, echter Notmeldung- und
Ereignis-Trigger durchläuft den Mirror-Pfad ohne Absturz. Dabei zwei reale Bugs
gefunden und gefixt: eine Drittanbieter-Schaltplan-Quelle nannte GPIO43/44 für die
ESP32↔RP2040-UART-Verbindung — die kollidierten mit diesem Boards eigener
Serial/UART0-Debug-Konsole (korrigiert auf Seeeds offiziell dokumentierte GPIO19/20);
und die klassische Arduino-"SD"-Bibliothek unterstützt in der hier aufgelösten Version
kein explizites SPI1-Objekt (arduino-picos eigene SDFS-Bibliothek stattdessen).
