# Meshtastic-Anbindung — Überblick beider Boards

Stand: 2026-09-19. Vergleichender Status der Meshtastic-Anbindung über beide
unterstützten Boards hinweg. Für die technische Tiefe der SenseCAP-Implementierung
siehe [SenseCAP-Meshtastic](SenseCAP-Meshtastic).

| Board/Weg | Status |
|---|---|
| **SenseCAP Indicator, eingebautes SX1262** | ✅ Läuft. Echtes Meshtastic-Protokoll (Paketheader, AES-CTR, Protobuf, Kanal-Hash) — nicht nur rohes LoRa. Gegen ein reales Meshtastic-Gerät verifiziert: Broadcast bidirektional, Direktnachricht mit echtem **Anwendungs-ACK** (nicht nur Transport-ACK — ein kritischer Fund vom 2026-09-18, siehe [SenseCAP-Meshtastic](SenseCAP-Meshtastic)), NodeInfo-Austausch. |
| **XIAO ESP32-S3, externe Node über UART** | ⚠️ Grundfunktion vorhanden, aber Handshake im Feldtest nicht zuverlässig ([Issue #35](https://github.com/Pixeldieb/kayna-funkt-notmeldeterminal/issues/35)) — vermutlich zusätzlich eine wacklige Breadboard-Verkabelung. Bewusst zurückgestellt (Entscheidung 2026-09-18): Weiterentwicklung konzentriert sich vorerst auf SenseCAP, das seine eigene vollständige Meshtastic-Implementierung hat und die XIAO-Companion-Node nicht braucht. |
| **Privater Kanal / PSK-Pflicht** | Auf dem SenseCAP-Board bereits umgesetzt (eigener Kanal "kayna-funkt", kurzer Preset-Schlüssel). Für den XIAO-Weg noch offen als eigenständige Anforderung, siehe [Issue #2](https://github.com/Pixeldieb/kayna-funkt-notmeldeterminal/issues/2) — die SenseCAP-Implementierung kann dafür als Referenz dienen. |

Siehe auch: [Sicherheit](Sicherheit) (Allowlist/Ratenbegrenzung für eingehende
Meldungen), [Roadmap](Roadmap) (Scope-Entscheidung zur Zukunft dieser Anbindung).
