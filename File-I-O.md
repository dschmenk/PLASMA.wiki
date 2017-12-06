A library to interface to either SOS on the Apple /// or ProDOS on the Apple II:
```
import fileio
    //
    // Useful ProDOS values
    //
    // MACHID is defined in cmdsys.plh
    // Which slot has a ROM
    const SLTBYT = $BF99
    // Prefix active
    const PFIXPTR = $BF9A
    // Memory alocate bitmap
    const MEMTABL = $BF58
    //
    // SOS/ProDOS error codes
    //
    const FILE_ERR_OK            = $00
    const FILE_ERR_BAD_CALL_NUM  = $01
    const FILE_ERR_BAD_PARAM_CNT = $04
    const FILE_ERR_INT_TBL_FULL  = $25
    const FILE_ERR_IO            = $27
    //
    // File info struc
    struc t_fileinfo
        byte file_access
        byte file_type
        word aux_type
        byte storage_type
        word blocks_used
        word mod_date
        word mod_time
        word create_date
        word create_time
    end
    //
    // File functions
    //
    struc t_fileio
        word getpfx
        word setpfx
        word getfileinfo
        word open
        word close
        word read
        word write
        word create
        word destroy
        word newline
        word readblock
        word writeblock
    end
    word fileio
    //
    // Globally accessible error code
    //
    byte perr
end
```
## The API:
```
fileio:getpfx(path)
fileio:setpfx(path)
fileio:getfileinfo(path, fileinfo)
fileio:open(path)
fileio:close(refnum)
fileio:read(refnum, buf, len)
fileio:write(refnum, buf, len)
fileio:create(path, type, aux)
fileio:destroy(path)
fileio:newline(refnum, emask, nlchar)
fileio:readblock(unit, buf, block)
fileio:writeblock(unit, buf, block)
```