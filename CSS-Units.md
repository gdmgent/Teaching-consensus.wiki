# Typography
## Typography: Font-size 
[:speech_balloon: discussion](https://github.com/gdmgent/Teaching-consensus/issues/1) As a general rule, we should give the user as much control as possible, and we should never disable or block their settings from working. For this reason, it's very important to use a relative unit like rem for typography.

:red_circle: Don't use pixels
```css
.selector {
  font-size: 32px;
}
```

:green_heart: Do use a relative unit
```css
.selector {
  font-size: 2rem;
}
```