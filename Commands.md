# Commands
The main command is `/kiteboard` or `/kb` and will open a GUI, if no arguments are provided.  
You need the permission `kiteboard.gui`, to see the actual GUI

## Available commands
* [/kb about](#about)
* [/kb help](#help)
* [/kb debug](#debug)
* [/kb on/off/toggle [player]](#onofftoggle)
* [/kb reload](#reload)
* [/kb reset [player]](#reset)
* [/kb send \<player> \<type> \<interwal> \<message>](#send)
* [/kb sendall \<type> \<interval> \<message>](#sendall)
* [/kb set \<board> [player]](#set)
* [/kb setall \<board>](#setall)
* [/kb status](#status)

----
### About
> **Syntax**: `/kb about`  
> **Permission**: `kiteboard.about`

This will show the current version of KiteBoard you are running.

### Help
> **Syntax**: `/kb help`  
> **Permission**: `kiteboard.help`

This will display a list of commands.

### Debug
> **Syntax**: `/kb debug`  
> **Permission**: `kiteboard.debug`
>
> **This is no longer used in KiteBoard2!**

This will generate a link/code to a debug report, which will look something like this:  
`167.99.196.184/paste/?id=XXXXXX`  
(I have not purchased a domain yet, apologies for the numbers)

### On/Off/Toggle
> **Syntax**:  
> ```
> /kb on
> /kb off
> /kb toggle [player]
> ```  
> **Permission**: 
> ```
> kiteboard.toggle       (To change your own)
> kiteboard.toggle.other (To change others)
> ```

Enables, disables or toggles the scoreboard for you. A playername can be given as argument after the toggle-command, to enable/disable the scoreboard of that player.

### Reload
> **Syntax**: `/kb reload`  
> **Permission**: `kiteboard.reload`  

This will reload the KiteBoard configuration files from the disk (including scoreboards).  
The scoreboard will "freeze" for a moment, while the plugin reloads.

### Reset
> **Syntax**: `/kb reset <board>`  

Resets `<board>` from you.

### Send
> **Syntax**: `/kb send <player> <type> <interval> <message>`  
> **Permission**: `kiteboard.send`

Arguments:  
* `<player>`: The target to send the message to.  
* `<type>`: Either `actionbar` for actionbar or `title` for title.  
* `<interval>`: The interval for animations.  
* `<message>`: The message to send.

**Note:** The `<message>` argument supports animation strings (see [[Animations]])

### Sendall
> **Syntax**: `/kb sendall <type> <interval> <message>`  
> **Permission**: `kiteboard.sendall`

Similar to [/kb send](#send) but sends the actionbar or title to all players.  
Arguments are all the same with the exception of `<player>` not being needed.

### Set
> **Syntax**: `/kb set <board> [player]`  
> **Permission**: 
> ```
> kiteboard.set       (To set for yourself)
> kiteboard.set.other (To set for others)
> ```

Sets the scoreboard of either you or a specified player.  
`<board>` is required while `[player]` can be optional.

**This will bypass any permissions required for the player to see the scoreboard!**

### Setall
> **Syntax**: `/kiteboard setall <board>`  
> **Permission**: `kiteboard.setall`

Similar to [/kb set](#set) but sets the scoreboard to all online players.

**This will bypass any permissions required for the players to see the scoreboard!**

### Status
> **Syntax**: `/kiteboard status`  
> **Permission**: `kiteboard.status`

This will show enabled, disabled or unavailable features.