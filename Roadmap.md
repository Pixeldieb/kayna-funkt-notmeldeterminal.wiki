# Was als Nächstes kommt

Eine einfache Übersicht der wichtigsten offenen Punkte, ohne feste Reihenfolge
der Dringlichkeit.

**Testgegenstelle statt eigener Leitstellen-Software.** Für echte Tests wird
keine eigens programmierte Software gebraucht — ein ganz normales
Meshtastic-Gerät reicht als Gegenstelle aus. Eine Anleitung dafür gibt es auf
der Seite [Einen Meshtastic-Testknoten einrichten](Meshtastic-Testknoten-einrichten).
Für den echten Dauerbetrieb wird eine Leitstelle aber irgendwann eine feste,
dauerhafte Software brauchen, die dasselbe Nachrichtenformat spricht.

**Wie weit soll das Projekt wachsen?** Reicht es fürs Erste, wenn eine feste
Leitstelle direkt angesprochen wird, oder soll es später mehrere Leitstellen
und mehr Mesh-Funktionen unterstützen? Diese Entscheidung ist noch offen, siehe
[SenseCAP: Wie eine Meldung ankommt](SenseCAP-Meshtastic).

**Restliches Onboarding.** Stationsname und Kontaktdaten sind noch fest
einprogrammiert, ebenso der Einstellungen-Zugangscode. Leitstelle, Ort und
Uhrzeit lassen sich dagegen schon direkt am Bildschirm einstellen, siehe
[Einstellungen am SenseCAP-Gerät](SenseCAP-Einstellungen).

**Eine eigene Präzisionsuhr.** Die Uhrzeit lässt sich zwar inzwischen von Hand
stellen, läuft aber ohne eigenen Uhrenbaustein mit der Zeit auseinander. Für
den jetzigen Testaufbau bewusst zurückgestellt (dafür müsste eine kleine
Zusatzplatine angeschlossen werden) — für ein späteres reguläres Gerät ist ein
solcher Baustein aber vorgesehen. Details auf der Seite
[Hardware und Technik am Gerät](Hardware-Bringup).

**Sprachumschaltung.** Der Knopf im Menü existiert schon, zeigt aber ehrlich
"noch nicht umgesetzt" — eine echte Übersetzung ist ein eigenes, größeres
Vorhaben. Siehe [Bedienung am Bildschirm](UI-Bedienkonzept).

**Der ältere XIAO-Testaufbau.** Bewusst zurückgestellt, weil das SenseCAP-Gerät
sein Funkmodul gleich eingebaut hat und diesen zweiten Aufbau nicht braucht.
Bleibt als Referenz bestehen. Siehe [Meshtastic im Überblick](Meshtastic-Ueberblick).
