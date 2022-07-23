### General Docker Usage

A well organized guide to popular docker commands can be found https://github.com/wsargent/docker-cheat-sheet . For convenience, below are some commands to get you started. Note: You may need to add sudo before each command

List which docker machines are available locally

```docker images```

List running containers

`docker ps`

List all containers

`docker ps -a`

Get container IP address

`docker inspect --format '{{ .NetworkSettings.IPAddress }}' <name>`


Get a copy of public docker

`docker pull <name>`


Keep a container running at startup

`docker run -itd <name>`

Shutdown container

`docker stop <name>`

Resume container

`docker start <name>`


Delete container

`docker rm <name>`


Shell into a running container with either of the following:

`docker exec -it <name> /bin/bash`
`docker attach <name>`


Mount a volume

It is possible to mount/map an additional volume or directory. This might be useful for say mounting a local R install directory for use on the docker. The path on the docker image that should be mapped to the additional volume is /usr/local/lib/R/host-site-library. The follow example would mount my locally installed packages to this docker directory. In turn, that path is automatically loaded in the R .libPaths on the docker image and all of my locally installed package would be available for use.

`sudo docker run -v /home/lori/R/x86_64-pc-linux-gnu-library/3.5-BioC-3.8:/usr/local/lib/R/host-site-library -it <name>  `

 

> With the docker system df command you would get a summary of your Docker usage including things like:
The total size of all images
The total size of all containers
The local volumes size
And the cache

```docker system df ```




Restart app 
```
killall Docker && open /Applications/Docker.app
#or 

osascript -e 'quit app "Docker"'
open -a Docker

```