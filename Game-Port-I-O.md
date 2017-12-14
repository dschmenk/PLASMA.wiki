The game port libraries are used when connecting an Arduino to the game port connector with this setup:

[schmenk.is-a-geek.com](http://schmenk.is-a-geek.com/wordpress/?p=233)

[Arduino Apple Slave](https://github.com/dschmenk/Arduino/tree/master/AppleSlave)

The connection is made by bit-banging an SPI like protocol between the Apple II and Arduino.
The SPI protocol as managed through the SPI Low Level interface:
# spiport.plh
## The Low-Level SPI Values:
```
const SPI_SLAVE_READY = '@'
const SPI_SLAVE_ERROR = '!'
const SPI_SLAVE_BUSY  = $FF
```
## The Low-Level SPI API:
```
spiXferByte(outbyte)
spiSend(data)
spiRecv()
spiWriteBuf(buf, len)
spiReadBuf(buf, len)
spiDelay(time)
spiReady()
```
A wiring style library allows for controlling the I/O pins on the Arduino:
# wireio.plh
## The Wiring Values:
```
//
// Wiring constants for Arduino
//
const PINHIGH   = 1
const PINLOW    = 0
const PINOUTPUT = 1
const PININPUT  = 0
const PINPULLUP = 2
//
// SPI commands to Wiring functions on Arduino
//
const CMDPINMODE  = 3
const CMDDIGREAD  = 4
const CMDDIGWRITE = 5
const CMDANAREAD  = 6
const CMDANAWRITE = 7
//
// SPI commands to serial functions on Arduino
//
const CMDSERMODE  = 8
const CMDSERAVAIL = 9
const CMDSERREAD  = 10
const CMDSERWRITE = 11
```
If the Arduino has an SD card shield attached, the FAT file system can be accessed from the Apple II through the SD Fat Library:
# sdfat.plh
## The SD Fat Values:
```
//
// Open flags
//
const O_READ   = $01
const O_WRITE  = $02
const O_APPEND = $04
const O_SYNC   = $08
const O_TRUNC  = $10
const O_AT_END = $20
const O_CREAT  = $40
const O_EXCL   = $80
const MAX_FAT_BUF_SIZE = 512
```
## The SD Fat API:
```
sdFAT:dirGet
sdFAT:dirSet
sdFAT:dirNew
sdFAT:dirRemove
sdFAT:fileRename
sdFAT:fileRemove
sdFAT:fileExists
sdFAT:fileOpenFirst
sdFAT:fileOpenNext
sdFAT:fileOpen
sdFAT:fileClose
sdFAT:fileRead
sdFAT:fileWrite
sdFAT:fileSync
sdFAT:fileRewind
sdFAT:fileSeek
sdFAT:fileSeekOffset
sdFAT:filePos
sdFAT:fileSize
sdFAT:fileTruncate
sdFAT:fileIsDir
sdFAT:fileIsFile
```
