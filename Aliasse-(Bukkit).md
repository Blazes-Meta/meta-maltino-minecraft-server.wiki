> [!WARNING]\
> Diese Funktion benötigt eine Bukkit-Software

Mit Befehls-Aliassen können einfach Befehle hinzugefügt werden, die dann als Alternative für einen anderen Befehl fungieren. 

Aliasse werden in `commands.yml` definiert. Dort können allerdings keine Berechtigungen verändert werden. Wenn der umschriebene Befehl nur von Operatoren benutzt werden kann, gilt das auch für den Alias.

## Beispiele

```yml
aliases:
  sleeppls:
  - function st:broadcast/sleep
```
fügt den Befehl `/sleeppls` hinzu, der eine bestimmte Funktion ausführt.

***

```yml
aliases:
    summon:
    - []
```
entfernt den Befehl `/summon` aus der Befehlsliste

***

```yml
aliases:
    icanhasversion:
    - "bukkit:version"
    version:
    - []
```
fügt den Befehl `/icanhasbukkit` hinzu, der `bukkit:version` ausführt und entfernt `version` aus der Befehlsliste

***

```yml
aliases:
    time:
    - "bukkit:time $1-"
```
überschreibt Minecrafts `/time` Befehl und nutzt den von bukkit mit dem ersten Argument