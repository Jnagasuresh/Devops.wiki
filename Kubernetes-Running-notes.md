
Minikube
Various ways of creating cluster:
kubeadm -- To create cluster
Through binaries -> kubernetes the hard way
Managed k8s -> 3rd party like AKS, GKS or EKS...


```
kubectl get nodes
kubectl get nodes -o wide

```

Namespace (NS): </br>
 1) NS is Deviding cluster logically to deploy the kubernetes resources. </br>
 2) NS provide a way to keep kubernetes objects organized with in cluster </br>
 3) Resource quota allocated for each name space </br>
 4) one object is belongs to one name space only, it is not the case one object (pod) can be part of multiple name space </br>