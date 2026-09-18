# Hardware-Bring-up & Feldtauglichkeit

Stand: 2026-09-19. Status der physischen Hardware — Bring-up-Fortschritt und
Feldtauglichkeits-Anforderungen (Stromversorgung, Gehäuse, Schutz), die noch nicht
angegangen wurden.

| Thema | Status |
|---|---|
| SenseCAP Display/Touch/LoRa-Bring-up | ✅ Abgeschlossen, ausführlich dokumentiert im [SenseCAP-README](https://github.com/Pixeldieb/kayna-funkt-notmeldeterminal/blob/feature/sensecap-indicator/src/sensecap/README.md) (Bootloop-Ursachen, Rendering-Glitches, SX1262-Reset-Timing — alles gelöst). |
| Netzausfallerkennung, Akku/Solar-Backup, Autonomiezeit | 📋 Geplant, nicht begonnen — [#4](https://github.com/Pixeldieb/kayna-funkt-notmeldeterminal/issues/4), [#5](https://github.com/Pixeldieb/kayna-funkt-notmeldeterminal/issues/5), [#9](https://github.com/Pixeldieb/kayna-funkt-notmeldeterminal/issues/9) |
| Wetterfestes Gehäuse, Blitzschutz, Sabotageerkennung | 📋 Geplant, nicht begonnen — [#6](https://github.com/Pixeldieb/kayna-funkt-notmeldeterminal/issues/6), [#7](https://github.com/Pixeldieb/kayna-funkt-notmeldeterminal/issues/7), [#8](https://github.com/Pixeldieb/kayna-funkt-notmeldeterminal/issues/8) |
| Speicher-Backend (SPIFFS vs. Micro-SD) | 📋 Micro-SD geplant, noch nicht angeschlossen — zusätzlich motiviert durch die SQLite/SPIFFS-Einschränkung unten. |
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
