~~~bash
yum install gstreamer-plugins-base-devel mysql-devel

./configure -prefix /opt/qt48 -release -opensource -shared -nomake tests -nomake demos  -fontconfig -plugin-sql-mysql -phonon -phonon-backend -confirm-license
~~~