Based on the Ubuntu:
1. Upgrade Ubuntu.
sudo apt-get update
2. Download deb package from docker host.
3.sudo dpkg -i /path to package.deb
4. verify the docker ce correctly by running the hello-world image.
sudo docker run hello-world
