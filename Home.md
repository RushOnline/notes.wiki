# My notes

* [Intel hex tp bin](ihex2bin)
* [AT-09 -> HM-10](dlfwhm10)
* [OpenSSL ASN.1 templates](asn1t)
* [FTDI](ftdi)
* [Jack-Audio](jack)
* [Arduino](arduino)
* [Arduino Shields](arduino-shields)
* [Tuxguitar jack1](tuxguitar-jack)
* [ISO/IEC 7816-4](iso-iec-7816-4)
* [Cross compiling OpenSSL for Windows with Ubuntu](openssl-for-windows)
* [GNOME3 Keyboard Layout War](gnome3-keyboard-layout)
* [Docker](docker)
* [uEye](ueye)
* [Build own Ubuntu repo](repo)
* [vsftpd](vsftpd)

Installing [Simulavr](http://www.nongnu.org/simulavr/download.html):

```bash
sudo apt-get install libiberty-dev binutils-dev
./configure --with-libiberty=/usr/lib/x86_64-linux-gnu
# vim systemclock.cpp
# 70gg
# change resize to this->resize
make
```

Done!