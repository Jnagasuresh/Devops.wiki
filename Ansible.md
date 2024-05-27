

* Ansible imperative (adhoc) commands


```
ansible -i inv-m -b -m ping all
```


```
ansible -i inv-m -b -m ping all -o
```

* -m indicates all the modules
* -i indicates all the inventory
* all indicates all the hosts in inventory

Ansible components:
* Inventory: List of nodes to which my ansible controller has to connect

* Module: smallest unit of automation in ansible. We specify our desird state in ansible using modules
* Task: task in ansible consists of Modules
* Play: Play will consists of multiple tasks
* Playbooks: it will containe one ore more that plays


![image](https://github.com/Jnagasuresh/Devops/assets/17843319/248384d0-da24-451f-89b1-20b027ddfb8b)

```
ansible all -m shell -a "date"
```

* Storage
```
ansible all -m shell -a "df -h"
```
* I want to install a package on certain vm

```
ansible 10.182.0.17 -b -m yum -a "name=tree"
ansible -i centosinv -m yum -a "name=tree"
```

* update hosts in ansible hosts
* sudo vim /etc/ansible/hosts

```
ansible -b -i centosinv 10.182.0.17 -m yum -a "name=httpd"
```
```
ansible -b -i centosinv 10.182.0.17 -m service -a "name=httpd state=started"
```

```
ansible -b -i centosinv 10.182.0.17 -m copy -a "src=siva.txt dest=/tmp/testing.txt"
```

to run the playbook, similar to below command is used

```
ansible-playbook -i inventory 1.yaml
```

```
anisble-playbook -i inv 1-ping.yaml --syntax-check
anisble-playbook -i inv 1-ping.yaml --check
```

* Passing parameters from command

```
ansible-playbook -i inv handlers.yaml --extra-vars courseName=k8s -e batchNumber=5
```

