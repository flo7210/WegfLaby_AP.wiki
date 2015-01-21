Kommunikationsmodell
--------------------
 
Das Protokoll ist asymmetrisch und umfasst zwei Teilnehmer, nämlich den Microcontroller und die `Balancer` Klasse. Wir nehmen an, dass der Kommunikationskanal frei von Fehlern ist. `Balancer` übergibt die *Befehle* und der Microcontroller gibt *Antworten*.

Antwort
-------

*Antworten* bestehen aus genau acht Zeichen. Der Microcontroller wird beim Balancieren der Kugel kontinuierlich die aktuelle Position der Kugel als Antwort der folgenden Form geben:

```
[sign][x-coord],[y-coord]
```

`[x-coord]` und `[y-coord]` sind dreistellige Zahlen zwischen `025` und `555`, die die Koordinaten der Kugel entspricht. `[sign]` ist von der folgenden Form:

- `=`, wenn die Kugel sich balanciert hat.
- `:`, sonst.

**Bemerkung:** Hat sich die Kugel balanciert, so muss die Kugel nicht notwendigerweise am Zielpunkt sein.

Befehle
-------

Ein *Befehl* ist genau sieben Zeichen lang und hat die folgende Form:

```
[x-coord],[y-coord]
```

`[x-coord]` und `[y-coord]` entsprechen die Koordinaten, die die Kugel ansteuern soll. Der Befehl wird nur dann vom Microcontroller angenommen, wenn die Kugel balanciert ist.