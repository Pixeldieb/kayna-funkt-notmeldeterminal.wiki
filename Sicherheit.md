# Sicherheit

Stand: 2026-09-19. Status der Sicherheitsanforderungen: Kanalverschlüsselung,
Absenderprüfung, und echte Zustellbestätigung (letztere ist eine Meshtastic-
Protokollfrage, siehe [SenseCAP-Meshtastic](SenseCAP-Meshtastic) für den Hintergrund).

| Thema | Status |
|---|---|
| Kanal-PSK-Pflicht (privater Kanal statt Default) | Auf SenseCAP umgesetzt, auf XIAO offen — [#2](https://github.com/Pixeldieb/kayna-funkt-notmeldeterminal/issues/2) |
| Absender-Allowlist für Lagemeldungen | ✅ Umgesetzt, beide Boards (`src/common/mesh_security.h`) — sicherer Default: leere Allowlist verwirft alles — [#1](https://github.com/Pixeldieb/kayna-funkt-notmeldeterminal/issues/1) |
| Ratenbegrenzung gegen Storage-Flood | ⚠️ Teilweise: Ratenlimit pro Absender umgesetzt, SPIFFS-Speicherauslastungs-Überwachung noch offen — [#3](https://github.com/Pixeldieb/kayna-funkt-notmeldeterminal/issues/3) |
| Echte Zustellbestätigung statt Transport-ACK | ✅ Kritischer Fund + Fix vom 2026-09-18: ein Transport-ACK bestätigt nur, dass ein Paket ankam, nicht dass die Leitstelle es akzeptiert hat — ein fremder Node im Mesh konnte dadurch fälschlich als Erfolg durchgehen. Jetzt ein echtes Anwendungs-ACK, das erst nach Sicherheitsprüfung + Speicherung gesendet wird. Details: [SenseCAP-Meshtastic](SenseCAP-Meshtastic). |

Verwandt: [Zustandsmodell-Betrieb](Zustandsmodell-Betrieb) (Ereignis-Log protokolliert
u.a. Sicherheits-Ablehnungen).
