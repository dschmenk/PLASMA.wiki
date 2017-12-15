A basic library for interacting with the console. Aside from the put* and get* from cmdsys, there are routines to clear the screen, position the cursor, even draw LoRes Graphics.
Accessed via:

### [conio.plh](https://github.com/dschmenk/PLASMA/blob/master/src/inc/conio.plh)

Usage:

`include "inc/conio.plh"`

## The Console I/O Values:
```
const NORMAL  = $FF
const INVERSE = $3F
const FLASH   = $7F
```
## The Console I/O API:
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