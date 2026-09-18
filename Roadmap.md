# Roadmap — was als Nächstes am wichtigsten ist

Stand: 2026-09-19.

1. **XIAO-Handshake stabilisieren** ([#35](https://github.com/Pixeldieb/kayna-funkt-notmeldeterminal/issues/35)) — blockiert die eigentliche MVP-Feldtest-Verifikation. Bewusst zurückgestellt: Entscheidung vom 2026-09-18, die Weiterentwicklung vorerst auf SenseCAP zu konzentrieren, da es seine eigene vollständige Meshtastic-Implementierung hat und die XIAO-Companion-Node nicht braucht (siehe [Meshtastic-Ueberblick](Meshtastic-Ueberblick)).
2. **Scope-Entscheidung für SenseCAP-Meshtastic**: reicht die aktuelle Direktnachricht-an-eine-Leitstelle-Lösung fürs Erste, oder soll breiter (mehrere Leitstellen, echte Meshtastic-Routing-Kompatibilität) ausgebaut werden? Siehe [SenseCAP-Meshtastic](SenseCAP-Meshtastic) für den Hintergrund.
3. **Echte Leitstellen-Software**: der aktuelle Testaufbau nutzt einen kleinen Python-Simulator (nicht Teil der Firmware) als Gegenstelle für das neue Anwendungs-ACK (siehe [Sicherheit](Sicherheit)) — für echten Betrieb braucht es eine richtige Gegenstelle, die dieses Format spricht.
4. **Restliches Onboarding**: Betreiber/Kontakt-Daten (`stationId`, `operatorName`, `localContact`) sind noch hartkodiert, ebenso der Einstellungen-PIN (Platzhalter `1234`) — Leitstelle und Ort sind seit 2026-09-18 per Touchscreen setzbar, siehe [SenseCAP-Einstellungen](SenseCAP-Einstellungen).
5. **Speicher-Backend**: Micro-SD-Karte statt SPIFFS für die SQLite-Datenbanken — geplant, noch nicht angeschlossen, siehe [Hardware-Bringup](Hardware-Bringup).
6. **Sprachumschaltung (i18n)**: Knopf existiert, zeigt ehrlich "noch nicht umgesetzt" — eigenes größeres Vorhaben, siehe [UI-Bedienkonzept](UI-Bedienkonzept).
