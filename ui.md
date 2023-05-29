# ui
all examples assume that setup was called as normal and that a canvas was created.\
note that these examples are untested but should still work fine

## button
The button is a button.

button takes `(x,y,w,h,r)` as arguments.\
`r` tells the function that you don't want to render in the default style.

#### example
```js
function draw() {
    background(220);

    if (button(12,12,50,50)) console.log("Boop!");

    uiupd();
}
```

## vslider
The vertical slider is exactly what it sounds like.

vslider takes `(v, x, y, h, m, f, r, g)` as arguments.\
`v` is the previous value of the slider,\
`m` and `f` are the values the slider maps to.\
`r` tells the function that you don't want to render in the default style.\
`g` is the gridlock increment, if specified, when holding ctrl, `v` will snap to a grid.

#### example
```js
let vsldr = 0;
function draw() {
    background(220);
    vsldr = vslider(vsldr,10,10,50,0,20);

    uiupd();
}
```

## slider
The slider is a slider, similar in nature to the DOM slider.

slider takes `(v, x, y, w, m, f, r, g)` as arguments.\
`v` is the previous value of the slider,\
`m` and `f` are the values the slider maps to.\
`r` tells the function that you don't want to render in the default style.\
`g` is the gridlock increment, if specified, when holding ctrl, `v` will snap to a grid.

#### example
```js
let sldr;
function draw() {
    background(220);
    sldr = slider(sldr,10,10,50,0,20);

    uiupd();
}
```

## slider2d
The 2d slider is a slider that instead of one, has two dimensions.

this form of the slider returns `{x,y}`

slider2d takes `(v, x, y, w, h, mw, fw, mh, fh, r, g)` as arguments.\
`v` is the previous value of the slider,\
`mw, fw, mh, fh` are the values the slider maps to.\
`r` tells the function that you don't want to render in the default style.\
`g` is the gridlock increment, if specified, when holding ctrl, `v` will snap to a grid.

#### example
```js
let sldr2d = { x: 0, y: 0 };
function draw() {
    background(220);
    srtst2d = slider2d(srtst2d, 70, 120, 100, 100, 0, 20, 0, 22, false, 1);

    uiupd();
}
```

## draggable
a draggable element.

draggable returns `{x,y,drive}`\
`drive` is true if the draggable is being dragged

draggable takes `(v, w, h)` as arguments.\
`v` is the previous value of the draggable,\
`w, h` are the width and height of the draggable area

#### example
```js
let drag = { x: 0, y: 0 };
function draw() {
    background(220);
    drag = draggable(drag, 20, 20);
    rect(drag.x, drag.y, 20)

    uiupd();
}
```

## checkbox
The checkbox is a fancy button that acts like a check box.

checkbox takes `(v, x, y, w, h, r)` as arguments.\
`v` is the previus value of the box,\
`r` tells the function that you don't want to render in the default style.

checkbox returns a boolean.

#### example
```js
let box;
function draw() {
    background(220);
    box = vslider(box,10,10,50,0,20);

    uiupd();
}
```

## onelinetext
onelinetext is the equivelent of createInput, however onelinetext is easily styled unlike createInput.\
onelinetext unlike other i-am-ui features, takes its form as a class and not a function.\
It also uses a set list of keyboard charecters that can be typed, to change this list change the global `keys`

onelinetext takes the arguments `(init, x, y, s)` into its constructor.\
`init` is the inital value of the text box.\
`s` is the text size.

#### methods
`.position(x,y);   //-reposition the line`\
`.salad();         //-its a salad!`\
`.update();        //-update all logic`\
`.draw();          //-default renderer`


#### example
```js
let inp = new onelinetext("hi!",12,12);

function draw() {
    background(220);

    inp.update();
    inp.draw();

    uiupd();
}
```