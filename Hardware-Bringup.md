# Hardware und Technik am Gerät

Diese Seite erklärt, was am SenseCAP-Gerät als Hardware schon funktioniert und
was für den Einsatz im Feld noch fehlt.

## Was schon funktioniert

Bildschirm, Touch-Bedienung und das Funkmodul laufen zuverlässig. Bis dahin
war einiges an Fehlersuche nötig (zum Beispiel ein falsch herum eingebautes
Panel und Bildaussetzer, die erst nach genauerem Hinsehen gefunden wurden) —
das ist im technischen SenseCAP-README im Detail nachzulesen, hier reicht:
es funktioniert jetzt zuverlässig.

## Die Meldungen werden doppelt gespeichert

Alle Notfallmeldungen werden in einer kleinen Datenbank im Gerät gespeichert.
Damit eine Meldung nicht verloren geht, falls mit diesem Speicher einmal etwas
schiefgeht, schreibt das Gerät seit dem 21.09.2026 zusätzlich eine Kopie jeder
Meldung auf eine Micro-SD-Karte. Diese Karte hängt an einem zweiten kleinen
Chip auf derselben Platine, nicht direkt am Hauptprozessor — technisch war das
ein eigener kleiner Umweg, aber im Ergebnis läuft die Sicherungskopie jetzt
zuverlässig mit. Die Haupt-Datenbank bleibt dabei immer die maßgebliche Quelle;
die SD-Karte ist reine Absicherung, kein Ersatz.

## Was für den Feldeinsatz noch fehlt

**Stromausfall-Erkennung und Akku/Solar-Absicherung** — noch nicht begonnen.
Das Gerät merkt heute nicht selbst, ob gerade Strom da ist oder nicht.

**Wetterfestes Gehäuse, Blitzschutz, Manipulationserkennung** — noch nicht
begonnen. Das Gerät ist bisher ein Tischaufbau, kein Außengerät.

**Eine eigene Präzisionsuhr (RTC-Baustein)** — noch nicht verbaut. Das Gerät
hat aktuell keine batteriegepufferte Uhr und kein Internet, die Uhrzeit muss
von Hand über die Einstellungen-Seite nachgestellt werden und läuft mit der
Zeit langsam auseinander (siehe [Einstellungen](SenseCAP-Einstellungen) für
Details). Ein kleiner, günstiger Zusatzbaustein würde das dauerhaft lösen. Für
den jetzigen Testaufbau ist das bewusst zurückgestellt, für ein späteres
reguläres Gerät ist er aber vorgesehen.

Weil es noch keine Sensorik für Batterie, Solar oder Netzstatus gibt, zeigt der
Bildschirm dazu auch bewusst keine erfundenen Werte an — lieber "wissen wir
nicht" als eine falsche Zahl. Mehr dazu auf der Seite
[Bedienung am Bildschirm](UI-Bedienkonzept).
