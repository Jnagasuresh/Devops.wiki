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