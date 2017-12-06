A basic library for interacting with the console. Aside from the put* and get* from cmdsys, there are routines to clear the screen, position the cursor, even draw LoRes Graphics:

```
const NORMAL  = $FF
const INVERSE = $3F
const FLASH   = $7F
```
## The API:
```
conio:keypressed()
conio:home()
conio:gotoxy(x, y)
conio:viewport(left, top, width, height)
conio:texttype(type)
conio:textmode(columns)
conio:grmode(mix)
conio:grcolor(color)
conio:grplot(x, y)
```