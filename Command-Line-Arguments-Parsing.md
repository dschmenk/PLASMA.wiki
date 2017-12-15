The command line arguments can be parsed from the module. Note that the command line exists in the system input buffer. If you call gets() then you will overwrite the command line.  Accessed via:

**Compatibility:** `1, II, ///`

**Usage:** [`include "inc/args.plh"`](https://github.com/dschmenk/PLASMA/blob/master/src/inc/args.plh)

**Functions:**

```
argFirst()
argNext(str)
```

**Source Code:** [`args.pla`](https://github.com/dschmenk/PLASMA/blob/master/src/libsrc/args.pla)

**Sample Source:** [`fatget.pla`](https://github.com/dschmenk/PLASMA/blob/master/src/samplesrc/fatget.pla), [`fatget.pla`](https://github.com/dschmenk/PLASMA/blob/master/src/samplesrc/fatput.pla)