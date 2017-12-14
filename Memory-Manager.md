The Memory Manager Library provides a handle based memory manager with backing store. It automatically searches for the best backing store device: RAM disk, then hard disk, then floppy disk.
# memmgr.plh
## The Memory Manager Values:
```
//
// Max size of a memory block
//
const MAX_MEMBLK_SIZE = $2000
```
## The Memory Manager API:
```
//
// Utility Functions
//
sweep()#0
brk(addr)
sbrk(size)
//
// Memory Handle Functions
//
hmemNew(size)
hmemLock(hmem)
hmemUnlock(hmem)#0
hmemRef(hmem)#0
hmemDel(hmem)#0
hmemFre(lptr)
```