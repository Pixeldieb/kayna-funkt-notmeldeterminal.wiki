# SenseCAP Indicator — Meshtastic-Integration

Stand: 2026-09-18. Vollständige technische Details mit Quellenangaben pro Konstante stehen in [`src/sensecap/README.md`](https://github.com/Pixeldieb/ESP32-S3-Meshtastic-Interface/blob/feature/sensecap-indicator/src/sensecap/README.md) (Abschnitt 5) und in [Issue #36](https://github.com/Pixeldieb/ESP32-S3-Meshtastic-Interface/issues/36). Diese Seite ist die kompakte Zusammenfassung.

## Was funktioniert (verifiziert gegen ein echtes Meshtastic-Gerät)

- **Onboard-SX1262 direkt angesprochen** über RadioLib, kein externer Meshtastic-Node nötig.
- **Echtes Meshtastic-Wire-Format**: 16-Byte-Paketheader, AES-CTR-Verschlüsselung, Protobuf-Payload (nanopb + Meshtastics eigene generierte Header, nicht handkodiert), Kanal-Hash — alles exakt nach `meshtastic/firmware`s eigenem Quellcode.
- **Zwei Kanäle gleichzeitig**: der öffentliche Default-Kanal ("LongFast", für NodeInfo-Austausch und allgemeine Sichtbarkeit) und ein privater Kanal ("kayna-funkt", kurzer Preset-Schlüssel) für Notmeldungen.
- **NodeInfo-Austausch**: Gerät stellt sich mit Name/Kurzname/Hardware-Modell vor — notwendig, damit echte Apps das Gerät für Direktnachrichten überhaupt erkennen.
- **Echte Zustellbestätigung durch ein Anwendungs-ACK** (nicht nur Transport-ACK, siehe unten): Notmeldungen gehen als Direktnachricht an eine konfigurierte Leitstellen-Node-Nummer. Die Leitstelle bestätigt erst NACH erfolgreicher Sicherheitsprüfung + Speicherung mit einer eigenen `LAGE:ACK:<id>`-Nachricht — die Notmeldesäule zeigt Erfolg erst, wenn diese echte Bestätigung tatsächlich ankommt (bis zu 8s Wartezeit, danach ehrlicher Fehlschlag statt falschem Erfolg). End-to-end verifiziert über einen kleinen Python-Leitstelle-Simulator, der über den zweiten (unabhängigen) Meshtastic-Testknoten läuft.
- **Leitstellen-Node-Nummer, Ort und Testmodus per Touchscreen setzbar** (PIN-geschützte Einstellungen-Seite, siehe [SenseCAP-Einstellungen](SenseCAP-Einstellungen)) — zusätzlich zum bisherigen Serial-Kommando. Beides persistent in NVS, übersteht Neustart/Neuflash.
- **Jeder Kontakt vom Leitstellen-Node wird protokolliert** (lokales Ereignisprotokoll) — Grundlage für eine künftige echte Krisenstab-Anzeige (die Systeminfo-Krisenstab-Seite zeigt bewusst "noch nicht angebunden" statt erfundener Daten).

## Wichtige Erkenntnisse aus dem Live-Test (2026-09-18)

- **Broadcasts werden von Meshtastic nie bestätigt** (bewusstes Protokolldesign: `want_ack` wird für Broadcast-Pakete immer entfernt). Für einen echten Zustellungs-Faktor auf der Notmeldesäule *muss* die Meldung an einen bestimmten Knoten adressiert sein.
- **Moderne Meshtastic-Firmware lehnt nicht-PKI-verschlüsselte Direktnachrichten auf `TEXT_MESSAGE_APP` ab** ("Rejecting legacy DM" — Sicherheitsmaßnahme, kein Bug). Fix: Notmeldungen laufen über `PRIVATE_APP` (Portnum 256, offiziell für genau solche Zwecke reserviert), das ist von dieser Prüfung ausgenommen.
- Ein Selbstecho-Bug (eigene Broadcasts kamen per HF-Selbstkopplung zurück und lösten eine Antwort-Endlosschleife aus) wurde gefunden und gefixt.
- Ein unabhängiger Bug wurde nebenbei entdeckt und gefixt: `lageDbBegin()` wurde auf diesem Board nie aufgerufen — die komplette Lagemeldungs-Datenbank lief seit der Board-Einführung ins Leere (kein Absturz, nur stille Fehlschläge, sah wie ein Rendering-Bug aus).

## Kritischer Fund: Transport-ACK ≠ echte Zustellung (2026-09-18, Testprotokoll)

Das ursprüngliche `ROUTING_APP`-ACK aus dem ersten Live-Test (oben) bestätigt nur,
dass ein Paket auf Transport-Ebene irgendwo ankam — nicht, dass die Leitstelle es
inhaltlich akzeptiert hat. Es wird sogar gesendet, *bevor* die empfangende Seite
überhaupt ihre Sicherheitsprüfung (Allowlist/Ratenlimit) durchläuft. Live reproduziert:
bei mehreren Nodes im Mesh konnte ein fremder Node fälschlich als "Leitstelle
bestätigt" durchgehen — ein klarer Verstoß gegen die Kernanforderung "niemals Erfolg
ohne echte Bestätigung".

**Fix**: ein eigenes Anwendungs-ACK (`LAGE:ACK:<hex packetId>`), das die empfangende
Seite erst nach erfolgreicher `meshSecurityCheck()` *und* DB-Speicherung sendet,
zusätzlich mit Prüfung dass das ACK wirklich vom konfigurierten Leitstellen-Node
kommt. Das alte Transport-ACK wird weiterhin geloggt (Diagnosewert), zählt aber nicht
mehr für Erfolg.

## Weitere Plattform-Erkenntnisse (2026-09-18)

- **SQLite/SPIFFS bricht bei bestimmten Query-Formen**: Queries mit WHERE-Klausel
  (selbst trivial) oder `ORDER BY` ohne `LIMIT` schlagen auf diesem Sqlite3Esp32-Setup
  mit "disk I/O error" fehl, sobald eine Tabelle ein paar Dutzend Zeilen hat — nur
  `ORDER BY x DESC LIMIT n` ganz ohne WHERE ist zuverlässig. Ausführlich dokumentiert
  als Kommentar in `src/common/lage_db.cpp`.
- **LVGL-Refreshrate war zu aggressiv für das Panel**: `full_refresh=1` (siehe
  SenseCAP-README Abschnitt 2) bedeutet jede UI-Änderung löst einen kompletten Flush
  aus, der auf die reale Panel-Framerate (~23ms) synchronisiert wartet — bei einer
  LVGL-Zielrate von 10ms ("100fps") hat LVGL staendig schneller geflusht als die
  Hardware liefern konnte, was sichtbares Flackern begünstigt hat. Auf 33ms (~30fps)
  korrigiert.

## Bewusst noch nicht umgesetzt

- **Kein Routing/Rebroadcast** — das Gerät verhält sich wie ein einfacher Leaf-Node, leitet fremde Pakete nicht weiter.
- **Kein PKI/Curve25519** — nur Kanal-PSK-Verschlüsselung. Direktnachrichten mit `TEXT_MESSAGE_APP` an unlizenzierte Nodes würden deshalb weiterhin von echter Firmware abgelehnt (daher `PRIVATE_APP`, s.o.).
- **Nur eine feste Leitstellen-Node-Nummer** — keine Mehrfach-Empfänger, kein gleichzeitiges Broadcasten *und* Bestätigen (das würde zwei Pakete pro Notmeldung bedeuten, mehr Sendezeit/Airtime — nicht implementiert, siehe Code-Kommentar bei `meshtastic_send_emergency()`).
- **Kein Dropdown mit "zertifizierten" Leitstellen** — die Node-ID wird als Freitext eingegeben (siehe [SenseCAP-Einstellungen](SenseCAP-Einstellungen)), da es noch keine echte Liste verifizierter Leitstellen gibt.

## Offene Scope-Frage

Reicht "Direktnachricht an eine feste, vorkonfigurierte Leitstelle" als Zielbild, oder soll das Projekt breiter werden (mehrere Leitstellen, öffentlicher Broadcast *und* Bestätigung parallel, echte Mesh-Routing-Teilnahme)? Das ist eine strategische Entscheidung, keine rein technische — siehe die Diskussion in [Issue #36](https://github.com/Pixeldieb/ESP32-S3-Meshtastic-Interface/issues/36).
