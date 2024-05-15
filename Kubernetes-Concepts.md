* **Pod**: The smallest and simplest Kubernetes object. A pod represents a single instance of a running process in your cluster, such as a containerized application.

* **Service**: An abstraction that defines a logical set of pods and a policy by which to access them. It provides a consistent way to access a set of pods, usually deployed as a load balancer.

* **Deployment**: Manages a replicated application, creating identical pods and ensuring that the specified number of them are running.

* **StatefulSet**: Manages the deployment and scaling of a set of pods, with each pod being unique and having a persistent identifier.

* **DaemonSet**: Ensures that all (or some) nodes run a copy of a specific pod, typically used for background services like monitoring agents or logging collectors.

* Job: A supervisor for pods carrying out batch processes, ensuring a specified number of them successfully terminate.

* CronJob: A scheduler for running jobs at specified times or intervals, similar to Unix cron.

* Namespace: Provides a way to divide cluster resources between multiple users, teams, or projects, helping with organization and isolation.

* ConfigMap: A configuration store that can be used to store non-sensitive data in key-value pairs, separate from pod definitions.

* Secret: Similar to ConfigMap, but used for storing sensitive information like passwords, OAuth tokens, and SSH keys.

* PersistentVolume: Represents a piece of networked storage in the cluster, available for use by pods.

* PersistentVolumeClaim: A request for storage by a user, which binds to a PersistentVolume and provides information about how the volume should be accessed.

* Ingress: Manages external access to services in a cluster, typically HTTP.

* ServiceAccount: Provides an identity for processes that run in a pod, allowing them to interact with the Kubernetes API.

* Role and RoleBinding: Together, these objects define sets of permissions within a namespace, allowing fine-grained access control.

* ClusterRole and ClusterRoleBinding: Similar to Role and RoleBinding, but apply cluster-wide rather than within a single namespace.

* ServiceMonitor: Part of the Prometheus Operator, it defines and selects groups of services for which Prometheus should collect metrics.

* HorizontalPodAutoscaler (HPA): Automatically scales the number of pods in a deployment, replication controller, or replica set based on observed CPU utilization or custom metrics.

* VerticalPodAutoscaler (VPA): Adjusts the CPU and memory requests for pods to better match their usage patterns, improving resource utilization.

* PodDisruptionBudget: Ensures the availability of a set of pods in scenarios where voluntary disruptions are expected, such as during maintenance or updates.

* NetworkPolicy: Defines how groups of pods are allowed to communicate with each other and other network endpoints.

* Endpoint: Represents a subset of addresses of a service to which traffic should be forwarded, typically used in conjunction with Services.

* PodSecurityPolicy: Defines a set of conditions that a pod must run with in order to be accepted into the system, enhancing security by controlling permissions granted to pods.

* StorageClass: Defines different classes of storage, allowing administrators to specify which class of storage should be used for persistent volume claims.

* VolumeSnapshot: Represents a point-in-time copy of a persistent volume, allowing for data backup and restore operations.

* VolumeSnapshotClass: Defines the properties that a volume snapshot should have, including the provisioner to use and any parameters needed for provisioning.

* CustomResourceDefinition (CRD): Extends the Kubernetes API to support custom resources, enabling users to define their own API objects and controllers.

* CustomResource: Instances of custom resources defined by CustomResourceDefinitions, extending the Kubernetes API with user-defined objects.

* PodPreset: Automatically injects additional configuration into pods at creation time, based on labels and annotations, helping to standardize pod configuration.

* ClusterIssuer and Issuer: Objects used in the context of Kubernetes-native certificate management (e.g., cert-manager), managing the issuance and renewal of TLS certificates.

* Readiness Probe:

* Livenes Probe:

* Taints and tolarences

* Replication Controller/ Replication Sets