# Zustände und Betrieb

## Lebenszeichen an die Leitstelle

Damit eine Leitstelle merkt, wenn ein Gerät ausfällt, meldet sich das
SenseCAP-Gerät von selbst alle 15 Minuten mit einem kurzen Status-Signal
("ich lebe noch"). Bleibt dieses Signal aus, weiß die Leitstelle: hier stimmt
etwas nicht. Ehrlich ohne erfundene Werte zu Akku oder Manipulation, weil dafür
noch keine Sensorik verbaut ist (siehe [Hardware und Technik](Hardware-Bringup)).

## Protokoll am Gerät

Das Gerät führt intern ein Protokoll wichtiger Ereignisse — zum Beispiel wann
zuletzt Kontakt mit der Leitstelle bestand. Das ist die Grundlage für eine
spätere, echte Übersichtsanzeige für den Krisenstab.

## Betriebszustände (nur beim älteren Prototyp)

Der ursprüngliche XIAO-Testaufbau kennt fünf Betriebszustände (zum Beispiel
Normalbetrieb, Notfallbetrieb, Wartung), die sich per kurzem Textcode über
Funk umschalten lassen. Das SenseCAP-Gerät hat dieses Konzept noch nicht — ob
und wie es dort sinnvoll ergänzt wird, ist noch offen.

## Was noch geplant ist

- Eine automatische Erkennung, wenn ein Notfall über eine Funknachricht
  "eröffnet" wird, statt nur über den Bildschirm am Gerät selbst.
- Eine automatische Aktivierung bei Stromausfall, mit Rückfrage bei der
  Leitstelle.
- Weitergehende Fern-Diagnose, damit sich der Zustand eines Geräts auch aus
  der Ferne genauer einschätzen lässt.
