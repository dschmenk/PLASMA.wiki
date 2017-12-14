The baseline CMD system library.
## Command System Library:
```    const MACHID_CLOCK = $01
    const MACHID_80COL = $02
    const MACHID_MEM   = $03
    const MACHID_48K   = $10
    const MACHID_64K   = $20
    const MACHID_128K  = $30
    const MACHID_MODEL = $C8
    const MACHID_II    = $00
    const MACHID_IIPLUS= $40
    const MACHID_IIE   = $80
    const MACHID_III   = $C0
    const MACHID_IIC   = $88
    const MACHID_I     = $08
    byte MACHID
    //
    // System flags: memory allocator screen holes.
    //
    const restxt1     = $0001
    const restxt2     = $0002
    const resxtxt1    = $0004
    const resxtxt2    = $0008
    const reshgr1     = $0010
    const reshgr2     = $0020
    const resxhgr1    = $0040
    const resxhgr2    = $0080
    //
    // Module don't free memory
    //
    const modkeep     = $2000
    const modinitkeep = $4000
    //
    // System vars
    //
    word sysvars
```
### The exported API:
```
def putc(c)#0
def putln()#0
def puts(s)#0
def puti(i)#0
def getc()#1
def gets(p)#1
def toupper(c)#1
def call(addr,areg,xreg,yreg,status)#1
def syscall(cmd,params)#1
def heapmark()#1
def heapallocalign(size, pow2, freeaddr)
def heapalloc(size)#1
def heaprelease(newheap)#1
def heapavail()#1
def memset(addr,value,size)#0
def memcpy(dst,src,size)#0
def isugt(a,b)#1
def isuge(a,b)#1
def isult(a,b)#1
def isule(a,b)#1
def modload(mod)#1
def modexec(modfile)#1
def modaddr(str)#1