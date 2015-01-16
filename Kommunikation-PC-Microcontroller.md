Kommunikationsmodell
--------------------
 
Das Protokoll ist asymmetrisch und umfasst zwei Teilnehmer, nämlich den Microcontroller und den PC. Wir nehmen an, dass der Kommunikationskanal frei von Fehlern ist. Der PC übergibt die *Befehle* und der Microcontroller gibt *Antworten*.

Befehle
-------

Ein *Befehl* ist genau sieben Zeichen lang und hat die folgende Syntax:

```
[x-coord],[y-coord]
```

`[x-coord]` und `[y-coord]` sind dreistellige Zahlen zwischen `025` und `555`, die die Koordinaten des Zielpunkts beschreiben, den die Kugel ansteuern soll.

Antwort
-------

*Antworten* bestehen genau einer Zeile. Der Microcontroller wird beim Balancieren der Kugel kontinuierlich die aktuelle Position der Kugel als Antwort der folgenden Form geben:

```
[sign][x-coord],[y-coord]
```

`[sign]` ist von der folgenden Form:

- `=`, wenn die Kugel sich balanciert hat.
- `:`, sonst.