### **Implemented Lua environment supports all default Lua libs (math, os etc.) and some custom functions.**

## Currently implemented API features:
+ __Preset__ - _contains all currently supported presets:_

```
Preset = {
 CUSTOM,
 FULLY_LIT,
 BREATHING,
 COLOR_SHIFT,
 WAVE_UP,
 WAVE_DOWN,
 WAVE_LEFT,
 WAVE_RIGHT,
 FADE_IN,
 FADE_OUT,
 RIPPLE,
 RAIN,
 SNAKE,
 SPIRAL,
 GAME_OVER,
 SCANNER,
 RADAR
}
```



+ __keyboard()__ - _1st argument is action you want to perform, the rest of them depends on action._

   + `keyboard(SET[, preset = Preset.CUSTOM])` - sets keyboard to specified preset
   + `keyboard(COLOR, 1..8)` - sets builtin preset color (1 is red, 8 is rainbow)
   + `keyboard(BRIGHTNESS, 1..50)` - sets keyboard brightness level
   + `keyboard(SPEED, 0..10)` - sets preset speed (0 is fastest [also glitchy], 10 is slowest)
   + `keyboard(KEY, x,y [,r,g,b])` - gets or sets keyboard key color to specified one
   + `keyboard(RESET[, 0..7])` - resets keyboard chunk to zero (all keys in that chunk are turned off)



+ __ite(a,b,c)__ - _helper function which is equivalent to widely known_ `( a ? b : c )`

   > It means that if __a__ is _true_, then take __b__ value, else take __c__ value.



+ __sleep(x)__ - _pauses code execution for **x** miliseconds_
+ __print(string) / println(string)__ - _prints **string** to log window_