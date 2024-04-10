
Master Slave:

1) Connect from master to slave
2) Jenkins Master -> Agent
3) Run job on agent


***

JenkinSlave configuration: centos </br>

sudo -i
yum update -y
yum install java-11-openjdk.i686

/var/lib/jenkins/  -- is home directory in master node

### Pipe line as a code: </br>
 it will ahve jenkinsfile in source code repository </br>
 jenkinsfiles  -> Free time job </br>
               -> Pipe line job (PLB) </br>
                          -> sandbox </br>
                          -> Scm </br>
                               -> Shared library </br>