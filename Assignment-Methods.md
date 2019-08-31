## Assignment Criteria

Assignment methods in KiteBoard are used to dynamically allocate different groups to different players based ona  number of criteria, currently KiteBoard supports 3 criteria:

All groups in KiteBoard support a hierarchal priority system, this means scoreboards with a a higher priority will be assigned over lower ones.

You can define a scoreboard priority in the settings block:
```yaml
setting:
  priority: 1
```

KiteBoard 3 introduced support to combine multiple assignment methods, this mean you can use any of the below in combination with each other.

**World based assignment**
Assign a scoreboard when the player is in this world
```yaml
assignment:
  when-in-world:
    type: WORLD
    world: "world_the_end"
```

**Permission based assignment**
Assign a scoreboard when the player has a certain permission (or if `default: true` this is automatically assigned)
```yaml
assignment:
  when-permission:
    type: PERMISSION
    permission: "your.custom.permission"
    default: true
```

**Event trigger based assignment**
Assign a scoreboard when the player is involved in a specified event
```yaml
assignment:
  when-join-server:
    type: EVENT
    event: org.bukkit.event.player.PlayerJoinEvent
    event-player: getPlayer
```
