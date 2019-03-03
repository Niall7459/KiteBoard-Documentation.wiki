# Developer API
KiteBoard has a simple set of methods to allow plugins to introduce KiteBoard functionality in their plugins.

**The KiteBoard API is currently very minimal. The structure may be likely to change over coming months.**

### Setting the visibility:
This snippet will hide the players scoreboard.
```
Player player;
GroupType groupType = GroupType.SCOREBOARD;
VisibilityType visibilityType = VisibilityType.OFF
KiteBoardAPI.setVisibility(player, groupType, visibilityType);```