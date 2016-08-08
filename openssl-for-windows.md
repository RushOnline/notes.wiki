# OpenSSL

We are in ~/workspace/openssl-1.0.2d

```bash
./Configure -v \
  --prefix=/usr/i686-w64-mingw32 \
  no-idea no-mdc2 no-rc5 \
  shared \
  mingw \
  --cross-compile-prefix=i686-w64-mingw32-

sed -i 's/O3/O0 -g3 -ggdb -gdwarf-4 -fno-inline/g' Makefile

make depend
make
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

```
rush@cassiopea:~/workspace/openssl$ ./Configure -g3 -O0 --no-inline threads shared zlib-dynamic debug-linux-x86_64 && make depend && make
```

# zlib

```
# win32/Makefile.gcc
-PREFIX =
+PREFIX = i686-w64-mingw32-

mkdir -p /tmp/zlib
make -f win32/Makefile.gcc INCLUDE_PATH=/include LIBRARY_PATH=/lib BINARY_PATH=/bin SHARED_MODE=1 DESTDIR=/tmp/zlib install
```
