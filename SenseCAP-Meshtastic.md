# SenseCAP: Wie eine Meldung ankommt

Diese Seite erklärt, was passiert, wenn am SenseCAP-Gerät eine Notfallmeldung
ausgelöst wird, und warum man sich auf die Erfolgsanzeige verlassen kann.

## Der Weg einer Meldung

1. Am Bildschirm wird ein Notfall ausgewählt und mit einer Halte-Geste
   bestätigt (damit nichts aus Versehen ausgelöst wird).
2. Das Gerät sendet die Meldung über sein eingebautes Funkmodul direkt an die
   eingestellte Leitstelle (keine Zwischenstation, keine zweite Platine nötig).
3. Das Gerät wartet bis zu 8 Sekunden auf eine Antwort von genau dieser
   Leitstelle.
4. Kommt die Antwort, zeigt der Bildschirm Erfolg — mit Vorgangsnummer,
   Uhrzeit und Ort. Kommt sie nicht, zeigt der Bildschirm ehrlich einen
   Fehlschlag, mit der Möglichkeit, es erneut zu versuchen.

## Warum die Bestätigung wirklich zählt

Ein häufiger Stolperstein bei Funktechnik: Ein Gerät kann bestätigt bekommen,
dass ein Paket *irgendwo* angekommen ist — ohne dass klar ist, ob die richtige
Gegenstelle es überhaupt gelesen und akzeptiert hat. Das reicht für ein
Notmeldeterminal nicht aus.

Deshalb schickt die Leitstelle beim SenseCAP-Gerät erst dann eine Bestätigung
zurück, wenn sie die Meldung tatsächlich geprüft und gespeichert hat. Erst
diese echte Bestätigung lässt den Bildschirm "Erfolg" anzeigen. Dieser
Unterschied wurde in einem Testlauf konkret gefunden und korrigiert — vorher
hätte unter bestimmten Umständen auch ein fremdes Gerät im Funknetz fälschlich
wie eine Bestätigung ausgesehen. Mehr dazu auf der Seite [Sicherheit](Sicherheit).

## Was das Gerät (noch) nicht kann

- Es gibt aktuell nur **eine** feste Leitstellen-Adresse gleichzeitig, keine
  Liste mehrerer Leitstellen.
- Nachrichten werden nicht über andere Geräte weitergeleitet — das Gerät redet
  nur direkt mit seiner Leitstelle, es leitet keine fremden Nachrichten weiter.
- Es gibt noch keine Auswahlliste "geprüfter" Leitstellen — die Adresse wird
  als Text eingegeben (siehe [Einstellungen](SenseCAP-Einstellungen)).

Ob das Projekt so bleiben soll (eine feste Leitstelle) oder breiter werden soll
(mehrere Leitstellen, mehr Mesh-Funktionen), ist eine offene, noch nicht
entschiedene Frage.
