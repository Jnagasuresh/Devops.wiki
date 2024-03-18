
1) Contaiers are meant to run a specific task or a process, it is not to run another OS.
   Containers are a process, container are a application
2)

docker run -d httpd
or
docker container run -d httpd
or
docker container run -d -name  nagshttpd httpd
or
docker container run -it --name ub1 ubuntu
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