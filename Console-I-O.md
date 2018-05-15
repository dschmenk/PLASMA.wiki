A basic library for interacting with the console. Beyond the put* and get* functions from the [System Library](https://github.com/dschmenk/PLASMA/wiki/System-Library), there are routines to clear the screen, position the cursor, even draw LoRes Graphics on II and /// machines.

**Compatibility:** `1*, II, ///`

\* Apple 1 doesn't support cursor addressing or lo-res graphics

**Usage:** [`include "inc/conio.plh"`](https://github.com/dschmenk/PLASMA/blob/master/src/inc/conio.plh)

**Values:**

```
const NORMAL   = $FF
const INVERSE  = $3F
const FLASH    = $7F
const ECHO_ON  = $80
const ECHO_OFF = $00
```

**API:**

```
conio:keypressed()
conio:getkey()
conio:echo(state)
conio:home()
conio:gotoxy(x, y)
conio:viewport(left, top, width, height)
conio:texttype(type)
conio:textmode(columns)
conio:grmode(mix)
conio:grcolor(color)
conio:grplot(x, y)
conio:tone(duration, freq)
conio:rnd()
```

**Source Code:** [`conio.pla`](https://github.com/dschmenk/PLASMA/blob/master/src/libsrc/apple/conio.pla)

**Sample Source:** [`rpncalc.pla`](https://github.com/dschmenk/PLASMA/blob/master/src/samplesrc/rpncalc.pla)