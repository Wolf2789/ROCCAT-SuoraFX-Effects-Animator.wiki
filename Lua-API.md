# Lua API
### **Implemented Lua environment supports all default Lua libs (math, os etc.) and some custom functions.**

## Currently implemented API features:
+ __Preset__

   _contains all currently supported presets:_

   `Preset = { CUSTOM, WAVE_U, WAVE_D, WAVE_L, WAVE_R, COLORSHIFT }`


+ __keyboard_update()__

   _takes zero or one argument, which is choosen Preset to set_

   + `keyboard_update(Preset.COLORSHIFT)` - sets current preset to colorshift
   + `keyboard_update()` is equivalent for `keyboard_update(Preset.CUSTOM)`


+ __keyboard_key()__

   _takes 2 or 5 arguments_

   + 2 arguments
   > 'keyboard_key(x,y)' returns r,g,b value of choosen x,y key, eg.:
   `local r,g,b = keyboard_key(x,y)`

   + 5 arguments
   > 'keyboard_key(x,y,r,g,b)' sets r,g,b value of choosen x,y key, eg.:
   `keyboard_key(16,7,255,255,0) keyboard_update()`


+ __ite(a,b,c)__

   _helper function which is equivalent to widely known_ `( a ? b : c )`

   > It means that if __a__ is _true_, then take __b__ value, else take __c__ value.