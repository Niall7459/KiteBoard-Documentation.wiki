# Configuring KiteBoard

## Main Configuration File
```yaml
general:
  enable-config: true
  config-version: 4
  enable-notices: true
  enable-update-check: true
settings:
  server-time-format: hh:mm:ss
  group-refresh:
    enabled: true
    interval: 100
    check-world-change: true
  board-reinstate:
    enabled: false
    interval: 20
  scoreboard-show-delay: 20
  async-scheduling: true
  update-method: SIDEBAR_V2
features:
  show-no-board-available-message: false
  tablist:
    enabled: true
    header:
      frames:
      - \n&e&lWelcome to\n&7====== <glow start="&e&l" middle="&6&l" end="&e&l">Kite
        Network</glow> &7======\n
      - \n&e&lWelcome to\n&7====== <pulse color="yellow">&lKite Network</pulse> &7======\n
      interval: 2
    footer:
      frames:
      - '\n&7Used ram: &f%server_ram_used%\n&7Total ram: &f%server_ram_max%\n&o&7Powered
        By <rainbow>&lKiteBoard</rainbow>\n'
      interval: 4
  welcome-message:
    enabled: true
    title:
      frames:
      - <glow start="&e&l" middle="&6&l" end="&e&l">KiteBoard</glow>
      - |-
        <pulse color="yellow>&lKiteBoard</pulse>
      interval: 3
    subtitle:
      frames:
      - <rainbow>Welcome Back, {Player}</rainbow>
      interval: 10
  actionbar-welcome:
    enabled: true
    frames:
    - <glow start="&e&l" middle="&6&l" end="&e&l">Welcome</glow> &7&l&o{player}
    - '&7&lWelcome <rainbow>&l&o{player}</rainbow>'
    interval: 3
```
Update checking is highly recommended for new features and improvements.  
You may use legacy versions if you would like.  
If appropriate, I can provide additional support for unsupported versions.

The tablist has basic multiline support. use `\n` to create a new line.  
**Note:** Only one animation can be used in each header/footer. Using multiple ones seperated by `\n` will cause problems.

Reflection features are only supported on *minecraft server versions 1.8 and above*. This includes:
* Actionbar Welcome Messages
* Title welcome messages
* Tablist
* /kiteboard send command.