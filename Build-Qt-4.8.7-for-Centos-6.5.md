~~~bash

# NB: libstdc++.so.6 v16
# NB: checkinstall

# Add Devtoolset-2 repo
curl http://linuxsoft.cern.ch/cern/devtoolset/slc6-devtoolset.repo > /etc/yum.repos.d/slc6-devtoolset.repo
curl https://gist.githubusercontent.com/RushOnline/c6df6937fd5331d7f584/raw/bc305130791bbb61d8b1dfcb0e7fbaa04a5fa43f/RPM-GPG-KEY-cern > /etc/pki/rpm-gpg/RPM-GPG-KEY-cern

# Skip (this will install PUIAS repo and strange Qt4.8.6)
yum install -y --nogpgcheck  http://mirror.yandex.ru/fedora/russianfedora/russianfedora/free/el/releases/6/Everything/i386/os/puias-release-6-2.R.noarch.rpm
yum install -y qt48-devel

yum install -y devtoolset-2-binutils devtoolset-2-gcc devtoolset-2-gcc-c++ zlib-devel libusb1-devel gstreamer-plugins-base-devel mysql-devel

./configure -prefix /opt/qt48 -release -opensource -shared -nomake tests -nomake demos  -fontconfig -plugin-sql-mysql -phonon -phonon-backend -confirm-license
~~~
