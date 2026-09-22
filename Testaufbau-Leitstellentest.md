# Testaufbau "Leitstellentest" (L1 + D1)

Diese Seite beschreibt den aktuellen, eingerichteten Testaufbau: ein Seeed
Wio Tracker L1 als Stand-in-Leitstelle ("Leitstellentest"), gekoppelt mit
dem SenseCAP-Indicator-Prototyp. Stand: 2026-09-23. Bei Änderungen an einem
der beiden Geräte bitte diese Seite mit aktualisieren.

## Aktueller Zustand

**L1 ("Leitstellentest"):**
- Eigenname: "Leitstellentest", Kurzname "LTST"
- Kanäle: `FAB26` (Primär, unverändert — die echte MQTT-Bridge von FabLab
  Bottrop, nie angefasst), `TheLab` (unverändert), `Public` (unverändert,
  wird von uns nicht benutzt), **`kayna-funkt`** (neu, exakt derselbe
  Schlüssel wie im SenseCAP-Firmware-Code)
- `rebroadcast_mode`: Standard (ALL), unverändert

**D1 (SenseCAP-Prototyp):**
- Leitstelle (Einstellungen-Seite): `!c1f4d1c5` (= der L1)
- Absender-Allowlist: enthält `!c1f4d1c5`

Der komplette Notmeldungs-/Bestätigungs-/Lagemeldungsverkehr läuft
ausschließlich über den Kanal `kayna-funkt` — der Public-Kanal des L1 wird
für unseren Testverkehr nicht verwendet und bleibt frei.

## Wie man selbst testet

**Notmeldung + Bestätigung:**
1. Notmeldung am D1 auslösen (Touchscreen oder Serial-Kommando
   `test emergency ui`).
2. Im seriellen Log des D1 die Paket-Kennnummer ablesen (`id=0x...` in der
   Zeile `sendData portnum=256 an !c1f4d1c5`).
3. Vom L1 aus als **Broadcast** (nicht als Direktnachricht — siehe Warnung
   unten) auf Kanal-Index 3 senden: `LAGE:ACK:<Kennnummer>`.
4. D1 zeigt den echten Erfolgsbildschirm.

**Lagemeldung vom L1 einspielen:** vom L1 als Broadcast auf Kanal-Index 3
senden, z. B. `LAGE:NEU;police;offen;Testmeldung`. Ratenlimit beachten
(maximal eine neue Meldung pro Absender und 60 Sekunden).

> ⚠️ **Immer als Broadcast senden, nie als Direktnachricht.** Der L1
> verweigert Direktnachrichten an das D1 mit
> `PKI_SEND_FAIL_PUBLIC_KEY` (moderne Meshtastic-Firmware verlangt dafür
> einen Schlüsselaustausch, den unser eigenes Protokoll nicht macht). Ein
> Broadcast auf `kayna-funkt` funktioniert stattdessen zuverlässig — unsere
> eigene Prüfung verlangt nur den richtigen Absender und die richtige
> Kennnummer, keine Direktnachricht.

## Live verifiziert (2026-09-22/23)

| Test | Ergebnis |
|---|---|
| Notmeldung → Anwendungs-ACK → "zugestellt" | ✅ |
| Lagemeldung vom L1 empfangen, gespeichert, per `detail <ID>` abrufbar | ✅ |
| D1 antwortet selbst mit Anwendungs-ACK auf eingehende Meldungen | ✅ (nicht separat gebaut, funktionierte bereits) |
| Ratenlimit gegen Storage-Flood | ✅ |
| "Offline"-Fall (keine Antwort kommt) — ehrlicher Fehlschlag statt Fake-Erfolg | ✅ |
| Falsche Leitstellen-ID eingetragen — ebenfalls ehrlicher Fehlschlag | ✅ |
| RTC-Zeitübergabe per Mesh-Position-Paket (Uhr absichtlich falsch gestellt, korrigierte sich korrekt) | ✅ |

## Vor den Änderungen (Originalzustand des L1, für einen vollständigen Rückbau)

- Eigenname: "FabLab Bottrop d1c5" (Kurzname "d1c5")
  Rückbau: `meshtastic --set-owner "FabLab Bottrop d1c5" --set-owner-short d1c5`
- Kein `kayna-funkt`-Kanal vorhanden
  Rückbau: `meshtastic --ch-index 3 --ch-del`
- D1-Leitstelle war auf einen alten, ungültigen Platzhalter gesetzt
  (`!0000000e`) — vermutlich der eigentliche Grund, warum die Bestätigung
  zuvor nicht mehr funktionierte.

## Offene Punkte für Donnerstag

- [PR #40](https://github.com/Pixeldieb/kayna-funkt-notmeldeterminal/pull/40)
  (Standort-Presets + Setup-Assistent + Textfeld-Überarbeitung) noch nicht
  gemergt.
- Kein Dauerzustand geprüft: ob die Konfiguration einen Neustart/Stromausfall
  beider Geräte übersteht (Kanäle/Owner sind auf beiden Geräten in NVS
  persistiert, sollte also halten — nicht extra nochmal verifiziert).
