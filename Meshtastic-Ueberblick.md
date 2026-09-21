# Meshtastic im Überblick

## Was ist Meshtastic?

Meshtastic ist ein Funksystem für kleine Textnachrichten, das ganz ohne
Mobilfunknetz und ohne Internet funktioniert. Jedes Gerät kann Nachrichten von
einem anderen Gerät weiterreichen, wie eine Kette. So kommt eine Nachricht auch
über größere Strecken an, ohne dass ein Mobilfunkmast in der Nähe sein muss.
Genau das braucht ein Notmeldeterminal an einem abgelegenen Ort.

Unser Terminal spricht die echte Meshtastic-Sprache: Es baut seine Funkpakete
genauso auf wie ein offizielles Meshtastic-Gerät, verschlüsselt sie genauso,
und kann deshalb mit echten Meshtastic-Geräten und -Apps zusammenarbeiten.

## Wie gut funktioniert das auf unseren zwei Geräten?

**SenseCAP Indicator** (das aktuelle Hauptgerät): Funkt zuverlässig. Wurde
gegen ein echtes Meshtastic-Gerät getestet — Nachrichten gehen in beide
Richtungen, und wenn eine Notfallmeldung an eine Leitstelle geschickt wird,
bekommt das Gerät eine echte Bestätigung zurück (mehr dazu auf der Seite
[SenseCAP: Wie eine Meldung ankommt](SenseCAP-Meshtastic)).

**XIAO-Prototyp** (der ursprüngliche Testaufbau): Funkt grundsätzlich auch,
aber der Verbindungsaufbau zwischen den beiden Platinen klappt im Test nicht
immer zuverlässig. Vermutlich spielt dabei auch die lose Verkabelung auf dem
Steckbrett eine Rolle. Deshalb wird an diesem Weg gerade nicht weitergearbeitet
— die Arbeit konzentriert sich auf das SenseCAP-Gerät, weil es sein Funkmodul
gleich eingebaut hat und kein zweites Gerät braucht.

## Ein eigener, geschützter Kanal

Meshtastic-Geräte reden auf "Kanälen" miteinander, ähnlich wie Radiosender.
Ohne eigene Einstellung landen alle Geräte auf dem öffentlichen Standardkanal,
den jedes Meshtastic-Gerät automatisch versteht — praktisch für die erste
Kontaktaufnahme, aber jeder in Funkreichweite kann mitlesen.

Das SenseCAP-Gerät nutzt für Notfallmeldungen zusätzlich einen eigenen, privaten
Kanal namens "kayna-funkt" mit einem eigenen Schlüssel. Der XIAO-Prototyp hat
das noch nicht — das ist auf der Seite [Sicherheit](Sicherheit) als offener
Punkt vermerkt.
