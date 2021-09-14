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
Die Spawner auf den Team-Inseln können Eisen, Gold und, mit Upgrades, auch Emeralds spawnen. Die Emeralds sind nach dem [globalen Emeraldtimer](spawner#emeraldspawner) getaktet.

Für Eisen gilt:

Stufe | t | v
----- | - | - 
0 | 40 | 0,5
1 | 30 | 0,75
2 | 20 | 1
3 | 
4 | 10 | 2

Für Gold gilt:

Stufe | t | v
----- | - | - 
0 | 100 | 0,2
1 | 67 | 0,3
2 | 50 | 0,4
3 | 
4 | 25 | 0,8

## Diamantspawner
Es gibt 4 Diamantspawner, die auf den blauen Inseln neben den Teaminseln zu finden sind.  Alle 5 Minuten wird abwechselnd eine Stufe bei den Diamanten oder bei den Emeralds hochgeschaltet.
Die Zeiten sind:

Stufe | t | v
----- | - | - 
1 | 500 | 0,04
2 | 333 | 0,06
3 | 250 | 0,08 
4 | 125 | 0,16

## Emeraldspawner
Es gibt 3 Emeraldspawner, die auf der mittleren Insel zu finden sind. Ihre Spawnzeiten werden auch für das Upgrade für die Teaminseln verwendet. Alle 5 Minuten wird abwechselnd eine Stufe bei den Diamanten oder bei den Emeralds hochgeschaltet.
Die Zeiten sind:

Stufe | t | v
----- | - | - 
1 | 800 | 0,025
2 | 533 | 0,0375
3 | 400 | 0,05 
4 | 200 | 0,1

***

> [< Vorherige Seite](upgrades) | [Nächste Seite >](mithelfen)