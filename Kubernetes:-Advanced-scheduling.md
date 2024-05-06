
* Node Name : Selection is based on Node Name
* Node Selector : Selectionis based on label matching


* if the nodeSelector is removed, it won't effect the existing pod
* A node selector is used, during the placement of the pod, not during the execution of the pod

when we remove the label of hte node and then if pod is terminated due to some reason, and when the new pod is getting created, will the be created or not??
     It will be in PENDING state


* kubectl label node worker-1 disktype=hdd
* kubectl get nodes --show-labels | grep -i disktype
* kubectl label node worker-1 disktype=ssd --overwirte

* Taints and Tolerations:


* kubectl label node worker-1 color=blue
* kubectl label node worker-2 color=green
* kubectl describe node worker-1 | grep -i taints*
* kubectl describe node worker-2 | grep -i taints*

* Taints are at node level
* Tolerations are at Pod Level

kubectl taint node worker-1 color=blue:NoSchedule
kubectl taint node worker-2 color=green:NoSchedule

