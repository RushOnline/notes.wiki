# Install Docker

~~~bash

# https://docs.docker.com/engine/installation/linux/ubuntulinux/
# 4. Add the new GPG key.
sudo apt-key adv --keyserver hkp://p80.pool.sks-keyservers.net:80 \
  --recv-keys 58118E89F3A912897C070ADBF76221572C52609D

echo "deb https://apt.dockerproject.org/repo ubuntu-xenial main" \
  | sudo tee /etc/apt/sources.list.d/docker.list

sudo apt update
sudo apt install docker-engine

# Install docker-compose
sudo wget -O/usr/local/bin/docker-compose \
  https://github.com/docker/compose/releases/download/1.8.0/docker-compose-`uname -s`-`uname -m`
sudo chmod +x /usr/local/bin/docker-compose

sudo gpasswd -a $USER docker 

# logout (close session) and login again, or use:
newgrp - docker

# check connection
docker version 

~~~
