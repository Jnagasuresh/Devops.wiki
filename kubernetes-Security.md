
Kube Config
RBAC
Role/Cluster binding
Network Policy

~/kube/config
```
ls -la ~/kube/config
```

Generate a private key for maha user and Certificate Signing Request as well
Generate a self signed certficate. use the CA keys which are provided by the cluster

--to generate the sshpkey
openssl genrsa -out maha.key 2048

--To generate the cert

openssl req -new -key maha.key -out maha.csr -subj "/CN=maha/0=development"

Role, cluster are k8s objects that define a set of permission. These permissions determine that users can do in the cluster

* Role: A role defines the permission within a particular namespace
* Cluster Role: A clusterrole defines cluster-wide permissions and not specific to a particular namespace

* Role Binding
* Cluster Role Binding

![image](https://github.com/Jnagasuresh/Devops/assets/17843319/3b9fa7f8-a33e-4340-8f9c-b4d76bad3866)

* Steps to create certificates

1. CSR (Certificate Signing Request)
2. Validation information
3. Sign and Send Certificates
