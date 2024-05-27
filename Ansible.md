

* Ansible imperative (adhoc) commands


```
ansible -i inv-m -b -m ping all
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


