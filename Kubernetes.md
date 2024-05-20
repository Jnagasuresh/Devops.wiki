# Kubernetes highlevel flow:

1. Manifest file -> Kubectl
1. Kubectl -> API Server
1. ApiServer -> ETCD database
1. ETCD database -> API Server
1. API Server -> Schedular
1. Schedular -> Alogrithms to find the right nodes
1. Schedular -> API Server
1. ApiServer -> Kubelet
1. Kubelet -> CRT (Container Runtime, docker, podman, rkt...)
1. Docker run
1. Kublet will create POD
1. Kubelet -> API Server
1. Api Server -> ETCD

## Cluster install:
gcloud compute instances create master worker-1 worker-2 --create-disk=auto-delete=yes,boot=yes,image=projects/ubuntu-os-cloud/global/images/ubuntu-1804-bionic-v20211115 --zone us-central1-a --machine-type=e2-medium


***
kubelet, kubectl and kubeadm are installed in both master and worker nodes

## Install Cluster

Install below script in all the nodes (Both Master and Nodes)

# Docker Installation Guide
This guide provides step-by-step instructions for setting up the Docker repository and installing Docker Engine on Ubuntu.
# Install Docker on all nodes

[Installing Docker on ubuntu](https://docs.docker.com/engine/install/ubuntu/)
```bash
# Set up the repository
sudo apt-get update
sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg \
    lsb-release -y


# Add Docker’s official GPG key:
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

# Use the following command to set up the repository:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Install Docker Engine
sudo apt-get update


# To install the latest version, run:
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-compose-plugin -y


# To install specific version , do refer documentation

sudo apt-mark hold docker-ce
sudo usermod -aG docker username
sudo docker version
rm /etc/containerd/config.toml
systemctl restart containerd

```


below lines help to work on in unbuntu command prompt
```
vi d.sh
```
copy above sript and execute below commands at command prompt

```
chmod +x d.sh
./d.sh
```



# Kubernetes Installation Guide (`Both master and worker`)

This guide provides step-by-step instructions for installing Kubernetes on Ubuntu.

## Step 1: Install Prerequisites

```bash
# First, install necessary packages for apt repository management:
sudo apt-get install -y apt-transport-https ca-certificates curl gnupg
```

## Step 2: Add Kubernetes Repository Key
```bash
# Add the Kubernetes repository key to securely authenticate packages:
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.28/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
```
## Step 3: Add Kubernetes Repository
```bash
# Add the Kubernetes repository to your system's list of package sources:
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.28/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list
```
## Step 4: Update Package Lists
```bash
# Update the package lists to fetch information about the latest versions of packages available:
sudo apt-get update
```

## Step 5: Install Kubernetes Components
```bash
# Install Kubernetes components including kubelet, kubeadm, and kubectl:
sudo apt-get install -y kubelet kubeadm kubectl
```
## Step 6: Hold Kubernetes Packages
```bash
# To prevent accidental upgrades of Kubernetes packages, hold them at their current version:
sudo apt-mark hold kubelet kubeadm kubectl
```
Congratulations! 🎉 You have successfully completed the installation of Kubernetes on your Ubuntu system. Now you're ready to dive into the exciting world of container orchestration!


-------------------

# On the Kube master server (` Master Only `)
```bash

# Initialising the control-plane node run the below command on the (master node)
sudo kubeadm init

# If we get error wrt container runtime not running , execute the below commands

rm /etc/containerd/config.toml
systemctl restart containerd
```
![image](https://github.com/Jnagasuresh/Devops/assets/17843319/9cce0e2c-fb20-4d49-ad7f-301083b9ec51)

![image](https://github.com/Jnagasuresh/Devops/assets/17843319/69bd4ad7-fe52-4e9f-ac2f-e1b77864e601)


# Kubernetes Local Configuration Setup
This guide provides instructions for setting up the local kubeconfig file and generating a new token if needed.

## Set up Local kubeconfig
To configure your local kubeconfig file to communicate with the Kubernetes cluster, follow these steps:

```bash
# Create the directory for kubeconfig file
mkdir -p $HOME/.kube

# Copy the admin.conf file to the kubeconfig directory
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config

# Change ownership of the kubeconfig file to the current user
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```
This will ensure that you can interact with the Kubernetes cluster using kubectl from your local machine.

# Generate New Token (Optional) (`Only on Worker Nodes`)
```
# If you need to generate a new tokem use the below command (Optional Not required , if you have the above token generated)
# Below command need to run in master node and generated token should execute in worker nodes
sudo kubeadm token create --print-join-command
```


### Join the Worker nodes (`Only on Worker Nodes`)
```bash
Execute the command that is been generated as the output of the previous command, where we got the token generated. 
It will be similar to the below command

sudo kubeadm join 10.18.0.30:6443 --token 06fdx2qa.v2jxfdfdflapu54gi3s41 --discovery-token-ca-cert-hash sha256:ed92e6bdfd6d7e27abc8f9247d6de33a7dfd56b57a250195d57647bf3138c9a4e7d7a8
```


## Come back to Master node and executhe below commands (` Only on Master Node `)
```bash

# Verify the cluster status by executing kubectl command on the master node
kubectl get nodes


#Install CNI so that pods can communicate across nodes and also Cluster DNS to start functioning. Apply weave CNI (Container Network Interface) on the master node
kubectl apply -f https://github.com/weaveworks/weave/releases/download/v2.8.1/weave-daemonset-k8s.yaml
kubectl get nodes

```

***

## Name Space
* Name space is logically dividing our cluster to deploy resources
* NS profice a way to keep our objects organized within the cluster
* NS will be created in entire cluster (Not limited to single node), it will create logical boundary, not a physical boundary
* NS will be allocated resource quota => { 2 cpu's, 4GB}
* Default NS is created when cluster created.
* By degault 2 NS's can talk with out any limitation, but we configure the policies to restring access
* Kubernetes objects can be scoped either in NS or Cluster scoped
* NS will be used to organize the kubernetes objects (pod, deployments, services...)
* NS can be applied RBAC roles


```
kubectl get ns
kubectl create ns boutique-dev
```
***
## Kubernets Objects
* Kubernetes objects can be created in 2 ways
   - Imperative --------kubectl creat ns, kubectl get ns, kubectl get pod
   - Declarative -------[Yaml]

## POD
[POD's Documentation](https://kubernetes.io/docs/concepts/workloads/pods/)
 Pods are the smallest deployable units of computing that you can create and manage in Kubernetes.
 
1.  Pod contains the Container
1.  Pod can contain one or more containers
1.  Kubernetes manage the pods but containers
1.  Pod has IP address, where as container inside POD share the port number ( each container will have different ports, means, no 2 containers will have same port)

```
kubectl get pods
kubectl get pods -n boutique-dev
 ```

kubectl run <podname> --image <imagename>
```
kubectl run firstpod --image nginx

kubectl get pods -o wide
```

Declarative approach:
4 Top level fields
1.  apiversion:
1.  kind:
1.  metadata:
1.  spec:



```

apiVersion: v1
kind: Pod
# kind refers to type of object we are trying to crete
metadata:
# Metadata is the data about the object we are creating
  name: firstpod
spec:
  # Spec refers to kubernetes object specifiations
  # Spec differs from one object to other object
  containers:
    - name: c1
      image: nginx
```

above file is sample file.
to create below file follow these steps
vi pod.yaml
copy past below code
exit
run below command
```
kubectl pod create -f pod.yaml
or 
kubectl pod apply -f pod.yaml

kubectl get pods -n default
kubectl get pods -o wide
kubectl describe pod <podname>
kubectl describe pod firstpod

kubectl get pods --show-labels

kubectl run thirdpod --image nginx --labels app=frontend,owner=siva,contact=sre
```

* Node: Create will create only first time, it can't update if we create second time
        apply will be created the new pod or will be updated for existing pod as well

* To add label to existing pod, use below command
```
kubectl label pod secondpod app=cart environment=nonprod
```

Filter the pods using labels with below command
```
kubectl get pods -l contact=sre
```

To update the label for existing pod use below command
```
kubectl label pod pod1 app=car environment=stage --overwrite
```

To remove the existing lable from pod use below command
```
kubectl label pod pod1 environment-
```
To remove the pod use below command line
```
kubectl delete pod pod1
```

## Replication Controller

* A ReplicationController ensures that a specified number of pod replicas are running at any one time. In other words, a ReplicationController makes sure that a pod or a homogeneous set of pods is always up and available.

* Note: Pod does not have self healing capisity it's own, to over come this issue, RC (Replication controller) will help.
* POD + Controller = Replication Controller (RC will provide high availability)
Replication will contains Pod Spec + 

* Below script is sample yaml script for Replication controler which creates 2 pods
```
# Replication Controller

apiVersion: v1
kind: ReplicationController
metadata:
  name: my-rc
spec:
  replicas: 2
  template: # rc template
   # Below script belongs to POD
    metadata:
      name: new-pod
      labels:
        env: test
    spec:
      containers:
      - image: nginx
        name: nginx
```

```
kubectl apply -f rc.yaml
```
```
kubectl get rc

```
***
# Replication Set

Below one is sample for replication set.

```
  #   kubectl run hydpod --image ngin x -l env=dev,tier=frontend,dc=hyd
  #   kubectl run mumpod --image nginx -l -l env=dev,tier=frontend,dc=mum
  #   kubectl run mumpod --image nginx -l  env=dev,tier=frontend,dc=mum
  #   kubectl run chenaipod --image nginx -l env=dev,tier=frontend,dc=chen
  #   kubectl run apppod --image nginx -l env=nondev,tier=frontend,dc=mum
  #   kubectl run hyderabdpod --image nginx -l env=dev,tier=frontend,dc=hyd
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: frontend
spec:
  template:
    metadata:
      labels:
        tier: frontend
        env: dev
    spec:
      containers:
      - image: nginx
        name: nginx-fe
  replicas: 3
  selector:
    matchExpressions:
    - {key: tier, operator: In, values: [frontend, rs]}
    - {key: dc, operator: NotIn, values: [mum, hyd]}
```
use below command to to create replication set, let say file name is newrs.yaml

```
kubectl apply -f newrs.yaml

kubectl delete rs python-app

kubectl get rs
```
* if you edit the replicaset with in yaml and configured the Replicaset, POD may not impact immediately
* Replicaset only bother about replicas, it does not care about other changes maded to the configuration. to overcome this issue, other kubernetes object called "Deployments" would help

ReplicaSet:
1. A ReplicaSet ensures that a specified number of replicas (copies) of a Pod are running at any given time.
1. It is the direct successor to the ReplicationController, offering more powerful selectors for pod matching.
1. It is lower-level compared to Deployment and does not provide support for declarative updates or rollbacks.
1. It's generally used when you need fine-grained control over the replicas and want to directly manage pod replication.
Deployment:
1. A Deployment is a higher-level resource that provides declarative updates to applications.
1. It manages ReplicaSets under the hood to ensure that the desired number of Pods are running.
1. It allows you to describe the desired state for your application, such as the number of replicas, container image, and more, in a declarative manner using YAML or JSON.
1. It supports rolling updates and rollbacks, making it easier to update and manage applications without downtime.
1. It's the recommended way to manage applications in most cases due to its higher level of abstraction and additional features.


***

# Deployment

* by default, ReplicaSet or Replicaiton control can't handle below operations. to over come this defficiancy, Deployment come's into picture
 
1.  Updates
1.  Rollout
1.  rollback (undo)
1.  pause

* technically, deployment will create replication sets internally

Sampl Deployment file is here

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: python-app
spec:
  template:
    metadata:
      labels:
        app: python
    spec:
      containers:
      - image: devopswithcloudhub/python_webpage:greencont
        name: greencont
  replicas: 2
  selector:
    matchLabels:
      app: python
```
commond prompt help:
vi deployment.yaml
copy above code, save and come back to terminal

Execute below commands

```
kubectl apply -f deployment.yaml
kubectl get deploy
kubectl get pods
kubectl get rs
kubectl describe deploy python-app | grep image
kubectl describe rs <replicaset_name> | grep image
```

![image](https://github.com/Jnagasuresh/Devops/assets/17843319/79cbbcf1-acac-4b99-8df8-ee8ea3c87b40)

* When you update the deployment specs, deployment will create new Replications set internally, it will leads to new pods...automatically old pods will be terminated. inthis case, old rs exists but they are having empty pods

Rolling strategy [here](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
* Strategies:
* Rolling update strategy: this is default strategy. Here one new pod will be created and immediately one will be terminated in old RS.
* Recreate strategy: there will be down time in this case

![image](https://github.com/Jnagasuresh/Devops/assets/17843319/b4adb3a9-94d0-4ddc-b620-acc347134a17)

* rolling update yaml
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: rol-deploy
spec:
  template:
    metadata:
      labels:
        type: rol
    spec:
      containers:
      - image: devopswithcloudhub/python_webpage:bluecont
        name: rolling
  replicas: 6
  selector:
    matchLabels:
      type: rol
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 25%
      maxUnavailable: 25%

```
![image](https://github.com/Jnagasuresh/Devops/assets/17843319/350d87d5-b8aa-497a-9146-2a9373744a3f)

* Recreate strategy, but it is not recommanded
mostly it is used in lower environments like dev, qa...
other wise, we need to keep buffer resources in dev which will impact cost.

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: rol-recreate
spec:
  template:
    metadata:
      labels:
        type: recreate
    spec:
      containers:
      - image: devopswithcloudhub/python_webpage:greencont
        name: recreate
  replicas: 6
  selector:
    matchLabels:
      type: recreate
  strategy:
    type: Recreate
    

```

* 3rd way to scale upt the replicas is using below imperative command

```
kubectl scale deploy rol-deploy --replicas 4
```
CKA exam question:
* using below imperative **set **command, the image can be updated inside the deployment
```
kubectl set image deployment/rol-deploy python=devopswithcloudhub/python_webpage:red

```

```
kubectl create deploy sivanginx --image devopswithcloudhub/python_webpage:greencont --replicas 2
```
* Rollout command
![image](https://github.com/Jnagasuresh/Devops/assets/17843319/21c58901-becd-4c25-bad5-dbbb2c510dc3)

```
kubectl rollout history deployment/rol-deploy
kubectl rollout undo deployment/rol-deploy --to-revision=2

```
review below commands in documentation 

* rollout
* rollout undo
* Pause
* Resume

***
# Service
* Service is a object in kubernetes, Service is used to resolve the connectivity issues
* Service is like a entry
* POD is an process by Service is an entry (Kind of registry)
* SVC will route the traffic to pods
* SVC provide routing based on Labels
* Service:
           * ClusterIP
           * NODE Port
           * Load Balancer
containerport
hostport
nodeport

* When dealing with Service, one should know below information 
1.          what is Port (Service port)
1.          What is Target Port (Container port)
1.          What is Type (Nodeport, clusterport, loadbalancer)

* Service span across all Nodes

```
kubectl get svc
kubectl get ep svc -color #ep stands for endpoint
```

* Sample service file

```
apiVersion: v1
kind: Service
metadata:
  name: svc-color
spec:
  selector:
    color: green # Which pod I should route
  type: NodePort
  ports:
  - port: 80 # Service Port
    protocol: TCP
    targetPort: 8080 # Target port

```

* Service of type NODEPORT:Nodeport is useful early deployments of kubernetes to test the deployment, But in real time, we never use nodeport type of services.
* Service of type ClusterIP:Most (99%) of the time cluster IP concept will be used, ClusterIP concept works only inside the cluster

* Loadbalancer servicetype: Exposes the Service externally using an external load balanacer. Kubernetes does not directly offer a load balancing componet; you must provide one, or you can itnegrate your kubernetes cluster witha cloud provider


Kubernetes Restart policy:
 1) Always:
    -- we shall use this policy for applications that should always be running
 2) OnFailure:
      the onfailure policy will restart containers only if the container process exits with an error code. then container will be determinded as unhealthy.

 3) Never: