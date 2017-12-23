[Fibers](https://en.wikipedia.org/wiki/Fiber_(computer_science)) are non-preemptive threads. They can be used for co-routines or event-driven applications.

**TODO: Finish header file implementation**

**Compatibility:** `1, II, ///`

**Usage:** [`include "inc/fiber.plh"`](https://github.com/dschmenk/PLASMA/blob/master/src/libsrc/fiber.pla)

**Functions:**

```
fbrInit(numPool)
fbrStop(fid)#0
fbrExit()#0
fbrStart(defaddr, param)
fbrYield()#0
fbrHalt()#0
fbrResume(fid)#0
```

**Source Code:** [`fiber.pla`](https://github.com/dschmenk/PLASMA/blob/master/src/libsrc/fiber.pla)

**Sample Source:** [`fiber.pla`](https://github.com/dschmenk/PLASMA/blob/master/src/libsrc/fiber.pla)
