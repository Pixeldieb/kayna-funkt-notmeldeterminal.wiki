# ESP32-S3 Interface for Meshtastic — Wiki

Notmeldestellen-Prototyp für das **kayna-funkt**-Projekt. Zwei unterstützte Boards, zwei unterschiedliche Meshtastic-Anbindungen. Diese Wiki ist ein Einstiegspunkt/Dashboard — die eigentliche technische Tiefe (Pin-Belegungen, Bring-up-Fehlersuche, Quellenangaben) lebt in den READMEs im Repo selbst; hier geht's um den Überblick.

## Seiten

- **[Projekt-Status](Projekt-Status)** — wo stehen wir gerade, Board für Board und Thema für Thema.
- **[SenseCAP Meshtastic-Integration](SenseCAP-Meshtastic)** — Detailstatus der Meshtastic-Protokoll-Implementierung auf dem SenseCAP Indicator (der aufwendigste, am weitesten fortgeschrittene Teil des Projekts).
- **[SenseCAP Einstellungen/Onboarding](SenseCAP-Einstellungen)** — die neue PIN-geschützte Einstellungen-Seite (Testmodus, Leitstelle, Ort).

## Die zwei Boards

| Board | Rolle | Meshtastic-Anbindung | Status |
|---|---|---|---|
| **Seeed XIAO ESP32-S3** | Serieller Prototyp: UART-verbunden mit einer echten Meshtastic-Node (XIAO nRF52) | Externe Node über UART, `Meshtastic-arduino`-Bibliothek | Grundfunktion läuft, Handshake im Feldtest nicht immer stabil ([Issue #35](https://github.com/Pixeldieb/ESP32-S3-Meshtastic-Interface/issues/35)) |
| **Seeed SenseCAP Indicator (D1L)** | Eigenständiges Touchscreen-Terminal (Display/Touch/DB/Meshtastic auf einem Board) | Eingebauter SX1262, eigene Meshtastic-Protokoll-Implementierung (kein externer Node nötig) | Display/Touch/Menü/DB stabil; Meshtastic-Protokoll echt implementiert und gegen ein reales Gerät verifiziert (Broadcast + Direktnachricht mit echtem Anwendungs-ACK). Aktueller Entwicklungsfokus des Projekts. |

## Quick Links

- [Haupt-README](https://github.com/Pixeldieb/ESP32-S3-Meshtastic-Interface/blob/main/README.md)
- [SenseCAP Board-README](https://github.com/Pixeldieb/ESP32-S3-Meshtastic-Interface/blob/feature/sensecap-indicator/src/sensecap/README.md) (Branch `feature/sensecap-indicator`, noch nicht in `main` gemerged)
- [Alle offenen Issues](https://github.com/Pixeldieb/ESP32-S3-Meshtastic-Interface/issues)
- [Issue #36 — SenseCAP Meshtastic-Anbindung](https://github.com/Pixeldieb/ESP32-S3-Meshtastic-Interface/issues/36) (der zentrale Tracking-Issue für die SenseCAP-Arbeit)
