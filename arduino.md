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

```bash
# Make arduino subfolder in the eclipse workspace
mkdir ~/workspace/arduino
cd ~/workspace/arduino

# Get first aid
git clone https://github.com/arduino/Arduino.git
git clone https://github.com/sudar/Arduino-Makefile

# Make project folder
mkdir Blink
cd Blink
```

Write basic make file:

```make
# Makefile for Arduino Pro Mini
export ARDUINO_DIR              = $(CURDIR)/../Arduino
export ARDUINO_PORT             = $(shell arduino-uart-dev)
export BOARD_TAG                = pro5v328
export ARDUINO_LIBS             = # Just list used libs here
export BOARDS_TXT               = $(ARDUINO_DIR)/hardware/arduino/boards.txt
export RESET_CMD                = stty -F $(ARDUINO_PORT) hupcl
export AVRDUDE                  = /usr/bin/avrdude
export MONITOR_BAUDRATE = 57600

include $(CURDIR)/../Arduino-Makefile/Arduino.mk
```

Copy Blink example to project folder:

```bash
cp ../Arduino/build/shared/examples/01.Basics/Blink/Blink.ino .
```

And run it in one command:

```bash
make upload 
```

If you want to run project with serial io, run:

```bash
make upload monitor
```

NOTE: to exit monitor press Ctrl+A, K, y, ENTER.