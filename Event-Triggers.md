Event Triggers are a new feature introduced in KiteBoard 2.0

You can define an event trigger within the board groups configuration file, for example:
```
settings:
  default: true
  priority: -1
  enabled: true
  advanced-config: true

  trigger:
    event: "pve_combat"
    stay-ticks: 100
```

This triggers the board to show when a player combats with another entity, the board will show for 100 ticks (5 seconds) before closing again.

### Available event triggers:
***Currently, there are only a couple of event triggers released in KiteBoard 2.0. More are planned over coming updates.***
- `pve_combat`
- `pvp_combat`
- `player_join`
- `player_death`

### Event trigger placeholders:
*** For combat events: ***
- `{opponent_name}` - The name of the entity/player the user has interacted with.
- `{opponent_health}` - Health of the opponent.