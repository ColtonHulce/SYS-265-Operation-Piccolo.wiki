Docker01 is a Ubuntu Linux machine that houses a docker container. Docker01 uses DHCP to obtain its network information.

Information on how to install docker on Ubuntu can be found [here](https://docs.docker.com/engine/install/ubuntu/)

We installed portainer on docker01, to be able to remotely manage the containers using a friendly gui

`$ docker volume create portainer_data`

`$ docker run -d -p 8000:8000 -p 9000:9000 --name=portainer --restart=always -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer-ce`

We also installed a minecraft server, using this image

`docker run -e EULA=TRUE -d -p 25565:25565 --name mc itzg/minecraft-server`