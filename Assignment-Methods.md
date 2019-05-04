## Assignment Methods

An assignment method determines how KiteBoard chooses when to display a scoreboard for a user.
There are 3 built in assignment methods:

**Permission-based Assignment:**
```
settings:
  default: false
  priority: 1
```
This is the default assignment method, if a user has the permission `kiteboard.group.{name}` where `{name}` is the config file name, they are eligible for this scoreboard. KiteBoard will check the priority of each scoreboard and assign the highest. If `default` is set to true, this scoreboard group does not require any permission.

**World-based Assignment**
```
settings:
  enabled-worlds:
  - world_the_nether
  priority: 10
```
This option allows a board group to only appear in certain worlds defined in a list. KiteBoard will check the priority of each scoreboard and assign the highest.

**Event-Trigger based Assignment:**
```
settings:
  trigger:
    event: "pvp_combat"
    stay-ticks: 100
```
This options only displays a board group when its defined event is triggered. `event` is the event name (one of the provided), `stay-ticks` is the amount of ticks this scoreboard will be shown for, until hidden. 
**Note:** 20 ticks equals 1 second. Event trigger scoreboards override any current scoreboard, regardless of priority.

