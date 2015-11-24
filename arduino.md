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
export BOARD_TAG                = pro
export BOARD_SUB                = 16MHzatmega328 # 8MHzatmega328

export ARDUINO_DIR              = $(CURDIR)/../Arduino
export ARDMK_DIR                = $(CURDIR)/../Arduino-Makefile
export ARDUINO_VAR_PATH         = $(ARDUINO_DIR)/hardware/arduino/avr/variants
export ARDUINO_CORE_PATH        = $(ARDUINO_DIR)/hardware/arduino/avr/cores/arduino
export ARDUINO_PORT             = $(shell arduino-uart-dev)
export ARDUINO_LIBS             = # Timer
export BOARDS_TXT               = $(ARDUINO_DIR)/hardware/arduino/avr/boards.txt
export RESET_CMD                = stty -F $(ARDUINO_PORT) hupcl
export AVRDUDE                  = /usr/bin/avrdude
export MONITOR_BAUDRATE = 57600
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