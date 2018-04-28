Based on the Ubuntu:
1. Upgrade Ubuntu.
sudo apt-get update
2. Download deb package from docker host.
3.sudo dpkg -i /path to package.deb
4. verify the docker ce correctly by running the hello-world image.
sudo docker run hello-world

Run Hello-World:
docker run ubuntu:16.04 /bin/ehco "hello world"
docker: execute binary file 
run: command, composite with previous docker to run a container.
ubuntu:16.04 : assigned image, if it doesn't exist on local, it will pull image from remote repository.
/bin/ehco "hello world": Executed command.

Start Docker:
docker run -d ubuntu:16.04 /bin/sh -c "while true; do echo hello world; sleep 1; done"
Check container if it is running:
docker ps
Check output of the container:
docker logs (container id | container name)
Stop container:
docker stop (container id | container name)
