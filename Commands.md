# Commands
The main command is `/kiteboard` or `/kb` and will open a GUI, if no arguments are provided.  
You need the permission `kiteboard.gui`, to see the actual GUI

## Available commands
* [/kb about](#about)
* [/kb help](#help)
* [/kb on/off [player]](#onofftoggle)
* [/kb reload](#reload)
* [/kb reset [player]](#reset)
* [/kb set \<board> [player]](#set)
----
### About
> **Syntax**: `/kb about`  
> **Permission**: `kiteboard.about`

This will show the current version of KiteBoard you are running.

### Help
> **Syntax**: `/kb help`  
> **Permission**: `kiteboard.help`

This will display a list of commands.

### On/Off
> **Syntax**:  
> ```
> /kb on
> /kb off
> ```  
> **Permission**: 
> ```
> kiteboard.on
> kiteboard.off
> ```

Enables, disables or toggles the scoreboard for you.

### Reload
> **Syntax**: `/kb reload`  
> **Permission**: `kiteboard.reload`  

This will reload the KiteBoard configuration files from the disk (including scoreboards).  
The scoreboard will disappear for a moment, while the plugin reloads.

### Reset
> **Syntax**: `/kb reset [player]`  

Resets any overridden scoreboard groups back to general assignment, optionally specify a player.

### Set
> **Syntax**: `/kb set <group> [player]`  
> **Permission**: 
> ```
> kiteboard.set
> ```

Sets the scoreboard of either you or a specified player.  
`<group>` is required while `[player]` can be optional.

**This will bypass any permissions required for the player to see the scoreboard!**