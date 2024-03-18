
1) Contaiers are meant to run a specific task or a process, it is not to run another OS.
   Containers are a process, container are a application
2)
`docker ps -a`
#### above command will list all the containers which are running,stopped and exit state

***

#### To remove any container
docker rm <containerid>/<container_name>

`docker rm nagsContainer`

Container can't be removed if it is running state

`docker stop nagsContainer`

`docker rm nagsContainer -f`

-f stands for foreced

-- To remove multiple container with single command
`docker rm  containerid1 containerid2...`

-- Docker will list the IDs of all containers on the Docker host, whether they are running or not, in a compact format, which can be useful for scripting or other automation tasks.
`docker ps -aq`

-- below commands remove all the containers with single command.
`dcoker rm $(docker ps -aq) `

`dcoker rm $(docker ps -aq) -f`

***
To get information about an docker objects (container, images, network, volume)
`docker container inspect <ContainerId>`

`docker image inspect <ImageId>/<ImageName>`
***

`docker container logs Containerid/Cid`

***
docker run -d httpd
or
docker container run -d httpd
or
docker container run -d -name  nagshttpd httpd
or
docker container run -it --name ub1 ubuntu
or
docker container run -dit ubuntu
#### -dit is combination of detach and interactive mode

docker run -it alpine
----------
Container runs in background
-d for detached mode
if we don't state about -d, it will be executed in fore-ground, if we mentions about -d, container will run in background
-----------
docker container run -d -name nagshttpd httpd
docker container run -it --name ub1 ubuntu
-it represents Interactive mode, it will be inside -the container
-----------
Exit in container will, stop the container and navigate back to host machine
ctrl+p+q command will make container in running state and navigate back to host machine
***
## Logs
View logs of a specific container:
`docker logs my_container`

Follow logs of a container in real-time:
`docker logs -f my_container`

Show last 100 lines of logs from a container:
`docker logs --tail 100 my_container`

View logs with timestamps:
`docker logs --timestamps my_container`

View logs since a specific timestamp:
`
docker logs --since "2022-01-01T00:00:00" my_container
`


