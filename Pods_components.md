

```
apiVersion: v1
kind: Pod
metadata:
  name: example-pod
  labels:
    app: example
  annotations:
    example-annotation: "annotation-value"
spec:
  containers:
  - name: example-container
    image: nginx:latest
    ports:
    - containerPort: 80
    env:
    - name: EXAMPLE_ENV_VAR
      value: "example-value"
    volumeMounts:
    - name: example-volume
      mountPath: /usr/share/nginx/html
    resources:
      requests:
        memory: "64Mi"
        cpu: "250m"
      limits:
        memory: "128Mi"
        cpu: "500m"
    livenessProbe:
      httpGet:
        path: /healthz
        port: 80
      initialDelaySeconds: 3
      periodSeconds: 3
    readinessProbe:
      httpGet:
        path: /readiness
        port: 80
      initialDelaySeconds: 3
      periodSeconds: 3
    lifecycle:
      postStart:
        exec:
          command: ["/bin/sh", "-c", "echo Hello from the postStart handler > /usr/share/message"]
      preStop:
        exec:
          command: ["/bin/sh", "-c", "echo Goodbye from the preStop handler > /usr/share/message"]
  initContainers:
  - name: init-myservice
    image: busybox
    command: ['sh', '-c', 'echo Initializing...; sleep 5']
  volumes:
  - name: example-volume
    emptyDir: {}
  restartPolicy: Always
  nodeSelector:
    disktype: ssd
  tolerations:
  - key: "key1"
    operator: "Equal"
    value: "value1"
    effect: "NoSchedule"
  hostNetwork: false
  dnsPolicy: ClusterFirst
  securityContext:
    runAsUser: 1000
    fsGroup: 2000
  imagePullSecrets:
  - name: myregistrykey
status:
  phase: Pending
  conditions:
  - type: Initialized
    status: "True"
  - type: Ready
    status: "False"
  - type: ContainersReady
    status: "False"
  - type: PodScheduled
    status: "True"
  hostIP: 10.240.0.1
  podIP: 192.168.1.1
  startTime: 2023-01-01T01:00:00Z

```

Explanation of Components: </b>
* **metadata**: Contains the name, labels, and annotations for the Pod.</b>
* **spec**: Defines the desired state of the Pod, including: </b>
* **containers**: Specifies the container images, ports, environment variables, volume mounts, resource requests, limits, and probes for health checks.
* **initContainers**: Containers that run before the main containers to initialize the environment.
* **volumes**: Defines storage volumes available to the Pod.
* **restartPolicy**: Specifies the restart policy for containers within the Pod (e.g., Always, OnFailure, Never).
* **nodeSelector**: Specifies the node selection criteria.
* **tolerations**: Allows the Pod to be scheduled on nodes with matching taints.
* **hostNetwork**: If true, the Pod uses the host's network namespace.
* **dnsPolicy**: Defines the DNS policy (e.g., ClusterFirst, Default).
* **securityContext**: Security settings for the Pod, such as the user ID and group ID.
* **imagePullSecrets**: Specifies secrets for pulling images from private registries.
* **status**: Reflects the current status of the Pod, which is typically managed by the Kubernetes system.