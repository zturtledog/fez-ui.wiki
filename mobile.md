## mobile
i-am-ui-new is mobile compatable with exeption of onelinetext _(i can't get the keyboard to popup)_

in order to i-am-ui on mobile you may need to change some things:

### html
you need to add this meta tag under head tag.
```html
<meta name="viewport "content="width=device-width, initial-scale=1.0, zoom-factor=1.0, maximum-scale=1.0, user-scalable=no, user-zoom=no"/>
```

### css
```css
html, body {
  margin: 0;
  padding: 0;
  
  /* this is the new stuff */
  user-select: none;
  touch-action: none;
  -webkit-user-select: none;
}
```

### js
doing the above will disabe the normal mouse behavior, so we must re-add it like this:
```js
document.addEventListener("touchmove",(e) => {},
  { passive: false }
);
```