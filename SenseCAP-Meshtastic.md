# SenseCAP Indicator — Meshtastic-Integration

Stand: 2026-09-18. Vollständige technische Details mit Quellenangaben pro Konstante stehen in [`src/sensecap/README.md`](https://github.com/Pixeldieb/ESP32-S3-Meshtastic-Interface/blob/feature/sensecap-indicator/src/sensecap/README.md) (Abschnitt 5) und in [Issue #36](https://github.com/Pixeldieb/ESP32-S3-Meshtastic-Interface/issues/36). Diese Seite ist die kompakte Zusammenfassung.

## Was funktioniert (verifiziert gegen ein echtes Meshtastic-Gerät)

- **Onboard-SX1262 direkt angesprochen** über RadioLib, kein externer Meshtastic-Node nötig.
- **Echtes Meshtastic-Wire-Format**: 16-Byte-Paketheader, AES-CTR-Verschlüsselung, Protobuf-Payload (nanopb + Meshtastics eigene generierte Header, nicht handkodiert), Kanal-Hash — alles exakt nach `meshtastic/firmware`s eigenem Quellcode.
- **Zwei Kanäle gleichzeitig**: der öffentliche Default-Kanal ("LongFast", für NodeInfo-Austausch und allgemeine Sichtbarkeit) und ein privater Kanal ("kayna-funkt", kurzer Preset-Schlüssel) für Notmeldungen.
- **NodeInfo-Austausch**: Gerät stellt sich mit Name/Kurzname/Hardware-Modell vor — notwendig, damit echte Apps das Gerät für Direktnachrichten überhaupt erkennen.
- **Echte Zustellbestätigung (ACK)**: Notmeldungen gehen als Direktnachricht an eine konfigurierte Leitstellen-Node-Nummer, mit `want_ack`. Ein echtes `ROUTING_APP`-Ack (`error_reason=NONE`) wurde live gegen ein reales Gerät bestätigt — die Notmeldesäule zeigt Erfolg erst, wenn diese Bestätigung tatsächlich ankommt (bis zu 8s Wartezeit, danach ehrlicher Fehlschlag statt falschem Erfolg).
- **Leitstellen-Node-Nummer persistent** (NVS) — übersteht Neustart/Neuflash.

## Wichtige Erkenntnisse aus dem Live-Test (2026-09-18)

- **Broadcasts werden von Meshtastic nie bestätigt** (bewusstes Protokolldesign: `want_ack` wird für Broadcast-Pakete immer entfernt). Für einen echten Zustellungs-Faktor auf der Notmeldesäule *muss* die Meldung an einen bestimmten Knoten adressiert sein.
- **Moderne Meshtastic-Firmware lehnt nicht-PKI-verschlüsselte Direktnachrichten auf `TEXT_MESSAGE_APP` ab** ("Rejecting legacy DM" — Sicherheitsmaßnahme, kein Bug). Fix: Notmeldungen laufen über `PRIVATE_APP` (Portnum 256, offiziell für genau solche Zwecke reserviert), das ist von dieser Prüfung ausgenommen.
- Ein Selbstecho-Bug (eigene Broadcasts kamen per HF-Selbstkopplung zurück und lösten eine Antwort-Endlosschleife aus) wurde gefunden und gefixt.
- Ein unabhängiger Bug wurde nebenbei entdeckt und gefixt: `lageDbBegin()` wurde auf diesem Board nie aufgerufen — die komplette Lagemeldungs-Datenbank lief seit der Board-Einführung ins Leere (kein Absturz, nur stille Fehlschläge, sah wie ein Rendering-Bug aus).

## Bewusst noch nicht umgesetzt

- **Kein Routing/Rebroadcast** — das Gerät verhält sich wie ein einfacher Leaf-Node, leitet fremde Pakete nicht weiter.
- **Kein PKI/Curve25519** — nur Kanal-PSK-Verschlüsselung. Direktnachrichten mit `TEXT_MESSAGE_APP` an unlizenzierte Nodes würden deshalb weiterhin von echter Firmware abgelehnt (daher `PRIVATE_APP`, s.o.).
- **Nur eine feste Leitstellen-Node-Nummer** — keine Mehrfach-Empfänger, kein gleichzeitiges Broadcasten *und* Bestätigen (das würde zwei Pakete pro Notmeldung bedeuten, mehr Sendezeit/Airtime — nicht implementiert, siehe Code-Kommentar bei `meshtastic_send_emergency()`).
- **Kein Onboarding-UI** für die Leitstellen-Node-Nummer — aktuell nur per Serial-Kommando (`dispatch set <hex-node-id>`) setzbar.

## Offene Scope-Frage

Reicht "Direktnachricht an eine feste, vorkonfigurierte Leitstelle" als Zielbild, oder soll das Projekt breiter werden (mehrere Leitstellen, öffentlicher Broadcast *und* Bestätigung parallel, echte Mesh-Routing-Teilnahme)? Das ist eine strategische Entscheidung, keine rein technische — siehe die Diskussion in [Issue #36](https://github.com/Pixeldieb/ESP32-S3-Meshtastic-Interface/issues/36).
