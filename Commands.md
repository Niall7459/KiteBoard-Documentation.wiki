# Commands
The main command is `/kiteboard` or `/kb` and will open a GUI, if no arguments are provided.  
You need the permission `kiteboard.gui`, to see the actual GUI

## Available commands
* [[/kb about|Commands#about]]
* [[/kb help|Commands#help]]
* [[/kb debug|Commands#debug]]
* [[/kb on/off/toggle [player]|Commands#onofftoggle]]
* [[/kb reload|Commands#reload]]
* [[/kb reset [player]|Commands#reset]]
* [[/kb send \<player> \<type> \<interwal> \<message>|Commands#send]]
* [[/kb sendall \<type> \<interval> \<message>|Commands#sendall]]
* [[/kb set \<board> [player]|Commands#set]]
* [[/kb setall \<board>|Commands#setall]]
* [[/kb status|Commands#status]]

----
### About
`/kb about`  
Permission: `kiteboard.about`  
This will show the current version of KiteBoard you are running.

### Help  
`/kb help`  
Permission: `kiteboard.help`  
This will display a list of commands.

### Debug
`/kb debug`  
Permission: `kiteboard.debug`  
This will generate a link/code to a debug report, which will look something like this:  
`167.99.196.184/paste/?id=XXXXXX`  
(I have not purchased a domain yet, apologies for the numbers)

### On/Off/Toggle
* `/kb on`
* `/kb off`
* `/kb toggle [player]`

Permission: `kiteboard.toggle` for yourself and `kiteboard.toggle.other` for toggling other players.  
Enables, disables or toggles the scoreboard for you. A playername can be given as argument after the toggle-command, to enable/disable the scoreboard of that player.

### Reload
`/kiteboard reload`  
Permission: `kiteboard.reload`  
This will reload the KiteBoard configuration files from the disk (including scoreboards).  
The scoreboard will "freeze" for a moment, while the plugin reloads.

### Reset
`/kiteboard reset [player]`  
Optional arguments: `[player]` Reset this players board to permission based. If non specified, this will reset your own.

### Send
`/kiteboard send <player> <type> <interval> <message>`  
Required arguments:  
`<player`: The player to send the message to.  
`<type>`: One of either `actionbar`, `title`  
`<interval>`: The interval for animation.  
`<message>`: Message or animation string to send.  
**Note:** The `<message>` argument supports animation strings (see [[Animations]])

### Sendall
`/kiteboard sendall <type> <interval> <message>`  
Required arguments:  
`<type>`: One of either `actionbar`, `title`  
`<interval>`: The interval for animation.  
`<message>`: Message or animation string to send.  
**Note:** The `<message` argument supports animation strings (see [[Animations]])

### Set
`/kiteboard set <board> [player]`  
Permission: `kiteboard.set` and `kiteboard.set.other`  
Required arguments: `<board>` Name of the board group you want to set  
Optional arguments: `[player]` Optional player to set the board, If non specified, it will set your own.  
**Note: This overrides any permissions required to view the board group**

### Setall
`/kiteboard setall <board>`  
Permission: `kiteboard.setall`  
Required arguments: `<board>` The board group to set everyones scoreboard to.

### Status
`/kiteboard status`  
Permission: `kiteboard.status`  
This will show enabled, disabled or unavailable features.