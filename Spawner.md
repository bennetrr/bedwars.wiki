# Spawner
Die Spawner liefern dir die Materialien, mit denen du dir Items usw. bei den Villagern kaufen kannst. Es gibt drei verschiedene Arten:
- [Inselspawner](spawner#inselspawner)
- [Diamantenspawner](spawner#diamantspawner)
- [Emeraldspawner](spawner#emeraldspawner)

## Formeln zur Berechnung der Zeiten
t: Die Zeit, die zwischen zwei Spawns liegt, in Ticks<br>
v: Die Anzahl von Items, die in einer Sekunde spawnt, in Items/s

`t = (1 / v) * 20`<br>
`v = 1 / (t / 20)`

## Inselspawner
Die Spawner auf den Team-Inseln können Eisen, Gold und, mit Upgrades, auch Emeralds spawnen. Die Emeralds sind nach dem [globalen Emeraldtimer](spawner#emeraldspawner) getacktet.

Für Eisen gilt:

Stufe | t | v
----- | - | - 
0 | 40 | 0,5
1 | 30 | 0.75
2 | 20 | 1
3 | 
4 | 10 | 2

Für Gold gilt:

Stufe | t | v
----- | - | - 
0 | 40 | 0,5
1 | 30 | 0.75
2 | 20 | 1
3 | 
4 | 10 | 2
