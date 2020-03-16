# How to install Docker on Redhat 7
* `sudo yum install -y yum-utils device-mapper-persistent-data lvm2`
* `sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo`
* `sudo yum install docker-ce`
* `sudo systemctl enable --now docker`
* OR
* `wget -qO- https://get.docker.com |sh`
# Working with Docker!
* to run docker using example user do the following: `sudo usermod -a -G docker example && newgrp docker`
* to check docker installation do the following: `docker version`
* to run hello world container do the following: `sudo docker run hello-world`
* to list docker images: `sudo docker images`
* to pull docker image: `sudo docker pull ubuntu:16.04`
* to show image hash ID: `sudo docker images --no-trunc`
# Search for images and tags
* to search for images in docker hub : `docker search ubuntu`
* to list all tags for specific image you need to do the following:
 1. install jq(light weight JSON processor)
* ` sudo yum -y install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm `
* ` sudo yum install jq -y `
* ` jq -Version `
 2. Run script to List all Tags
`i=0 ; while [ $? == 0 ]; do     i=$((i+1));    curl https://registry.hub.docker.com/v2/repositories/library/debian/tags/?page=$i 2>/dev/null|jq '."results"[]["name"]';  done`
# How to build a new image/container
1. create a new file called `vim Dockerfile` \
2. add the below instructions to the file
* `FROM ubuntu:18:04` <- tell what is the source image 
* `LABEL maintainer asalameh82@gmail.com` <- tell who is the support
* `RUN apt-get update && apt-get -y upgrade` <- to update the image to the latest
* `RUN apt-get -y install python3` <- to install python \
\
3.`docker build dockerfile` <- to build the image


