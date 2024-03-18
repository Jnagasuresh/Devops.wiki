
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

Copy file from local machine to contaner
* `docker cp nags.txt 326d4760025e:/`
* `docker cp /path/to/local/file.txt CONTAINER_ID:/path/in/container/file.txt`


Copy file from  contaner to local machine
* `docker cp  326d4760025e:/nags.txt .`
* `docker cp CONTAINER_ID:/path/in/container/file.txt /path/to/local/file.txt`

Note: for example, user logged in to continer, it is not possible to copy if he/she wants to copy file from container to host machine, bcz, inside container there is no docker installed
***
### There are 2 ways to connect a running container
1. attach  --attach only works when we are starting the container in -it command
1. exec

docker run -it --name c1 ubuntu
docker run -d --name c2 httpd

docker attach c1
docker exec -it c2 /bin/bash

In Docker, both the docker attach and docker exec commands allow you to interact with a running container. However, they have different functionalities and use cases:

### docker attach:

* This command attaches your terminal's standard input, output, and error (STDIN, STDOUT, STDERR) to a running container.
* It connects your terminal directly to the main process running inside the container, typically the process that was started when the container was launched.
* It does not start a new shell session inside the container; instead, it connects to the existing process running in the container.
* When you detach from the container (e.g., by pressing Ctrl + P followed by Ctrl + Q), the container continues to run in the background.
* You cannot execute additional commands inside the container using docker attach.

### docker exec:

* This command allows you to execute a command inside a running container without attaching to its main process.
* It starts a new process inside the container and provides you with its output in your terminal.
* It does not interfere with the main process running inside the container; it runs concurrently.
* You can specify the shell to use for executing the command (e.g., /bin/bash), which gives you an interactive shell session inside the container.
* It's useful for running one-off commands, troubleshooting, debugging, or executing scripts inside a running container without interrupting its main process.
* When the command executed with docker exec finishes, the container continues to run as before.
* In summary, docker attach attaches your terminal to the main process of a running container, while docker exec executes a command inside the container without attaching to its main process. Use docker attach when you want to interact directly with the main process of the container, and use docker exec when you need to run commands inside the container without affecting its main process.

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


