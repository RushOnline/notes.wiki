## Arduino Pro Mini

### UART autodetection

Clone this repo, install follow scripts in /usr/local/bin folder:

```bash
sudo install -m 0755 scripts/* /usr/local/bin
```

NOTE: check /usr/local/bin is in you PATH.

Now we can connect myAVR with Pro Mini to PC and check connectivity:

```bash
avrdude -carduino -b57600 -pm16

avrdude: AVR device initialized and ready to accept instructions

Reading | ################################################## | 100% 0.00s

avrdude: Device signature = 0x1e950f
avrdude: Expected signature for ATmega16 is 1E 94 03
         Double check chip, or use -F to override this check.

avrdude done.  Thank you.
```

### Pro Mini to myAVR(CP2104) wiring

| Pro Mini | CP2104 |
|----------|--------|
| GND      | GND    |
| RX       | TX     |
| TX       | RX     |
| 5V       | VCC    |
| DTR      | GRN    |

### Eclipse and Arduino

http://habrahabr.ru/post/111908/