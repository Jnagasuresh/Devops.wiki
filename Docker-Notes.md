
1) Contaiers are meant to run a specific task or a process, it is not to run another OS.
   Containers are a processes, container are a application
2) Containers are Ephirmal, not persistent
3) Containers will have Read only layers except top layer.
4) Docker images can be creted from docker container using commit command (in real time it is not suggestable)
   Docker images can be created using docker file (this is ideal case)
5) Image naming convention
   Registry/UserId (account)/Image Repository:tag
   for badged images, Registry is defaulted to docker.io
6) If we want to re-use the images, images has to push the registries.
     eg: Docker registry, azure container registry, Google container Registry, Amazon container registry, JFROG registry
    dcoker.io/accountid/repo.tag
    gcr.io/pid/repo:tag
    acr.io/username/repo:tag

7)
 ```
docker commit -> create a image from container
docker export -> creating a tarfile from container
docker import -> creating a image from tarfile
docker save -> creating a tarfile from image
docker load -> loading a image from tarfile

 ```

Note: in reality, most of the above commands will be helping developers to share containers internally

![docker important commands](https://github.com/Jnagasuresh/Devops/blob/main/docker.png)

***
```
docker image inspect httpd 
```

filter the atributes like below command
`docker image inspect httpd -f '{{.Config.ExposedPorts}}`

`docker ps -a`
#### above command will list all the containers which are running,stopped and exit state

***

#### To remove any container
```
docker rm <containerid>/<container_name>

Example:
```
docker rm nagsContainer
 ```

_Note: _Container can't be removed if it is running state
```
docker stop nagsContainer

docker rm nagsContainer -f

```
option -f stands for forced

-- To remove multiple container with single command
```
docker rm  containerid1 containerid2...
```

-- Docker will list the IDs of all containers on the Docker host, whether they are running or not, in a compact format, which can be useful for scripting or other automation tasks.
```
docker ps -aq
```

-- below commands remove all the containers with single command.
```
dcoker rm $(docker ps -aq) 
```

```
dcoker rm $(docker ps -aq) -f
```

***
To get information about an docker objects (container, images, network, volume)
```
docker container inspect <ContainerId>

docker image inspect <ImageId>/<ImageName>
```
***


```
docker container logs Containerid/Cid
```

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

### Docker Terminology

* Docker
* Container
* Image
* Dockerfile
* Containerization
* Registry
* Docker Engine
* Docker Daemon
* Docker Client
* Volume
* Network
* Compose
* Swarm
* Kubernetes

### Docker commands Terminology

* docker run: Command used to create and start a new container based on a specified image.

* docker build: Command used to build a Docker image from a Dockerfile.

* docker pull: Command used to download Docker images from a registry (e.g., Docker Hub) to the local machine.

* docker push: Command used to upload Docker images from the local machine to a registry (e.g., Docker Hub).

* docker ps: Command used to list all running containers.

* docker ps -a: Command used to list all containers, including stopped containers.

* docker exec: Command used to execute a command inside a running container.

* docker attach: Command used to attach the terminal to a running container's STDIN, STDOUT, and STDERR.

* docker stop: Command used to stop a running container.

* docker start: Command used to start a stopped container.

* docker restart: Command used to restart a running or stopped container.

* docker rm: Command used to remove one or more stopped containers.

* docker rmi: Command used to remove one or more Docker images.

* docker logs: Command used to view the logs of a running container.

* docker inspect: Command used to display detailed information about a Docker object (container, image, volume, network, etc.).

* docker-compose: Command used to define and run multi-container Docker applications using a YAML file (docker-compose.yml).

* docker network: Command used to manage Docker networks, including creating, listing, inspecting, and removing networks.

* docker volume: Command used to manage Docker volumes, including creating, listing, inspecting, and removing volumes.

* docker service: Command used to manage Docker services in a swarm mode cluster.

* docker swarm: Command used to manage Docker swarm mode, including initializing a swarm, joining nodes to a swarm, and deploying services.
---------------

To build an image from a Dockerfile, you typically use the docker build command. Here's how you can use it along with some commonly used options

Syntax
```
docker build [OPTIONS] PATH | URL | -
```

OPTIONS: This field allows you to specify various options to customize the build process. Some commonly used options include:

* -t, --tag list: Name and optionally a tag in the 'name:tag' format.
* --build-arg list: Set build-time variables.
-f, --file string: Name of the Dockerfile (Default is 'PATH/Dockerfile').
--target string: Set the target build stage to build.
--network string: Set the networking mode for the RUN instructions during build.
--no-cache: Do not use cache when building the image.
--pull: Always attempt to pull a newer version of the image.
--progress string: Set type of progress output (auto, plain, tty).
PATH | URL | -: This field specifies the location of the Dockerfile or a URL to a tarball containing a Dockerfile. It can also be a hyphen (-) to read the build context from standard input.


# Build an image from the Dockerfile in the current directory and tag it with 'myimage:latest'
```
docker build -t myimage:latest .
```
# Build an image from a Dockerfile located in a specific directory and tag it with 'myimage:v1.0'
```
docker build -t myimage:v1.0 /path/to/DockerfileDirectory
```

# Build an image from a Dockerfile located at a specific URL
```
docker build -t myimage:latest https://example.com/Dockerfile
```

# Build an image using a specific Dockerfile name and tag it with 'myimage:latest'
```
docker build -f Dockerfile.prod -t myimage:latest .
```

# Build an image with build-time arguments
```
docker build --build-arg VERSION=1.0 -t myimage:latest .
```

# Build an image without using cache
```
docker build --no-cache -t myimage:latest .
```

# Build an image and set the target build stage
```
docker build --target=production -t myimage:latest .
```
------
23rd Mar, 2024:

```
To communicate to container, they must be in same network
by default container1 in network1 can't communicate in c2 in network2.
Every continaer will be part of bridge network by default
pass the netwokr explicitly if container shuld part of specific network
by default 2 networks can't communicate each other
Explictly, 2 network's can be connected.
```

docker network ls

docker run -d httpd

docker container inspect 7ab55e0c2c4b | grep -i ip

Host port:

Container port: In what port is using by application in container. --usually this is configured by devops engineer

docker run -d --name httpconf  -p 81:80 httpd

-p represent hp:cp
-P represent continer port
Use -p when you want to explicitly specify port mappings between the host and the container.
Use -P when you want Docker to automatically publish all exposed ports from the container to random ports on the host.

> -p (lowercase):

> The -p option allows you to explicitly specify port mappings between the Docker host and the container.
> You use -p followed by <host-port>:<container-port> to map a specific port on the host to a port in the container.
> For example, -p 8080:80 maps port 8080 on the host to port 80 in the container.
> You can also specify a protocol (e.g., TCP or UDP) with -p (e.g., -p 8080:80/tcp).
> -P (uppercase):

> The -P option tells Docker to publish all exposed ports from the container to random ports on the host.
> Docker automatically selects a random available port on the host for each exposed port in the container.
> You don't need to specify any port mappings explicitly when using -P.
> For example, if your container exposes ports 80 and 443, using -P will map them to random ports on the host.


Note: in docker commands, last object either a image or process

docker network create nagsnetwork

Volumes:

* Bind mount  -> Mount flag  vs -v
* Temp FS
* Docker Volumes

/var/lib/docker is home directory

