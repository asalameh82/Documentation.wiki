# How to install Docker on Redhat 7
* `sudo yum install -y yum-utils device-mapper-persistent-data lvm2`
* `sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo`
* `sudo yum install docker-ce`
* `sudo systemctl enable --now docker`
* OR
* `wget -qO- https://get.docker.com |sh`
# Working with Docker!
* to run docker using example user do the following: `sudo usermod -a -G docker example`
* to check docker installation do the following: `docker version`
* to run hello world container do the following: `sudo docker run hello-world`

