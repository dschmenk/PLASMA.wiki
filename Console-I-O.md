A basic library for interacting with the console. Aside from the put* and get* from cmdsys, there are routines to clear the screen, position the cursor, even draw LoRes Graphics:

```
import conio
const NORMAL  = $FF
const INVERSE = $3F
const FLASH   = $7F
struc t_conio
    word keypressed
    word home
    word gotoxy
    word viewport
    word texttype
    word textmode
    word grmode
    word grcolor
    word grplot
end
word conio
end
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