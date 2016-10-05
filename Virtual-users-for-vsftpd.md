~~~bash

apt install vsftpd db-util make libpam-pwdfile

mkdir -p /etc/vsftpd

echo "login:password" > /etc/vsftpd/passwd

cat > /etc/vsftpd/Makefile <<EOF
passwd.db: passwd
        awk -F: '{print $1; print $2}' $< | db_load -T -t hash $@
EOF

make -C /etc/vsftpd

cat > /etc/pam.d/vsftpd-vu <<EOF
auth       required    pam_userdb.so     db=/etc/vsftpd/passwd
account    required    pam_userdb.so     db=/etc/vsftpd/passwd
EOF


~~~
