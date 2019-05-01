# Configuring KiteBoard

As of KiteBoard 2.0, Configuring the Tablist has been moved to a separate configuration file. [More Information](https://github.com/Niall7459/KiteBoard-Documentation/wiki/Tablist-Configuration) On configuring the Tablist.
```yaml                                                               
general:
  enable-config: true
  config-version: 4
  enable-notices: true
  enable-update-check: true
  server-time-format: hh:mm:ss
  group-refresh:
    enabled: true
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