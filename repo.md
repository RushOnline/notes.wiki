# Install Docker

~~~bash

# https://docs.docker.com/engine/installation/linux/ubuntulinux/
# 4. Add the new GPG key.
apt-key adv --keyserver hkp://p80.pool.sks-keyservers.net:80 \
  --recv-keys 58118E89F3A912897C070ADBF76221572C52609D

echo "deb https://apt.dockerproject.org/repo ubuntu-xenial main" \
  > /etc/apt/sources.list.d/docker.list

apt update
apt install docker-engine

~~~
