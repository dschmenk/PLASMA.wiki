Useful functions to make drawing on the double color hi-res screen much easier.

**Compatibility:** `128K //e, //c`

***

### Drawing Primitives

Basic operations for drawing into screen and memory buffers

**Usage:** [`include "inc/dcgr.plh"`]()

**Values:**
```
const DST_SCREEN    = 0
const DST_MEMORY    = 1
const SCR_WIDTH7    = 20
const SCR_WIDTH     = 140
const SCR_HEIGHT    = 192
const OP_SRC        = 0
const OP_XOR        = 1
const OP_AND        = 2
const OP_OR         = 3
const CLR_BLACK     = 0
const CLR_MAGENTA   = 1
const CLR_DRKBLUE   = 2
const CLR_PURPLE    = 3
const CLR_DRKGREEN  = 4
const CLR_GREY1     = 5
const CLR_XPARENT   = 5
const CLR_MEDBLUE   = 6
const CLR_LTBLUE    = 7
const CLR_BROWN     = 8
const CLR_ORANGE    = 9
const CLR_GREY2     = 10
const CLR_PINK      = 11
const CLR_GREEN     = 12
const CLR_YELLOW    = 13
const CLR_AQUA      = 14
const CLR_WHITE     = 15
```

**Functions:**

```
dcgrColor(c)#0
dcgrPlot(x, y)#0
dcgrHLin(x1, x2, y)#0
dcgrVLin(y1, y2, x)#0
dcgrBitMap(x, y, bitw, bith, bitptr)#0
dcgrPixMap(x, y, pixw, pixh, pixptr)#0
dcgrRleMap(x, y, pixw, pixh, pixptr)#0
dcgrScrBl7(x7, y, w7, h)#0
dcgrMemBl7(x7, y, w7, h, memptr, memspan)#0
dcgrClearBl7(x7, y, w7, h)#0
dcgrTiles(x7, y8, strptr, strlen, tileset)#0
dcgrMemBl7Tile(x7, y, tileptr, memptr, memspan)#0
dcgrVLB#0
dcgrOp(op)#0
dcgrSurfScr(op)#0
dcgrSurfMem(op, memh, memptr, memspan)#0
dcgrMode(mode)#1
```

**Source Code:** [`dcgrlib.pla`](https://github.com/dschmenk/PLASMA/blob/master/src/libsrc/apple/dcgrlib.pla)

**Sample Source:** [`dcgrtest.pla`](https://github.com/dschmenk/PLASMA/blob/master/src/samplesrc/dcgrtest.pla)

***

### Utilities

Handy utilities for working with DCGR images

**Usage:** [`include "inc/dcgrutils.plh"`]()

**Values:**
```
const FONT_WIDE = 0
const FONT_THIN = 1
```

**Functions:**

```
dcgrAllocBl7Mem(w, h)#2
dcgrStr(x, y, strptr)#0
dcgrBoldStr(clr, x, y, strptr)#0
dcgrFont(font)#0
dcgrRect(x, y, w, h)#0
spriteRead(filestr)#5
spriteWrite(filestr, xorg, yorg, width, height, sprptr)#1
screenRead(filestr)#1
screenWrite(filestr)#1
```

**Source Code:** [`dcgrutils.pla`](https://github.com/dschmenk/PLASMA/blob/master/src/libsrc/apple/dcgrutils.pla)

**Sample Source:** [`dcgrtest.pla`](https://github.com/dschmenk/PLASMA/blob/master/src/samplesrc/dcgrtest.pla)