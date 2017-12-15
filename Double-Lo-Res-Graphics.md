Useful functions to make drawing on the double lo-res screen much easier. Accessed via:

**TODO: Finish gdr.plh**

**Compatibility:** `128K //e, //c`

**Usage:** [`include "inc/dgr.plh"`]()

**Values:**

```
word[] dgrbuff
```

**Functions:**

```
dgrPlot(buff, x, y)#0
dgrHLin(buff, x1, x2, y)#0
dgrVLin(buff, x, y1, y2)#0
dgrBLT(buff, x, y, width, height, src)#0
dgrTile(buff, x, y, src)#0
dgrTileStr(buff, x, y, tilestr, strlen, tilebuff)#0
dgrFill(buff, x, y, tile)#0
dgrMode#1
txtMode#0
dgrShow(page)#1
dgrColor(clr)#0
dgrLine(buff, x1, y1, x2, y2)#0
dgrClear(buff, clr)#0
```

**Source Code:** [`dgr.pla`](https://github.com/dschmenk/PLASMA/blob/master/src/libsrc/dgr.pla)

**Sample Source:** [`dgrtest.pla`](https://github.com/dschmenk/PLASMA/blob/master/src/samplesrc/dgrtest.pla)