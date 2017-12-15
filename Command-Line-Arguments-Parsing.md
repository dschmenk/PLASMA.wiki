The command line arguments can be parsed from the module. Note that the command line exists in the system input buffer. If you call gets() then you will overwrite the command line.  Accessed via:

### [args.plh](https://github.com/dschmenk/PLASMA/blob/master/src/inc/args.plh)

**Usage:**

`include "inc/args.plh"`

**Functions:**
```
argFirst()
argNext(str)
```