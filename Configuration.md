# Configuring KiteBoard

### Configuring scoreboard and tablist
For details on configuring scoreboard and tablist groups, see [[Groups]]

### Default configuration file ###
```yaml
# KiteBoard 3
general:
  # Enable update checking, recommended.
  enable-update-check: true

  # Enable scoreboard
  enable-scoreboard: true

  # Enable tablist
  enable-tablist: true

  # Enable scoreboard reinstate
  enable-scoreboard-reinstate: false
```

### Configuration options
**Enable update checking**
You may disable update checking if you must. It's recommended that update checking is enabled to receive notifications when a new version is released.

**Enable scoreboard reinstate**
Scoreboard reinstate attempts to resolve scoreboard conflicts between other plugins that change the scoreboard during gameplay, such as mini-game scoreboards.