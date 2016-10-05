## Install vsftpd

~~~bash

apt install vsftpd db-util make

mkdir -p /etc/vsftpd/users

cat > /etc/vsftpd/Makefile <<EOF
passwd.db: passwd
        awk -F: '{print $1; print $2}' $< | db_load -T -t hash $@
EOF

cat > /etc/pam.d/vsftpd-vu <<EOF
auth       required    pam_userdb.so     db=/etc/vsftpd/passwd
account    required    pam_userdb.so     db=/etc/vsftpd/passwd
EOF

cat > /etc/vsftpd.conf << EOF
anonymous_enable=NO
local_enable=YES
write_enable=NO
anon_upload_enable=NO
anon_mkdir_write_enable=NO
anon_other_write_enable=NO
chroot_local_user=YES
guest_enable=YES
guest_username=ftp
listen=YES
pasv_min_port=30000
pasv_max_port=30999
user_config_dir=/etc/vsftpd/users
pam_service_name=vsftpd-vu
EOF

systemctl restart vsftpd
systemctl status vsftpd

~~~

## Manage users

~~~bash

# Create user
echo "LOGIN:PASSWORD" >> /etc/vsftpd/passwd

# Jail user (if you want)
cat > /etc/vsftpd/users/LOGIN <<EOF
local_root=/srv/ftp/users/LOGIN
allow_writeable_chroot=YES
EOF

make -C /etc/vsftpd

~~~
