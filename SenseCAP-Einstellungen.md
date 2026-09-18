# SenseCAP Indicator — Einstellungen / Onboarding

Stand: 2026-09-18. Neue PIN-geschützte Einstellungen-Seite, entstanden aus einem
strukturierten Testprotokoll-Durchgang durch die komplette UI. Technische Details in
[`src/sensecap/README.md`](https://github.com/Pixeldieb/kayna-funkt-notmeldeterminal/blob/feature/sensecap-indicator/src/sensecap/README.md).

## Was jetzt geht

- **Zwei neue Knöpfe im Hauptmenü** (unten): ein Sprache-Knopf und ein
  Einstellungen-Knopf (Zahnrad-Symbol).
- **Sprache**: zeigt ehrlich "noch nicht umgesetzt" — die Oberfläche ist bisher nur
  auf Deutsch, eine echte Übersetzung jedes UI-Strings ist ein eigenes, größeres
  Vorhaben, keine schnelle Ergänzung.
- **Einstellungen** ist PIN-geschützt (numerische Tastatur, aktuell Platzhalter-Code
  `1234` — siehe `station_config.h`, ein Kandidat für echte Betreiber-Konfiguration
  statt Hardcoding). Dahinter:
  - **Testmodus-Umschalter**: erzwingt ONLINE/OFFLINE in der Statusleiste zu
    Testzwecken (dieselbe Funktion, die vorher nur per Serial-Kommando
    `testconnect on|off` ging).
  - **Leitstelle (Node-ID)**: Freitextfeld, ersetzt/ergänzt das
    Serial-Kommando `dispatch set <hex-node-id>`. Persistent in NVS.
  - **Ort**: Freitextfeld für die manuelle Ortsangabe, die in der
    Notmeldungs-Erfolgsanzeige erscheint (Vorgangsnummer, Zeitstempel, Ort). Dieses
    Board hat kein GPS, daher nur manuell — automatische Positionsbestimmung ist
    nicht umgesetzt und auch nicht geplant, solange keine GPS-Hardware verbaut ist.
  - Beide Textfelder benutzen ein Popup-Tastatur-Overlay mit einer Live-Vorschauzeile
    direkt darüber, damit man beim Tippen sieht was man geschrieben hat.

## Bewusst noch nicht umgesetzt

- **Echte PIN-Verwaltung**: der Code ist ein hartkodierter Platzhalter, keine
  Möglichkeit, ihn über die UI zu ändern.
- **Betreiber/Kontakt-Daten** (`stationId`, `operatorName`, `localContact`) bleiben
  hartkodiert in `station_config.cpp` — nur Leitstelle und Ort sind bisher über die
  UI erreichbar.
- **Kein Dropdown mit "zertifizierten" Leitstellen** — es gibt noch keine echte Liste
  verifizierter Leitstellen, daher nur ein Freitextfeld für die Node-ID.
- **Keine automatische Ortsbestimmung** — dieses Board hat keine GPS-Hardware.

## Warum jetzt

Das Testprotokoll (User ging strukturiert Bereich A "Display/Touch/Navigation" durch)
brachte zwei Wünsche direkt an der Wurzel: "Hauptmenü darf noch 2 weitere Knöpfe unten
anzeigen: Flaggensymbol (Spracheinstellungen) und Einstellungen, welche Code geschützt
sind." Im weiteren Verlauf kamen die konkreten Einstellungs-Inhalte (Testmodus, Ort,
Leitstelle) aus separaten Fix-Plan-Punkten (A5/D4/D5/B3) dazu, die alle denselben
neuen Screen sinnvoll zusammenfassen.

Siehe auch: [UI-Bedienkonzept](UI-Bedienkonzept), [Roadmap](Roadmap), [SenseCAP-Meshtastic](SenseCAP-Meshtastic).
