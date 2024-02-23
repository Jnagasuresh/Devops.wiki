* ```1. Manifest file -> Kubectl```
* ```2. Kubectl -> API Server```
* ```3. ApiServer -> ETCD database```
* ```4. ETCD database -> API Server```
* ```5. API Server -> Schedular```
* ```6. Schedular -> Alogrithms to find the right nodes```
* ```7. Schedular -> API Server```
* ```8. ApiServer -> Kubelet```
* ```9.Kubelet -> CRT (Container Runtime, docker...)```
* ```10. Docker run```
* ```11. Kublet will create POD```
* ```12. Kubelet -> API Server```
* ```13. Api Server -> ETCD```