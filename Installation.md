In diesem Artikel wird erklärt, wie du auf einen vorhandenen Minecraft-Server VanillaBedwars installierst.

## Vorraussetzungen
Für diesen Artikel brauchst du einen installierten Minecraft-Server, am besten mit Paper für Minecraft 1.17.1.
Wenn du nicht weißt, wie du ein Minecraft-Server installierst, kannst du hier nachschauen: [Minecraft-Server installieren](Minecraft-Server-installieren).

Außerdem musst du dir die ZIP-Datei der Map aus unseren [Releases](https://github.com/bennetrr/VanillaBedwars/releases) herunterladen (Die erste Datei in der Liste).

## Konfiguration
Als erstes musst du die Konfiguration des Servers anpassen. Unter anderem solltest du den Nether und das End deaktivieren, weil das Laden dieser (bei unserer Map ungenutzten) Dimensionen nur Zeit braucht.

Als erstes wird die Datei `bukkit.yml` bearbeitet. Wenn du die Datei nicht siehst, musst du den Server einmal starten und wieder stoppen, damit die Datei erstellt wird. Ändere dort die Zeile `allow-end: true` zu `allow-end: false`.

Als nächstes ist die Datei `server.properties` dran. Da muss `allow-nether=true` zu `allow-nether=false` geändert werden.

## Custom Commands
Die Datei `commands.yml` kann benutzt werden, um eigene Commands festzulegen. Diesen Text musst du unten an die Datei anfügen:

```yaml
  start:
  - trigger start
  stop:
  - trigger stop
  reload:
  - minecraft:reload
  s:
  - teammsg
```

## Die Map kopieren
Als letztes musst du nur noch die Map auf den Server hochladen. Dazu musst du erstmal den `world`-Ordner vom Server löschen und dann den `world`-Ordner aus der im Abschnitt "Vorraussetzungen" heruntergeladenen ZIP-Datei auf den Server kopieren.

Jetzt ist der Server fertig zum spielen. Hier kannst du mehr über den Spielablauf erfahren: [Spielablauf](Spielablauf)