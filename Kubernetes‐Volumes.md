[Volumes](https://kubernetes.io/docs/concepts/storage/volumes/)

* Types of Volumes
Host Path  ----------bindmount (docker)
EmptyDir-------------
Volumes

* In Volumes, there are 2 types of 2 types of Provisioning
1. Static Provisioning
1. Dynamic Provisioning -- *****

1. Persistent Volume (PV -- Cluster level)
1. Persistent Volume Claim (PVC -- Namespace level)
1. Esternal storage (May be cloud disk or blobs)

![image](https://github.com/Jnagasuresh/Devops/assets/17843319/c8e90609-b294-49c7-95ae-c4a127a71397)

Volume flow:
Storage admin creates Disk
> PV -> provisining/configuring the persistent volumne (Cluster Level)
> PVC -> PVC would claim or bind it from PV (Node level)
> POD -> mount the voulume
> Container -> uses the mounted volume.

* There are different types volumes available.
1. Read Write Once
1. Read only Many
1. Read write many

* Type of Volumes:
   HostPath: only it will be usefull in examination
   EmptyDir:
   

* below code represents host path type of volume
```
apiVersion: v1
kind: Pod
metadata:
  name: host_pod
spec:
  containers:
  - image: busybox
    name: busybox
    command: ["sh", "-c", "echo Success!!!! > /output/success.txt"]
    volumeMounts:
    - name: my-volume
      mountPath: /output
  volumes:
  - name: my-volume
    hostPath: 
      path: /var/data
  
```
* PV is cluster level object
* PVC is namespace level object

* Persistent Volume Reclaim policy

Pv -------binding---> PVC -> No longer need the pvc? -> Presistent Volume Reclaim policy
 there are 3 options for Persistent volume reclaim policy
1. Retain  ---> Keep all the data
1. Delete -- delete the underlying storage resource automatically (this option only works in cloud storage resouce)
1. Recycle  ---> Clean up all the data automaticallly

* To login inside the pod, use below command format
```
kubectl exec -it <pod_Name> /bin/bash

kubectl exec -it deployment-svc-77bc79f567-nt62s /bin/bash

```

there are 2 types of PV's
1. Static PV
1. Dynamic PV

* What is Storage Class: Allow k8s admin o specify the type of storage service they offer on the k8s platform


*/.kube/config
