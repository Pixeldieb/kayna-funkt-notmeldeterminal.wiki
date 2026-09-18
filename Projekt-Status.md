# Projekt-Status

Stand: 2026-09-18 (Testprotokoll-Fixrunde). Diese Seite fasst zusammen, wo das Projekt gerade steht — nach Themenblock, mit Verweis auf die zuständigen Issues. Für die technische Tiefe siehe die READMEs im Repo (verlinkt auf [Home](Home)).

## Kernfunktion: Meshtastic-Anbindung

| Board/Weg | Status |
|---|---|
| **SenseCAP Indicator, eingebautes SX1262** | ✅ Läuft. Echtes Meshtastic-Protokoll (Paketheader, AES-CTR, Protobuf, Kanal-Hash) — nicht nur rohes LoRa. Gegen ein reales Meshtastic-Gerät verifiziert: Broadcast bidirektional, Direktnachricht mit echtem **Anwendungs-ACK** (nicht nur Transport-ACK — ein kritischer Fund vom 2026-09-18, siehe [SenseCAP-Meshtastic](SenseCAP-Meshtastic)), NodeInfo-Austausch. |
| **XIAO ESP32-S3, externe Node über UART** | ⚠️ Grundfunktion vorhanden, aber Handshake im Feldtest nicht zuverlässig ([Issue #35](https://github.com/Pixeldieb/ESP32-S3-Meshtastic-Interface/issues/35)) — vermutlich zusätzlich eine wacklige Breadboard-Verkabelung. Blockiert die MVP-Feldtest-Verifikation in Kayna/Zeitz. |
| **Privater Kanal / PSK-Pflicht** | Auf dem SenseCAP-Board bereits umgesetzt (eigener Kanal "kayna-funkt", kurzer Preset-Schlüssel). Für den XIAO-Weg noch offen als eigenständige Anforderung, siehe [Issue #2](https://github.com/Pixeldieb/ESP32-S3-Meshtastic-Interface/issues/2) — die SenseCAP-Implementierung kann dafür als Referenz dienen. |

## Hardware-Bring-up

| Thema | Status |
|---|---|
| SenseCAP Display/Touch/LoRa-Bring-up | ✅ Abgeschlossen, ausführlich dokumentiert im [SenseCAP-README](https://github.com/Pixeldieb/ESP32-S3-Meshtastic-Interface/blob/feature/sensecap-indicator/src/sensecap/README.md) (Bootloop-Ursachen, Rendering-Glitches, SX1262-Reset-Timing — alles gelöst). |
| Netzausfallerkennung, Akku/Solar-Backup, Autonomiezeit | 📋 Geplant, nicht begonnen — [#4](https://github.com/Pixeldieb/ESP32-S3-Meshtastic-Interface/issues/4), [#5](https://github.com/Pixeldieb/ESP32-S3-Meshtastic-Interface/issues/5), [#9](https://github.com/Pixeldieb/ESP32-S3-Meshtastic-Interface/issues/9) |
| Wetterfestes Gehäuse, Blitzschutz, Sabotageerkennung | 📋 Geplant, nicht begonnen — [#6](https://github.com/Pixeldieb/ESP32-S3-Meshtastic-Interface/issues/6), [#7](https://github.com/Pixeldieb/ESP32-S3-Meshtastic-Interface/issues/7), [#8](https://github.com/Pixeldieb/ESP32-S3-Meshtastic-Interface/issues/8) |

## UI/Bedienkonzept

| Thema | Status |
|---|---|
| SenseCAP Touchscreen-Menü (Notfall-Flow, Historie, Statusleiste) | ✅ Läuft, inkl. kreisrunder Halte-Bestätigung, 2-Stationen-Sende-Anzeige, Notmeldungshistorie mit Vorgangsnummer + echtem Zeitstempel, unterschiedliche Hintergrundfarben je Bereich. |
| Einstellungen/Onboarding-UI (PIN-geschützt: Testmodus, Leitstelle, Ort) | ✅ Neu seit 2026-09-18 — siehe [SenseCAP-Einstellungen](SenseCAP-Einstellungen). Betreiber/Kontakt-Daten weiterhin hartkodiert. |
| Lageinformationen / Systeminfo Krisenstab | ✅ Lageinformationen zeigt nur noch echte empfangene Meldungen; Krisenstab zeigt ehrlich "noch nicht angebunden" statt Platzhalter-Daten (es gibt noch keine echte Krisenstab-Anbindung). |
| Physisches 6-Tasten-/Touch-Bedienkonzept (allgemein, hardware-neutral) | 📋 Grundkonzept in `ui/ui.yaml`/`ui/README.md` beschrieben, SenseCAP ist die erste konkrete Umsetzung. Siehe [#14](https://github.com/Pixeldieb/ESP32-S3-Meshtastic-Interface/issues/14). |
| Piktogramm-/Symbolsprache statt Text | 📋 Geplant — [#16](https://github.com/Pixeldieb/ESP32-S3-Meshtastic-Interface/issues/16) |
| Low-Power-Display für Status/Menüführung | 📋 Geplant — [#17](https://github.com/Pixeldieb/ESP32-S3-Meshtastic-Interface/issues/17) |
| Standby-Screen, Alarm-Blinken, Batterie/Solar/Netz-Symbol | 📋 Bewusst zurückgestellt (siehe SenseCAP-README, Abschnitt "Bekannte Platzhalter") |
| Barrierefreiheit Phase 1 (Piktogramme, große Tasten, Einbauhöhe) / Phase 2 (Audio, Braille) | 📋 Geplant — [#30](https://github.com/Pixeldieb/ESP32-S3-Meshtastic-Interface/issues/30), [#31](https://github.com/Pixeldieb/ESP32-S3-Meshtastic-Interface/issues/31) |
| Klassifikations-Taxonomie für Lagemeldungen | 📋 Geplant — [#15](https://github.com/Pixeldieb/ESP32-S3-Meshtastic-Interface/issues/15) |

## Zustandsmodell / Betrieb

| Thema | Status |
|---|---|
| Zustandsmodell der Säule (State Machine) | 📋 Nur auf dem XIAO-Board in Ansätzen vorhanden (LGE/NOR/WTG/SAB/SAUS-Codes); SenseCAP hat dieses Konzept noch nicht — [#10](https://github.com/Pixeldieb/ESP32-S3-Meshtastic-Interface/issues/10) |
| Lageeröffnung per authentifiziertem Mesh-Broadcast | 📋 Geplant — [#11](https://github.com/Pixeldieb/ESP32-S3-Meshtastic-Interface/issues/11) |
| Automatische Aktivierung bei Stromausfall + Leitstellen-Bestätigung | 📋 Geplant — [#12](https://github.com/Pixeldieb/ESP32-S3-Meshtastic-Interface/issues/12) |
| Heartbeat/Status-Telemetrie an Leitstelle | ✅ Auf SenseCAP umgesetzt (periodischer Status-Broadcast alle 15 Min., ehrlich ohne Akku-/Sabotage-Werte — Intervall am 2026-09-18 von 2 auf 15 Min. korrigiert, EU868-Duty-Cycle) — [#13](https://github.com/Pixeldieb/ESP32-S3-Meshtastic-Interface/issues/13) |
| Lokales Ereignis-Log | ✅ Umgesetzt (`events`-Serial-Kommando, SQLite-Tabelle `ereignisse`), seit 2026-09-18 auch mit Kontakt-Log für den Leitstellen-Node — [#33](https://github.com/Pixeldieb/ESP32-S3-Meshtastic-Interface/issues/33) |
| Remote-Diagnose-Telemetrie | 📋 Geplant — [#32](https://github.com/Pixeldieb/ESP32-S3-Meshtastic-Interface/issues/32) |

## Sicherheit

| Thema | Status |
|---|---|
| Kanal-PSK-Pflicht (privater Kanal statt Default) | Auf SenseCAP umgesetzt, auf XIAO offen — [#2](https://github.com/Pixeldieb/ESP32-S3-Meshtastic-Interface/issues/2) |
| Absender-Allowlist für Lagemeldungen | ✅ Umgesetzt, beide Boards (`src/common/mesh_security.h`) — sicherer Default: leere Allowlist verwirft alles — [#1](https://github.com/Pixeldieb/ESP32-S3-Meshtastic-Interface/issues/1) |
| Ratenbegrenzung gegen Storage-Flood | ⚠️ Teilweise: Ratenlimit pro Absender umgesetzt, SPIFFS-Speicherauslastungs-Überwachung noch offen — [#3](https://github.com/Pixeldieb/ESP32-S3-Meshtastic-Interface/issues/3) |

## Was als Nächstes am wichtigsten ist

1. **XIAO-Handshake stabilisieren** ([#35](https://github.com/Pixeldieb/ESP32-S3-Meshtastic-Interface/issues/35)) — blockiert die eigentliche MVP-Feldtest-Verifikation. Bewusst zurückgestellt: Entscheidung vom 2026-09-18, die Weiterentwicklung vorerst auf SenseCAP zu konzentrieren, da es seine eigene vollständige Meshtastic-Implementierung hat und die XIAO-Companion-Node nicht braucht.
2. **Scope-Entscheidung für SenseCAP-Meshtastic**: reicht die aktuelle Direktnachricht-an-eine-Leitstelle-Lösung fürs Erste, oder soll breiter (mehrere Leitstellen, echte Meshtastic-Routing-Kompatibilität) ausgebaut werden? Siehe [SenseCAP-Meshtastic](SenseCAP-Meshtastic) für den Hintergrund.
3. **Restliches Onboarding**: Betreiber/Kontakt-Daten (`stationId`, `operatorName`, `localContact`) sind noch hartkodiert — Leitstelle und Ort sind seit 2026-09-18 per Touchscreen setzbar, siehe [SenseCAP-Einstellungen](SenseCAP-Einstellungen).
4. **Speicher-Backend**: Micro-SD-Karte statt SPIFFS für die SQLite-Datenbanken — geplant, noch nicht angeschlossen. Zusätzlich motiviert durch eine am 2026-09-18 gefundene SPIFFS/SQLite-Query-Einschränkung (siehe [SenseCAP-Meshtastic](SenseCAP-Meshtastic)).
