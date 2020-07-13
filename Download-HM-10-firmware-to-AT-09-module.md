* First check your module based on **CC2541**

## Build CC-Loader (Only if you has Arduino board)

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
