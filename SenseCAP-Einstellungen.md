# Einstellungen am SenseCAP-Gerät

Im Hauptmenü gibt es unten zwei Knöpfe: Sprache und Einstellungen.

## Sprache

Zeigt ehrlich "noch nicht umgesetzt". Die Bedienoberfläche ist bisher nur auf
Deutsch verfügbar. Jeden Text im Menü zu übersetzen ist ein eigenes, größeres
Vorhaben und keine schnelle Ergänzung.

## Einstellungen (mit Code geschützt)

Der Einstellungen-Knopf verlangt zuerst einen Zahlencode. Das verhindert, dass
jeder, der am Gerät vorbeikommt, versehentlich etwas verstellt. Der Code ist
aktuell noch ein fest einprogrammierter Platzhalter — eine Möglichkeit, ihn
selbst zu ändern, gibt es noch nicht.

Nach richtigem Code öffnet sich eine Seite mit folgenden Punkten:

**Testmodus umschalten** — Zwingt die Anzeige oben (ONLINE/OFFLINE) zu
Testzwecken auf einen bestimmten Wert. Nur zum Ausprobieren gedacht.

**Leitstelle (Node-ID)** — Die Funkadresse der Leitstelle, an die
Notfallmeldungen geschickt werden. Freier Text, da es noch keine Liste
"geprüfter" Leitstellen gibt. Bleibt gespeichert, auch nach einem Neustart.

**Ort** — Ein frei eingegebener Standort-Text, der später auf dem
Erfolgsbildschirm einer Meldung erscheint. Das Gerät hat kein GPS eingebaut,
deshalb muss der Ort von Hand eingetragen werden.

**Uhrzeit** — Neu seit dem 21.09.2026. Das Gerät hat keinen batteriegepufferten
Uhrenbaustein und kein Internet, kann sich seine Uhrzeit also nirgendwo
automatisch holen. Ohne dieses Feld gab es keine Möglichkeit, die Uhr im
Feldeinsatz zu korrigieren — nur über ein Kabel am Laptop. Das Feld zeigt beim
Öffnen die aktuelle, vom Gerät angenommene Uhrzeit; sie kann direkt überschrieben
werden. Wichtig zu wissen: Auch nach dem Stellen läuft die interne Uhr mit der
Zeit langsam auseinander (typisch einige Sekunden pro Tag), weil sie nur den
normalen Bauteil-Takt nutzt, keinen eigenen Präzisions-Uhrenbaustein. Nach
längerer Zeit ohne Nachstellen kann die Uhrzeit deshalb spürbar falsch werden
— am besten von Zeit zu Zeit hier kurz nachstellen. Eine dauerhafte Lösung
(ein kleiner Zusatzbaustein für eine echte Präzisionsuhr) ist angedacht, aber
für den jetzigen Testaufbau bewusst zurückgestellt.

Alle Textfelder benutzen dieselbe Tastatur, die beim Antippen eines Feldes
erscheint, mit einer kleinen Vorschauzeile darüber, damit man sieht, was man
gerade tippt. Ein Knopf "Speichern" übernimmt alle Felder auf einmal.

## Was noch fehlt

- Der Zugangscode lässt sich noch nicht über das Menü selbst ändern.
- Name und Kontaktdaten der Station sind noch fest einprogrammiert, nicht über
  das Menü einstellbar.
- Es gibt noch keine Liste "geprüfter" Leitstellen zum Auswählen.
- Es gibt keine automatische Standorterkennung, weil das Gerät kein GPS hat.
