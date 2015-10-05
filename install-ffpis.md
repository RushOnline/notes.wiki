~~~bash
cvs -d:pserver:anonymous@ffpis.cvs.sourceforge.net:/cvsroot/ffpis login 
cvs -z3 -d:pserver:anonymous@ffpis.cvs.sourceforge.net:/cvsroot/ffpis co -P ffpis_an2k ffpis_img ffpis_math ffpis_util jpegb rboot utah_raster

sudo apt-get install libjpeg62-dev

cd ffpis_util
./configure CFLAGS="-DDEBUG -g3 -ggdb -gdwarf-4 -O0 -fno-inline" && sudo checkinstall --pkgname ffpis-util --pkgversion 0.0.2 --pkgrelease 1 
cd ..

cd ffpis_img
#ln -snf ../../jpegb/src/jinclude.h src/jinclude.h
# DEBUG FLAGS: CFLAGS="-DDEBUG -g3 -ggdb -gdwarf-4 -O0 -fno-inline"
./configure --prefix=/usr JPEGB_CFLAGS="-I." JPEGB_LIBS="-ljpeg"
make
sudo checkinstall
~~~
