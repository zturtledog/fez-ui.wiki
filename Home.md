# fez-ui
Welcome to the fez-ui wiki!/
henceforth referred to a fez

## about
a ui library for p5.js

Please note that this wiki is for the new version not the legacy one.\
for the legacy one, see [How to I_AM_UI_OLD](https://github.com/zturtledog/fez-ui/blob/main/How_To_Use_I_AM_UI_OLD.md).\
Also please note that the legacy version is garbage. (to be safe just don't use it)

## a list of features:
### util
hitbox\
iiil\
gridlock

### ui
[button](https://github.com/zturtledog/fez-ui/wiki/ui#button)\
[vslider](https://github.com/zturtledog/fez-ui/wiki/ui#vslider)\
[slider](https://github.com/zturtledog/fez-ui/wiki/ui#slider)\
[slider2d](https://github.com/zturtledog/fez-ui/wiki/ui#slider2d)\
[onelinetext](https://github.com/zturtledog/fez-ui/wiki/ui#onelinetext)\
[checkbox](https://github.com/zturtledog/fez-ui/wiki/ui#checkbox)

### gui
hyperect\
centeredtext

## comming someday
colorpicker\
draggables    --a window like structure that can be dragged(offset can be applied)

## getting started

import i-am-ui-new.js into your project\
it is important to put `uiupd()` at the end of your draw function

like this:
```js
function draw() {
  //your code here!
  
  uiupd()
}
```
