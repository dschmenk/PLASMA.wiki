PLASMA is designed to run on the Apple I, Apple ///, and all versions of the Apple ][ from the original up to the IIGS. As such, it is already portable enough to target the hardware variability amongst all these systems, plus offer basic VM functionality and a PLASMA cross-compiler running on modern Unix-like systems. Obviously, some PLASMA programmers may desire using the language and toolchain on one of the many other Retrocomputer systems powered by the 6502 microprocessor - such as Commodore's and Atari's 8-bit line, BBC micro, or even the NES and SNES. Additionally, programmers may also want to use PLASMA on seriously constrained 8-bit systems that are not powered by a 6502 family microprocessor, such as Z80 systems or even AVR microcontrollers. This guide aspires to describe the necessary steps and desired approach for such porting efforts.

## Minimum requirements for any porting effort


## Porting to other 6502-based retro systems

### BBC micro Port (WIP)


## Porting to other 8-bit microprocessor systems

## Porting to 16-bit microprocessor systems

There is a somewhat raw implementation of the PLASMA VM for the homebrew 16-bit OPC6 CPU discussed here: http://anycpu.org/forum/viewtopic.php?f=3&t=426 This implementation doesn't have the latest VM opcode changes, so you must use a version of the PLASMA compiler from the same time as the thread posts.


## Potential for incorporating ports in mainline PLASMA project


