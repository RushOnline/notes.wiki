~~~bash
sudo apt-get install libmysqlclient-dev libphonon-dev
cd ~/workspace/qt-everywhere-opensource-src-4.8.7
setarch i386 \
  ./configure \
    -prefix /opt/qt48 \
    -opensource \
    -nomake example \
    -nomake tests \
    -nomake demos \
    -fontconfig \
    -plugin-sql-mysql \
    -phonon \
    -phonon-backend \
    -confirm-license
~~~