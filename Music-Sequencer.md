Music sequences can be translated from standard MIDI files into a format playable on the built-in speaker or MockingBoard if available. A background function can be called on a timely basis for simulated multi-tasking.

**Compatibility:** `II`

**Usage:** [`include "inc/sndseq.plh"`](https://github.com/dschmenk/PLASMA/blob/master/src/inc/sndseq.plh)

**Functions:**

```
spkrTone(pitch, duration)#0
spkrPWM(sample, speed, len)#0
musicPlay(track, rept)#0
musicStop#0
musicSequence(yield, backgroundProc)#0
musicGetKey(yield, backgroundProc)#1
```

**Source Code:** [`sndseq.pla`](https://github.com/dschmenk/PLASMA/blob/master/src/libsrc/apple/sndseq.pla)

**Sample Source:** [`playseq.pla`](https://github.com/dschmenk/PLASMA/blob/master/src/samplesrc/playseq.pla)