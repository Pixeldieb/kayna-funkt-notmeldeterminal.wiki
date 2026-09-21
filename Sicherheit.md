# Sicherheit

Diese Seite erklärt, wie verhindert wird, dass Fremde über Funk falsche
Meldungen einschleusen oder das Gerät stören können.

## Nur bekannte Absender werden akzeptiert

Jede eingehende Meldung wird gegen eine Liste erlaubter Absender geprüft.
Diese Liste ist standardmäßig leer — das heißt, ohne ausdrückliche Freigabe
wird gar nichts angenommen. Erst wer auf diese Liste gesetzt wird, kann
Meldungen einschleusen oder Zustände ändern.

## Ein privater Funkkanal

Notfallmeldungen laufen beim SenseCAP-Gerät über einen eigenen, privaten
Funkkanal mit einem eigenen Schlüssel, nicht über den öffentlichen
Standardkanal, den jedes Meshtastic-Gerät automatisch versteht. Beim
älteren XIAO-Prototyp ist das noch nicht umgesetzt.

## Begrenzung gegen Überflutung

Ein einzelner Absender kann nicht beliebig viele Meldungen in kurzer Zeit
schicken und so den Speicher des Geräts volllaufen lassen — es gibt ein
Limit pro Absender. Eine Überwachung, wie voll der Speicher insgesamt schon
ist, gibt es noch nicht.

## Eine echte Bestätigung, keine leere Behauptung

Ein Gerät könnte fälschlich melden "Meldung angekommen", obwohl nur irgendein
Paket irgendwo im Funknetz angekommen ist — nicht zwingend bei der richtigen
Leitstelle. Das SenseCAP-Gerät zeigt "Erfolg" deshalb erst, wenn die
Leitstelle die Meldung tatsächlich geprüft und gespeichert hat und das aktiv
zurückmeldet. Dieser Unterschied wurde in einem konkreten Testlauf gefunden:
Ohne diese Prüfung hätte unter bestimmten Umständen auch ein fremdes Gerät im
selben Funknetz wie eine echte Bestätigung ausgesehen. Mehr zum technischen
Ablauf einer Meldung auf der Seite [SenseCAP: Wie eine Meldung ankommt](SenseCAP-Meshtastic).
