Beim erstellen einer Welt gibt es einen idealen Ablauf:

1. Server stoppen
2. Alte Welt löschen
3. In den `server.properties` anpassen:
   - `level-seed`
   - `level-name`
   - `level-type`: `minecraft:normal`, `minecraft:flat`, `minecraft:large_biomes`, etc
   - [Experimentelle Spielelemente](https://github.com/annhilati/minecraft/blob/main/doc/minecraft/Feature%20Experiments.md) bei `initial-enabled-packs` angeben
4. Server starten, keiner darf beitreten!
5. Worldgen-Datapacks in `world/datapacks` ablegen
6. Datenpakete über Konsole aktivieren
7. Server stoppen
8. `world/region/**` entfernen ([MC-243458](https://bugs.mojang.com/browse/MC-243458))
9. Server starten