### Commands

### Graphical interface
A basic graphical interface is provided. To access it use `/kb` or `/kiteboard`
Permission: `kiteboard.gui`

### View help <br>
`/kiteboard help`<br>
Permission: `kiteboard.help`<br>
This will display a list of commands.

### About
`/kiteboard about`<br>
Permission: `kiteboard.about`<br>
This will show the current version of KiteBoard you are running.

### Reload
`/kiteboard reload`<br>
Permission: `kiteboard.reload`<br>
This will reload the KiteBoard configuration files from the disk (including scoreboards) for a certain amount of time the scoreboards will stop and reset.

### Debug Report
`/kiteboard debug`<br>
Permission: `kiteboard.debug`<br>
This will generate a link/code to a debug report, which will look something like this:<br> `167.99.196.184/paste/?id=XXXXXX`
(I have not purchased a domain yet, apologies for the numbers)

### View status
`/kiteboard status`<br>
Permission: `kiteboard.status`
This will show enabled, disabled or unavailable features.

### Toggling the scoreboard
Permission: `kiteboard.toggle` and `kiteboard.toggle.other`<br>
```
/kiteboard on
/kiteboard off
/kiteboard toggle [player]
```
This will turn on/off the scoreboard. Optional player can be used in the toggle command.

### Set the scoreboard
`/kiteboard set <board> [player]`<br>
Permission: `kiteboard.set` and `kiteboard.set.other`
<br>
Required arguments: `<board>` Name of the board group you want to set<br>
Optional arguments: `[player]` Optional player to set the board, If non specified, it will set your own.<br>
**Note: This overrides any permissions required to view the board group**

### Reset the scoreboard
`/kiteboard reset [player]`<br>
Optional arguments: `[player]` Reset this players board to permission based. If non specified, this will reset your own.

### Set all player boards
`/kiteboard setall <board>`<br>
Permission: `kiteboard.setall`<br>
Required arguments: `<board>` The board group to set everyones scoreboard to.

### Send rich message
`/kiteboard send <player> <type> <interval> <message>`<br>
Required arguments:<bt>
`<player`: The player to send the message to.<br>
`<type>`: One of either `actionbar`, `title`<br>
`<interval>`: The interval for animation.<br>
`<message>`: Message or animation string to send.<br>
**Note:** The `<message` argument supports animation strings (see [Animations](https://github.com/Niall7459/KiteBoard-Documentation/wiki/Animations))

### Broadcast rich message
`/kiteboard sendall <type> <interval> <message>`<br>
Required arguments:<bt>
`<type>`: One of either `actionbar`, `title`<br>
`<interval>`: The interval for animation.<br>
`<message>`: Message or animation string to send.<br>
**Note:** The `<message` argument supports animation strings (see [Animations](https://github.com/Niall7459/KiteBoard-Documentation/wiki/Animations))