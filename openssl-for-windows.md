# common

```bash
export WINROOT=/srv/win32
sudo mkdir -p $WINROOT
sudo chown rush:rush $WINROOT
```

# zlib

```
# edit win32/Makefile.gcc
-PREFIX =
+PREFIX = i686-w64-mingw32-

make -f win32/Makefile.gcc INCLUDE_PATH=/include LIBRARY_PATH=/lib BINARY_PATH=/bin SHARED_MODE=1 DESTDIR=$WINROOT install
```

# openssl

```
./Configure -v -I$WINROOT/include -L$WINROOT/lib -static-libgcc no-idea no-mdc2 no-rc5 shared zlib-dynamic mingw --prefix=$WINROOT --cross-compile-prefix=i686-w64-mingw32-
# sed -i 's/O3/O0 -g3 -ggdb -gdwarf-4 -fno-inline/g' Makefile
make depend all install

install -m 0664 ms/applink.c $WINROOT/include/openssl/
```

Required DLLs can be found at:

```bash
/usr/i686-w64-mingw32/lib
/usr/lib/gcc/i686-w64-mingw32/4.8
```

# autotools

```bash
./configure --host=i686-w64-mingw32 --prefix=/usr/i686-w64-mingw32
```

# stunnel

```
sudo mkdir -p /opt/openssl-mingw
sudo chown rush:rush /opt/openssl-mingw
cd /opt/openssl-mingw
ln -s /srv/gis/include include
ln -s /srv/gis/lib lib
./configure --host=i686-w64-mingw32 --prefix=/usr/i686-w64-mingw32 --with-ssl=$WINROOT
cd src
make mingw
install -m 0644 /usr/lib/gcc/i686-w64-mingw32/4.8/libssp-0.dll $WINROOT/bin
install -m 0644 ../bin/mingw/stunnel.exe $WINROOT/bin
install -m 0644 ../bin/mingw/sstunnel.exe $WINROOT/bin

Ищет движок ГОСТа в e:\workspace\stunnel-5.35\bin\mingw\engines\gost.dll !!!
```
