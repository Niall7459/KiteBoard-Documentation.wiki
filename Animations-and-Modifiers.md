# Animations and Modifiers
If you're looking for information on the Animations expansion, see the [placeholder page](https://github.com/PlaceholderAPI/PlaceholderAPI/wiki/Placeholders#animations)
### Skip to:
- [Align](#Align)
- [Appear](#Appear)
- [Erase](#Erase)
- [Flash](#Flash)
- [Fade](#Fading-text)
- [Format](#Format-number)
- [Health Bar](#Health-Bar)
- [Marquee](#Marquee)
- [Pause](#Pause)
- [Pulse](#Pulse)
- [Rainbow](#Rainbow)
- [Shine](#Shine)
- [Typewriter](#Typewriter)
- [Wave](#Wave)

### Animation format:
HTML Parser
```html
<tag-name option1 option2=false, option3=&0>Animation text</tag-name>
```

All animation options use american spelling.

## Align
![](https://i.imgur.com/2R0ULXE.png)

This animation uses implicit boolean options. A true value is not required and will be inferred as long as the option name is present. (Introduced v3.1, May 2020)

**Align left:**
```html
<align left width=32>Text aligned left</align>
```
**Align right:**
```html
<align right width=32>Text aligned right</align>
```
| Option | Description                         | Default |
|--------|-------------------------------------|---------|
| Width  | Width of container to align within. | 32      |
| Left   | Align left                          | false   |
| Right  | Align right                         | false   |


## Appear
![](https://i.imgur.com/n9Soj1p.gif)

Make text appear

```html
<appear>Appearing text</appear>
```

With a fading effect:

```html
<appear fade>Appearing text</appear>
```

## Erase
![](https://i.imgur.com/TrQCcJ5.gif)

Erase text
```html
<erase>Erasing text</erase>
```

With a fading effect:

```html
<erase fade>Erasing text</erase>
```


## Flash
![](https://i.imgur.com/99pdZmb.gif)  
```html
<flash>Flashing text</flash>
```

## Fading text
![](https://i.imgur.com/XRT4vA2.gif)
![](https://i.imgur.com/RwJANJf.gif)

**Available variants:**<br>
This animation uses implicit boolean options. A true value is not required and will be inferred as long as the option name is present. (Introduced v3.1, May 2020)

**Fade in:**
```html
<fade in>Text fading in</fade>
```

**Fade out:**
```html
<fade out>Text fading out</fade>
```

## Format number
Format a decimal number

```html
<format format=#.## mode=HALF_EVEN></format>
```
| Option | Description                                                                                                                                                          | Default   |
|--------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|
| Format | The decimal format used to format this number, see [Decimal Formatting](https://docs.oracle.com/javase/tutorial/i18n/format/decimalFormat.html) for more information | #.##      |
| Mode   | Rounding mode to use when formatting, see [Rounding Modes](https://docs.oracle.com/javase/7/docs/api/java/math/RoundingMode.html) for more information               | HALF_EVEN |

## Health bar
![](https://i.imgur.com/gEgatXV.gif)  
Creates a healthbar

```html
<healthbar symbol=♥ fill=&c empty=&7 size=10 max=20>%player_health%</healthbar>
```

| Option | Description                                                                                                                | Default |
|--------|----------------------------------------------------------------------------------------------------------------------------|---------|
| Symbol | Symbol used to represent the health bar                                                                                    | ♥       |
| Fill   | Colour to fill the health bar with                                                                                         | &c      |
| Empty  | Colour to fill the empty health bar with                                                                                   | &7      |
| Size   | Number of symbols used to represent healthbar                                                                              | 10      |
| Max    | Maximum value of health bar. This should be an entity's max health. For event triggers use: {event.getEntity.getMaxHealth} | 20      |

## Marquee
![](https://i.imgur.com/3JXVRMa.gif)  

Create marquee/scrolling text 
```html
<marquee width=32 space=32>Scrolling text</marquee>
```
| Option | Description                                                                                         | Default |
|--------|-----------------------------------------------------------------------------------------------------|---------|
| Width  | Width of container to fit the scroller within                                                       | 32      |
| Space  | Whitespace between scrolling the text again. This is required to be longer than the provided width. | 32      |


## Pause
Repeat text for a number of frames.
```html
<pause times=10>This text is repeated for 10 frames</pause>
```
| Option | Description                              | Default |
|--------|------------------------------------------|---------|
| Times  | Amount of frames to repeat this text for | 10      |

## Pulse
![](https://i.imgur.com/S1A0v1e.gif)

Create pulsing text

```html
<pulse color=multi pause=1>Pulsating text</pulse>
```
| Option | Description                                                                       | Default |
|--------|-----------------------------------------------------------------------------------|---------|
| Color  | Color to pulse, one of: multi, white, black, red, yellow, blue, pink, green, cyan | multi   |
| Pause  | Amount of frames to hold full brightness at                                       | 1       |


## Rainbow
![](https://i.imgur.com/K4NPxrA.gif)  

Creates a rainbow color cycle of text.

```html
<rainbow>Rainbow text</rainbow>
```

## Shining text
![](https://i.imgur.com/J7evybp.gif)  

```html
<shine>Shining Text</shine>
```

```html
<shine start=&9 middle=&4 end=&9 normal=&7>Shining Text</shine>
```
Available options:
| Option | Description                                              | Default |
|--------|----------------------------------------------------------|---------|
| Start  | Starting shine colour                                    | &d      |
| Middle | Primary shine color                                      | &5      |
| End    | Ending shine color                                       | &d      |
| Size   | Size of the shine                                        | 5       |
| Normal | Normal text color                                        | &f      |
| Speed  | Step to iterate through the text per frame               | 1       |
| Pause  | Amount of frames to pause before running the shine again | 10      |

## Typewriter
![](https://i.imgur.com/dCoRGVp.gif)  

Create typing text with flashing cursor
```html
<typewriter cursor=_ pause=10 reverse>Typing text</typewriter>
```
| Option  | Description                                    | Default |
|---------|------------------------------------------------|---------|
| Cursor  | Character to use as the flashing symbol        | _       |
| Pause   | Amount of frames to pause after typing.        | 10      |
| Reverse | Reverses the animation with un-typing the text | True    |

## Wave
![](https://i.imgur.com/drKlRXT.gif)

```html
<wave>Rainbow wave text</wave>
```
Customising the colors:
```html
<wave colors=&e,&a,&c>Wave text</wave>
```
| Option | Description                    | Default              |
|--------|--------------------------------|----------------------|
| Colors | Comma separated list of colors | &c,&e,&6,&a,&9,&1,&d |
