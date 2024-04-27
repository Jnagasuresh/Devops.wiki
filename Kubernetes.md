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

## Step 1: Set up the Repository
To set up the Docker repository, follow these steps:
```bash
# Update package lists
sudo apt-get update

# Install necessary packages for repository management
sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg \
    lsb-release -y
```


below lines help to work on in unbuntu command prompt
```
vi d.sh
chmod +x d.sh
./d.sh
```