# UI / Bedienkonzept

Stand: 2026-09-19. Status des Touchscreen-Bedienkonzepts und der allgemeinen,
hardware-neutralen UI-Anforderungen. Für die neue Einstellungen-Seite im Speziellen
siehe [SenseCAP-Einstellungen](SenseCAP-Einstellungen).

| Thema | Status |
|---|---|
| SenseCAP Touchscreen-Menü (Notfall-Flow, Historie, Statusleiste) | ✅ Läuft, inkl. kreisrunder Halte-Bestätigung, 2-Stationen-Sende-Anzeige, Notmeldungshistorie mit Vorgangsnummer + echtem Zeitstempel, unterschiedliche Hintergrundfarben je Bereich (Testprotokoll-Fixrunde 2026-09-18). |
| Einstellungen/Onboarding-UI (PIN-geschützt: Testmodus, Leitstelle, Ort) | ✅ Neu seit 2026-09-18 — siehe [SenseCAP-Einstellungen](SenseCAP-Einstellungen). Betreiber/Kontakt-Daten weiterhin hartkodiert. |
| Lageinformationen / Systeminfo Krisenstab | ✅ Lageinformationen zeigt nur noch echte empfangene Meldungen; Krisenstab zeigt ehrlich "noch nicht angebunden" statt Platzhalter-Daten (es gibt noch keine echte Krisenstab-Anbindung). |
| Physisches 6-Tasten-/Touch-Bedienkonzept (allgemein, hardware-neutral) | 📋 Grundkonzept in `ui/ui.yaml`/`ui/README.md` beschrieben, SenseCAP ist die erste konkrete Umsetzung. Siehe [#14](https://github.com/Pixeldieb/kayna-funkt-notmeldeterminal/issues/14). |
| Piktogramm-/Symbolsprache statt Text | 📋 Geplant — [#16](https://github.com/Pixeldieb/kayna-funkt-notmeldeterminal/issues/16) |
| Low-Power-Display für Status/Menüführung | 📋 Geplant — [#17](https://github.com/Pixeldieb/kayna-funkt-notmeldeterminal/issues/17) |
| Standby-Screen, Alarm-Blinken, Batterie/Solar/Netz-Symbol | 📋 Bewusst zurückgestellt, keine Sensorik vorhanden (siehe [Hardware-Bringup](Hardware-Bringup) und SenseCAP-README Abschnitt "Bekannte Platzhalter") |
| Sprachumschaltung (i18n) | ⚠️ Knopf im Hauptmenü vorhanden, zeigt ehrlich "noch nicht umgesetzt" — echte Übersetzung jedes UI-Strings ist ein eigenes, größeres Vorhaben. |
| Barrierefreiheit Phase 1 (Piktogramme, große Tasten, Einbauhöhe) / Phase 2 (Audio, Braille) | 📋 Geplant — [#30](https://github.com/Pixeldieb/kayna-funkt-notmeldeterminal/issues/30), [#31](https://github.com/Pixeldieb/kayna-funkt-notmeldeterminal/issues/31) |
| Klassifikations-Taxonomie für Lagemeldungen | 📋 Geplant — [#15](https://github.com/Pixeldieb/kayna-funkt-notmeldeterminal/issues/15) |
