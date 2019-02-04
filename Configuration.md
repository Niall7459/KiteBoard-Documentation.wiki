This page is dedicated to explain the different options of your config.yml.

For Scoreboards, visit the [[Scoreboard]], for tablist the [[Tablist]], for messages the [[Messages]] and for announcements the [[Announcements]] page.

### Default config.yml
```yaml
# 
#                                                                 #
#  #   #                       ####                               #
#  #   #  #####  #####  #####  #   #   ###    ###   ####   ####   #
#  #  #     #      #    #      #   #  #   #  #   #  #   #  #   #  #
#  ###      #      #    ###    ####   #   #  #####  ####   #   #  #
#  #  #     #      #    #      #   #  #   #  #   #  #   #  #   #  #
#  #   #    #      #    #      #   #  #   #  #   #  #   #  #   #  #
#  #   #  #####    #    #####  #####   ###   #   #  #   #  ####   #
#                                                                 #
# Made by Niall7459                                               #
# GitHub wiki: github.com/Niall7459/KiteBoard-Documentation/wiki  #
#                                                                 #
general:
  enable-config: true
  config-version: 4
  enable-notices: true
  enable-update-check: true
  server-time-format: hh:mm:ss
  group-refresh:
    enabled: true
    interval: 20
  board-reinstate:
    enabled: false
    interval: 20
  scoreboard-show-delay: 0
  async-scheduling: true
features:
  tablist:
    enabled: true
  welcome-message:
    enabled: true
    title:
      frames:
      - <glow>KiteBoard</glow>
      interval: 3
    subtitle:
      frames:
      - '&7Welcome, <rainbow>{player}</rainbow>'
      interval: 10
  actionbar-welcome:
    enabled: true
    frames:
    - <fadein>Welcome, {player}</fadein>
    - <glow normal=&f start=&9 middle=&1 end=&9 size=5>Welcome, {player}</glow>
    - <erase>Welcome, {player}</erase>
    interval: 3
```

### Recommendations
We recommend to keep the `enable-update-check` option set to true, to get notified about new versions.  
If you use another plugin that manages the tablist, action-bar and/or (sub)title, disable the corresponding options in the config and restart your server.