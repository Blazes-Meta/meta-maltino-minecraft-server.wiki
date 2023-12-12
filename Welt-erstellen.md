Beim erstellen einer Welt gibt es einen idealen Ablauf:

1. Server stoppen
2. Alte Welt löschen
3. In den `server.properties` anpassen:
   1. `level-seed`
   2. `level-name`
   3. `level-type`: `minecraft:normal`, `minecraft:flat`, `minecraft:large_biomes`, etc
   4. Experimentelle Spielelemente bei `initial-enabled-packs` angeben ([annhilati/minecraft](https://github.com/annhilati/minecraft/blob/main/doc/minecraft/Feature%20Experiments.md))
4. Server starten, keiner darf beitreten!
5. Worldgen-Datapacks in `world/datapacks` ablegen
6. Datenpakete über Konsole aktivieren
7. Server neustarten