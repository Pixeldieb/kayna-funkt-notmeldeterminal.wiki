# Zustandsmodell & Betrieb

Stand: 2026-09-19. Status des Zustandsmodells der Säule (Standby/Aktiv/Sabotage/...)
und der Betriebs-/Diagnose-Funktionen (Heartbeat, Ereignis-Log, Remote-Diagnose).

| Thema | Status |
|---|---|
| Zustandsmodell der Säule (State Machine) | 📋 Nur auf dem XIAO-Board in Ansätzen vorhanden (LGE/NOR/WTG/SAB/SAUS-Codes); SenseCAP hat dieses Konzept noch nicht — [#10](https://github.com/Pixeldieb/kayna-funkt-notmeldeterminal/issues/10) |
| Lageeröffnung per authentifiziertem Mesh-Broadcast | 📋 Geplant — [#11](https://github.com/Pixeldieb/kayna-funkt-notmeldeterminal/issues/11) |
| Automatische Aktivierung bei Stromausfall + Leitstellen-Bestätigung | 📋 Geplant — [#12](https://github.com/Pixeldieb/kayna-funkt-notmeldeterminal/issues/12) |
| Heartbeat/Status-Telemetrie an Leitstelle | ✅ Auf SenseCAP umgesetzt (periodischer Status-Broadcast alle 15 Min., ehrlich ohne Akku-/Sabotage-Werte — Intervall am 2026-09-18 von 2 auf 15 Min. korrigiert, EU868-Duty-Cycle) — [#13](https://github.com/Pixeldieb/kayna-funkt-notmeldeterminal/issues/13) |
| Lokales Ereignis-Log | ✅ Umgesetzt (`events`-Serial-Kommando, SQLite-Tabelle `ereignisse`), seit 2026-09-18 auch mit Kontakt-Log für den Leitstellen-Node (Grundlage für eine künftige Krisenstab-Anzeige, siehe [UI-Bedienkonzept](UI-Bedienkonzept)) — [#33](https://github.com/Pixeldieb/kayna-funkt-notmeldeterminal/issues/33) |
| Remote-Diagnose-Telemetrie | 📋 Geplant — [#32](https://github.com/Pixeldieb/kayna-funkt-notmeldeterminal/issues/32) |
