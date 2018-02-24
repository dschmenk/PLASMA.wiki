Read both axes of the joystick and simultaneously buzz the speaker. This runs in constant time, avoiding the crosstalk from the built-in paddle routines. And you can make different tones while doing so. It returns the x and y positions and two button states.

**Compatibility:** `II`

**Usage:** [`include "inc/joybuzz.plh"`](https://github.com/dschmenk/PLASMA/blob/master/src/inc/joybuzz.plh)

**Values:**
```
const MAX_JOY = 79 // Maximum axis value
```

**Function:**
```
joypos(buzz)#4
```

**Source Code:** [`joybuzz.pla`](https://github.com/dschmenk/PLASMA/blob/master/src/libsrc/apple/joybuzz.pla)