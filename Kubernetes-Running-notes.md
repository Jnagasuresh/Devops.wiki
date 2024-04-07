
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
 5) default name space will be created by default.


Note: kuberenetes objects are devided into namespace objects and Cluster level objects (PV's: Persistent volumes)
```
kubectl create ns <Namespace Name>
kubectl get ns
```

Kubernetes Objects: PODs, Namespace, Replication sets </br>
Kubernetes objects can be created in 2 ways </br>
  1) Imperative way (Eg: kubectl creat ns) </br>
  2) Declarative way (Eg: Yaml file) </br>

## POD

kubernetes doesn't deploy containers directly. </br>
POD is smallest object in the kubernetes </br>
POD can contain multiple multiple containers </br>
Best practice: it is good to have one pod will have one container only </br>
Kubernetes usually manage Pods not the container... </br>
A POD will have IP Address and container inside the POD will have port number </br>
POD -> Container -> Application -> Processor  </br>

