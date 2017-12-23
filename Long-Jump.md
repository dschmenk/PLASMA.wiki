setjmp/longjmp are used like the C functions of the same name. 

**Compatibility:** `1, II, ///`

**Usage:** [`include "inc/longjmp.plh"`](https://github.com/dschmenk/PLASMA/blob/master/src/inc/longjmp.plh)

**Functions:**

```
setjmp(env)
longjmp(env, retval)
```

**Source Code:** [`longjmp.pla`](https://github.com/dschmenk/PLASMA/blob/master/src/inc/longjmp.plh)

**Sample Source:** [`plasm.pla`](https://github.com/dschmenk/PLASMA/blob/master/src/toolsrc/plasm.pla)