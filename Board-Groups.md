## Configuring sidebars
KiteBoard has the ability to present multiple boards accordingly to permissions, which allows different scoreboards to be shown for different groups (e.g Players and Admins) and per-world scoreboards.

To be able to view a board group, users will need the permission `kiteboard.group.<boardname>`.  
For example, if you want a group to be able to view the scoreboard `admin`, you will need to assign the `kiteboard.group.admin` permission, where the board file name is `admin.yml`.  
If a player has permission for more than one scoreboard at one time, KiteBoard will assign the highest priority scoreboard.
See more on [[Assignment Methods]]

Board configuration files are present in `plugins/KiteBoard/boards`

## default.yml
```yaml
###########################################
#                                         #
# KiteBoard, Default Group Configuration  #
#                                         #
###########################################

# Using the priority option:
# If you are using multiple scoreboards, you can set a priority for each board.

# 1 - Lowest          4 - High
# 2 - Low             5 - Highest
# 3 - Medium          6 - Even Higher

# Priority levels start at 1 (1 being the lowest) all the way up to as many boards you have.
# If a player has permissions for multiple boards, the plugin will choose the board with the highest priority.

# Permissions for board groups will be "kiteboard.group.{board name}"
# For example, for this board group, the permission would be "kiteboard.group.default"

# Always be aware that if you are an operator, you will be given permission for all the board groups.
# If you would like to give this board group out by default set the "default" option under "settings" to "true"

# Remember, you can always ask for support via spigot conversation or skype.

settings:
  default: true
  priority: 1
  enabled: true

content:
  title:
    frames:
    - '<glow repeatfirst=10>KiteBoard</glow>'
    interval: 1
  header:
    frames:
    - '<rainbow>&m----------------------------</rainbow>'
    interval: 2
  player-label:
    frames:
    - '&e&l» &6&lPlayer:'
    interval: 100

  player-name:
    frames:
    - '&7<typewriter>{player}</typewriter>'
    interval: 1

  player-location:
    frames:
    - '&7{x}, {y}, {z}'
    interval: 1

  spacer:
    frames:
    - ''
    interval: 100

  news-label:
    frames:
    - '&e&l» &6&lNews:'
    interval: 100

  news-scroller:
    frames:
    - '<scroll width=26>&cBreaking: &7 We are using the best scoreboard plugin around!</scroll>'
    interval: 2

  spacer2:
    frames:
    - '&r'
    interval: 100

  about-label:
    frames:
    - '&e&l» &6&lAbout:'
    interval: 100

  about-text:
    frames:
    - '<rainbow>Thanks for buying KiteBoard!</rainbow>'
    interval: 2

  footer:
    frames:
    - '<rainbow>&m----------------------------</rainbow>'
    interval: 2
```