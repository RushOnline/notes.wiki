* [Topic on arduino.cc](https://forum.arduino.cc/index.php?topic=393655.60)
* First check your module based on **CC2541**
* Solder DEBUG DATA, DEBUG CLOCK and VCC (ALERT: 3v3 !!!). If module powered with ZS-040 adapter power line, firmware download failed. But you can run cc-loader for Leonardo (set last arg to 1), press Ctrl+C, and run cc-loader for UNO (set last arg to 0).
* After firmware download LED will not blinking, but module detected with bluetooth as HMSoft.

## Build CC-Loader (Only if you has Arduino board)

**NB:** comment out `while(!Serial);` within `setup()` function.

```bash
git clone https://github.com/RedBearLab/CCLoader.git
cd CCLoader/SourceCode/Linux
cc -occ-loader main.c 
```



## Build cc-tools (Only if you has CC Debugger board)

Download [cc-tool](https://sourceforge.net/projects/cctool/).

```bash
# install build deps
apt-get install libboost-all-dev libusb-1.0-0-dev

tar xzvf cc-tool-0.26-src.tgz
cd cc-tool
rm m4/*
wget -Om4/boost.m4 https://raw.githubusercontent.com/tsuna/boost.m4/master/build-aux/boost.m4
autoreconf -fiv
./configure 
make
```
