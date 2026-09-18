# kayna-funkt Notmeldeterminal — Wiki

Meshtastic-basiertes Notmeldeterminal für abgesetzte Standorte ohne Mobilfunk-/
Internetanbindung, Teil des Notmeldestellen-Projekts **kayna-funkt**. Zwei
unterstützte Boards, zwei unterschiedliche Meshtastic-Anbindungen. Diese Wiki ist
reines Einstiegspunkt/Dashboard — die technische Tiefe (Pin-Belegungen,
Bring-up-Fehlersuche, Quellenangaben) lebt in den READMEs im Repo selbst. Jede Seite
hier behandelt genau ein Themenfeld.

*(Repo/Projekt hieß bis 2026-09-19 "ESP32-S3 Interface for Meshtastic" — der alte
Name beschrieb nur noch den zweiten, mittlerweile nicht mehr priorisierten Weg.)*

## Seiten — je eine pro Themenfeld

- **[Meshtastic-Überblick](Meshtastic-Ueberblick)** — Anbindungsstatus beider Boards im Vergleich.
- **[SenseCAP Meshtastic-Integration](SenseCAP-Meshtastic)** — Detailstatus der Meshtastic-Protokoll-Implementierung auf dem SenseCAP Indicator (der aufwendigste, am weitesten fortgeschrittene Teil des Projekts).
- **[SenseCAP Einstellungen/Onboarding](SenseCAP-Einstellungen)** — die PIN-geschützte Einstellungen-Seite (Testmodus, Leitstelle, Ort).
- **[Hardware-Bring-up](Hardware-Bringup)** — Display/Touch/Funk-Bring-up-Status, Feldtauglichkeit (Stromversorgung, Gehäuse, Schutz), Speicher-Backend.
- **[UI-Bedienkonzept](UI-Bedienkonzept)** — Touchscreen-Menü, Barrierefreiheit, Piktogramme, Sprache.
- **[Zustandsmodell & Betrieb](Zustandsmodell-Betrieb)** — Zustandsmodell der Säule, Heartbeat, Ereignis-Log, Remote-Diagnose.
- **[Sicherheit](Sicherheit)** — Kanalverschlüsselung, Absender-Allowlist, Ratenbegrenzung, echte Zustellbestätigung.
- **[Roadmap](Roadmap)** — was als Nächstes am wichtigsten ist.

## Die zwei Boards

| Board | Rolle | Meshtastic-Anbindung | Status |
|---|---|---|---|
| **Seeed XIAO ESP32-S3** | Serieller Prototyp: UART-verbunden mit einer echten Meshtastic-Node (XIAO nRF52) | Externe Node über UART, `Meshtastic-arduino`-Bibliothek | Grundfunktion läuft, Handshake im Feldtest nicht immer stabil ([Issue #35](https://github.com/Pixeldieb/kayna-funkt-notmeldeterminal/issues/35)), Weiterentwicklung bewusst zurückgestellt |
| **Seeed SenseCAP Indicator (D1L)** | Eigenständiges Touchscreen-Terminal (Display/Touch/DB/Meshtastic auf einem Board) | Eingebauter SX1262, eigene Meshtastic-Protokoll-Implementierung (kein externer Node nötig) | Display/Touch/Menü/DB stabil; Meshtastic-Protokoll echt implementiert und gegen ein reales Gerät verifiziert (Broadcast + Direktnachricht mit echtem Anwendungs-ACK). Aktueller Entwicklungsfokus des Projekts. |

## Quick Links

- [Haupt-README](https://github.com/Pixeldieb/kayna-funkt-notmeldeterminal/blob/main/README.md)
- [SenseCAP Board-README](https://github.com/Pixeldieb/kayna-funkt-notmeldeterminal/blob/feature/sensecap-indicator/src/sensecap/README.md) (Branch `feature/sensecap-indicator`, noch nicht in `main` gemerged)
- [Alle offenen Issues](https://github.com/Pixeldieb/kayna-funkt-notmeldeterminal/issues)
- [Issue #36 — SenseCAP Meshtastic-Anbindung](https://github.com/Pixeldieb/kayna-funkt-notmeldeterminal/issues/36) (der zentrale Tracking-Issue für die SenseCAP-Arbeit)
