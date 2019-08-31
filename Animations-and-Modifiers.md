# Using Animation Tags
Animation tags can be used to create quick and effective animations.

## Available animations
* [[Blink|Animations and Modifiers#blink]]
* [[Fadein|Animations and Modifiers#fadein]]
* [[Fadeout|Animations and Modifiers#fadeout]]
* [[Glow|Animations and Modifiers#glow]]
* [[Left|Animations and Modifiers#left]]
* [[Pause|Animations and Modifiers#pause]]
* [[Pulse|Animations and Modifiers#pulse]]
* [[Rainbow|Animations and Modifiers#rainbow]]
* [[Rounding|Animations and Modifiers#round]]
* [[Wave|Animations and Modifiers#wave]]
* [[Right|Animations and Modifiers#right]]
* [[Scroll|Animations and Modifiers#scroll]]
* [[Typewriter|Animations and Modifiers#typewriter]]
* [[Healthbar|Animations and Modifiers#healthbar]]

### Blink
![](https://i.imgur.com/9SHT6mF.gif)  
Makes a text blink (appear and disappear)  
**Syntax**: `<blink>Blinking text</blink>`

### Fadein
![](https://i.imgur.com/WihXA0s.gif)  
Lets a text fade in.  
**Syntax**: `<fadein>Text goes from black to white</fadein>`

### Fadeout
![](http://167.99.196.184/images/uploads/S7dntahjDb.png)  
Lets a text fade out.  
**Syntax**: `<fadeout>Text goes from white to black</fadeout>`


### Glow
![](https://i.imgur.com/BpVMGz2.gif)  
A glow/wave effect.  
**Syntax**: `<glow normal=&7 start=&d middle=&5 end=&d size=5 pause=10>Glowing text</glow>`

**Options**:  
- `start`: the starting color combination for the glow
- `middle`: the main glow color.
- `end`: the ending color for the glow.
- `size`: Size of the middle glow section. (Keep this smaller than the text itself)
- `pause`: X times of the frames to pause the text (f.e. `20` means `20*frame-update`)
- `normal`: The normal color when not glowing.

### Left
![](https://i.imgur.com/Rw1GKqz.png)  
Makes the text be aligned to the left (Also adds spaces to reach the length of `width`)  
**Syntax**: `<left width=32>Align text left</left>`

**Options**:
- `width`: this should be the width of your scoreboard. e.g 32

### Pause
Pause the text for x times of the update-rate (f.e. `20` means `20*interval`)  
**Syntax**: `<pause times=10>Repeat this text for 10 ticks</pause>`

**Options**:
- `times`: Amount of `interval` to repeat (f.e. 20 would repeat for 20 ticks if the interval is 1).

### Pulse
![](https://i.imgur.com/kHrazft.gif)  
Basicly a combination of [[fadein|Animations#fadein]] and [[fadeout|Animations#fadeout]].  
**Syntax**: `<pulse pause=1 color=multi>Pulsating text</pulse>`  

**Options**:
- `pause`: X times of the frames to pause the text (f.e. `20` means `20*frame-update`)
- `color`: Selection of red, yellow, blue, cyan, white, black, multi, green<br>

### Round
Rounds a decimal number
**Syntax**: `<round mode=HALF_EVEN format=#.##>1843219.321</round>`
**Options**
- mode: The mode to use to round, see available modes: https://docs.oracle.com/javase/8/docs/api/java/math/RoundingMode.html
- format: Format to round the number to, example:
1 decimal place - #.#
2 decimal places - #.##

### Rainbow
![](https://i.imgur.com/gMH5ksY.gif)  
Changes the color of the text repeadatly.  
**Syntax**: `<rainbow>Creates rainbow text</rainbow>`

### Wave
![](https://i.imgur.com/b5g9Yzr.gif)  
Creates a color wave effect, by default the colors form a rainbow, you can customise this, as seen below:  
**Syntax**: `<wave colors="&e,&a,&c">Wave effect</wave>`
 
### Right
![](https://i.imgur.com/E6rqVo9.png)  
Aligns the text to the right.  
**Syntax**: `<right width=32>Align right</right>`

**Options**:
- `width`: this should be the width of your scoreboard. e.g 32

### Scroll
![](https://i.imgur.com/K4J1GXY.gif)  
Makes scrolling text.  
**Syntax**: `<scroll width=32 space=32>This will create scrolling text</scroll>`

**Options**:
- `width`: the width of the scroller.
- `space`: space between each scrolling text section

### Typewriter
![](https://i.imgur.com/H13aVTZ.gif)  
Adds a blinking curser and writes the text one letter at a time.  
**Syntax**: `<typewriter cursor=_ reverse=true pause=10>This text will be typed</typewriter>`  

**Options**:
- `cursor`: The symbol to use instead of an underscore.
- `reverse`: Untype the text after.
- `pause`: X times of the frames to pause the text (f.e. `20` means `20*frame-update`)

### Healthbar
![](https://i.imgur.com/gEgatXV.gif)  
Creates a dynamic healthbar based off of a value of placeholder.  
**Syntax**: `<healthbar symbol=♥ fill=&c empty=&7>{health}</healthbar>`

**Options:**
- `symbol`: The symbol to use in place of the default ♥ symbol.
- `fill`: The color used to shade in health.
- `empty`: The color used to fill the remainder of the healthbar