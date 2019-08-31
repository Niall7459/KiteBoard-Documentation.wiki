This page is dedicated to explain the different options of your config.yml.

For configuring scoreboards and tablist groups, visit the [[Groups]], for messages visit the [[Language Files]] and for announcements the [[Timed Assignment]] page.

### Default config.yml
```yaml
general:
  # Enable update checking.
  enable-update-check: true

  # Enable scoreboards
  enable-scoreboard: true

  # Enable the tablist
  enable-tablist: true

```

### Recommendations
We recommend to keep the `enable-update-check` option set to true, to get notified about new versions.  
If you use another plugin that manages the tablist, action-bar and/or (sub)title, disable the corresponding options in the config and restart your server.