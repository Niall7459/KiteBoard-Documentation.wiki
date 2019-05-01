## Tablist Configuration.
As of KiteBoard 2.0, Configuring the Tablist is handled by a separate configuration file, `tablist.yml` Tablist configuration supports all the available features as the scoreboard does.

`tablist.yml`
```yaml
settings:
  advanced-config: true

content:
  header:
    1:
      frames:
        - "&7&m----------------"
      interval: 100
    2:
      frames:
        - "&d&lKite&e&lMC"
      interval: 100
    3:
      frames:
        - "<fadein>The #1 Minecraft Server</fadein>"
        - "<pause times=40>The #1 Minecraft Server</pause>"
        - "<fadeout>The #1 Minecraft Server</fadeout>"
        - "<fadein>Survival</fadein>"
        - "<pause times=20>Survival</pause>"
        - "<fadeout>Survival</fadeout>"
        - "<fadein>Creative</fadein>"
        - "<pause times=20>Creative</pause>"
        - "<fadeout>Creative</fadeout>"
        - "<fadein>Skyblock</fadein>"
        - "<pause times=20>Skyblock</pause>"
        - "<fadeout>Skyblock</fadeout>"
        - "<fadein>Factions</fadein>"
        - "<pause times=20>Factions</pause>"
        - "<fadeout>Factions</fadeout>"
        - "<fadein>Capture the flag</fadein>"
        - "<pause times=20>Capture the flag</pause>"
        - "<fadeout>Capture the flag</fadeout>"
      interval: 1
    4:
      frames:
        - "&7&m----------------"
      interval: 100
  footer:
    1:
      frames:
        - ""
      interval: 100
    2:
      frames:
        - "&7Powered by"
      interval: 100
    3:
      frames:
        - "&dKite&eBoard &7v2.0"
      interval: 100
```