The `inet:initIP()` must be called before any other functions can be called. The ethernet driver will be dynamically loaded at this time. Accessed via:

**Compatibility:** `II, ///`

**Usage:** [`include "inc/inet.plh"`](https://github.com/dschmenk/PLASMA/blob/master/src/inc/inet.plh)

**API:**
```
inet:initIP()
inet:serviceIP()
inet:openUDP(localport, callback, param)
inet:sendUDP(chan, ipdst, portdst, data, len)
inet:closeUDP(chan)
inet:listenTCP(lclport, callback, param)
inet:connectTCP(remip, remport, lclport, callback, param)
inet:sendTCP(chan, data, len)
inet:closeTCP(chan)
inet:resolveIP(namestr, ipaddr)
inet:setCallback(chan, callback)
inet:setParam(chan, param)
```

**Source Code:** [`inet.pla`](https://github.com/dschmenk/PLASMA/blob/master/src/libsrc/inet.pla), [`dhcp.pla`](https://github.com/dschmenk/PLASMA/blob/master/src/libsrc/dhcp.pla), [`uthernet2.pla`](https://github.com/dschmenk/PLASMA/blob/master/src/libsrc/uthernet2.pla), [`etherip.pla`](https://github.com/dschmenk/PLASMA/blob/master/src/libsrc/etherip.pla), [`uthernet.pla`](https://github.com/dschmenk/PLASMA/blob/master/src/libsrc/uthernet.pla)

**Sample Source:** [`httpd.pla`](https://github.com/dschmenk/PLASMA/blob/master/src/samplesrc/httpd.pla), [`chat.pla`](https://github.com/dschmenk/PLASMA/blob/master/src/samplesrc/fatreaddsk.pla)