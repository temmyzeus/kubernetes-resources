- The replicaset ensures a pre-defined number of pods are running at all times in the cluster, ensuring **High Availability**.
- It helps with load sharing and scaling up or down depending on traffic.

* The Scheduler decides which node a pod is assigned 

Replicaset is operates on a cluster level, because pods in a replicaset are distributed across multiple nodes in the cluster.


spec.selector.matchLabels & metadata.labels need to match

```bash
kubectl create -f replicaset.yaml
kubectl get replicaset
```

# Volumes
Pods are **Ephmeral** in nature and design.
To persist data even after a pod is deleted or goes down, we need to use **Volumes**. **Volumes** allow to store and share data across multiple **containers** within the pod.
> Pod volumes are mouted to a path on the container's filesystem.

## Where does Volumes actually reside?
The volume storage location depends on the volume type:
1. A **empty directory** or a **specific directory** existing inside the node filesystem.
2. A single file
3. AN Externsal EBS volume attached to the node
4. NFS(network File System) attached to the node
5. Kubernetes objects like `ConfigMap` and `Secret`.

> A pod volume is a `Logical construct`. It references the actual storage which in located on the host, cloud storage or other backends storage system.

![Relation between Pods, Volumes and Various Storage Mount Types](https://uploads.teachablecdn.com/attachments/ufY9xBDLSoOfq3odz2Yo_volume-intro-01.gif)

## Volume Types
1. `emptyDir`: Data is stored on the Worker Nodes's filesystem where pod exists. Data is ephemeral and lasts as long as the pod is running. Once the pod is deleted, the data is lost.
2. `hostPath`: Data is stored in a directory Worker Node's filesystem. The dirctory must exist on the node and it persists as long as the node remains.
3. `Persistent Volumes (PV)`: Data is stored in external storage resource, which includes:
    - Cloud Block Storage: Like AWS EBS, Googl cloud persistent disk, Azure Disk. Data persists independently of the pod or node lifecycle.
    - Object Storage: like S3, GCS, Azure Blob Storage
    - Network File System (NFS): Data is stored on a network file system like AWS EFS.
    - Other Storage Solutions: K8s supports external storage solutions like iSCSI, Ceph, GlusterFS, and more.

## [emptyDir Volume](https://kubernetes.io/docs/concepts/storage/volumes/#emptydir)
- Created in host(worker node's) filesystem when the pod is assigned to a node.
- Temporary and lifecycle is tied to the pod's lifecycle
- Used where storage is tightly coupled with the pod.

```shell
k get pods -n learn-k8s
k describe pod/webserver-deployment-695d9548f4-f9cw4 -n learn-k8s | grep volume

k exec -it webserver-deployment-695d9548f4-f9cw4 -c webserver -n learn-k8s -- ls /var/log/nginx
k exec -it webserver-deployment-695d9548f4-f9cw4 -c log-reader -n learn-k8s -- ls /webserver-logs
k exec -it webserver-deployment-5fc646fc96-cftht -n learn-k8s -c log-reader -- tail -f /webserver-logs/error.log
k exec -it webserver-deployment-5fc646fc96-cftht -n learn-k8s -c webserver -- tail -f /var/log/nginx/error.log
```

## [hostPath Volume](https://kubernetes.io/docs/concepts/storage/volumes/#hostpath)
We can use the `hostPath` volume type when multiple pods on same host (worker node) need to share data.

- Allows pods to access files on the host node's filesystem.
- The data remains accessible as long as the pod is on the same node.
- If the pod is deleted and recreated on the same node, it can still access the data.
- Same hostPath directory can be used by multiple pods on the same node only.
- If the pod is rescheduled to a different worker node, it cannot access the original hostPath volume because it is specific to the initial worker node.

### Question
1. Would a pod erroring out, cause `emptyDir` to be deleted?

# Minikube
```shell
minikube status
minikube start --nodes=1 --driver=docker --base-image=gcr.io/k8s-minikube/kicbase:v0.0.50

minikube profile list

kubectl config get-clusters
kubectl config get-contexts
```

Get the current context (namespace + cluster + user)
```shell
kubectl config current-context
```
![alt text](artifacts/images/image.png)

Get all contexts (current context is starred)
```shell
kubectl config get-contexts
```
![alt text](artifacts/images/image_2.png)


```shell
minikube ip
kubectl config view | grep server
kubectl config set-cluster minikube --server=https://127.0.0.1:32776

minikube start --nodes=1 --driver=docker --base-image=gcr.io/k8s-minikube/kicbase:v0.0.50
minikube addons list
minikube addons enable dashboard

minikube addons enable dashboard
minikube addons enable headlamp
minikube service headlamp -n headlamp
minikube service list

k create token headlamp --duration 48h -n headlamp
```

Kind Commands
```shell
kind create cluster --image kindest/node:v1.37.0 --config ~/kind-kube-config-v1alpha4.yaml
kind delete cluster --name kind-cluster
```

# [Pod](https://kubernetes.io/docs/reference/kubernetes-api/core/pod-v1/#Pod)
Pod is a collection of containers that can run on a host.

```yaml
apiVersion: Schema Version for the K8s Object. Servers use this to validate & understand the manifest, while rejecting unrecongized values.
kind: K8S Object type. REST resource this object represents.
metadta: Object Metadata
    name: Unique name for the resource in namespace.
    namespace: Namespace to create the respurce in.
    labels: Key-value map used to organize and categorize (scope and select) objects
    annotations:
spec: Here we specify the desired behanior of the pod.
```


```
kubectl rollout history deploy/postgres-deployment -n distributed-core\

kubectl rollout restart deploy/postgres-deployment -n distributed-core

kubectl rollout status deploy/postgres-deployment -n distributed-core
```

# Persistent Volume (PV)
A Persistent Volume (PV) is a storage resource provisioned manually by an Administrator or dynamically by a `StorageClass`. A PV is very similar to a node, because:
- Node and PV are cluster-level resources, that exist independently of workloads or pods.
- A pod consumes a node CPU & memory, while a PVC consume a PV storage capacity and access modes.

Before creating a PV, ask this questions:
1. Where is my cluster running? (Cloud, On-Premise, Hybrid)
2. Does the data need to survive losing a node?

# Storage Class
A StorageClass is a cluster-level resource that defines how a Persistent Volume (PV) is dynamically created.
Storage Class ia a template defining how a PV should be created, including the provisioner type and parameters for the provisioner.

#### How Static Volume Provisioning Works
![Static Volume Provisioning](https://uploads.teachablecdn.com/attachments/fip0jeghTPG16D1HpNsA_static-pv-1.gif)

#### How Dynamic Volume Provisioning Works
![Dynamic Volume Provisioning](https://uploads.teachablecdn.com/attachments/cEan8G7FRM2ySOUlAys4_dynamic.gif)


```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: db-storage
  namespace: learning-k8s
provisioner: Indicates the type of provisioner to create the PV.
parameters: Hold the paramaters for the provisioner.
  type: gp2
  fsType: ext4
```

## Provisioner
A provisioner is a plugin that is responsible for creating a Persistent Volume (PV) in response to a PersistentVolumeClaim (PVC).
It is a software component that runs in the Kubernetes cluster as a `Pod` or a `Deployment`.

## CSI Drivers (Container Storage Interface)
The Container Storage Interface (CSI) is a standard framework interface provided by K8s enabling storage vendors to create plugins a.k.a CSI Drivers for kubernetes that is compatible with their platform. These CSI Drivers manage the entire lifecycle of the storage volumes, i.e. creation, attachment, mounting, and deletion of the storage volumes. 
![CSI Drivers and Storage Volumes relationship](https://uploads.teachablecdn.com/attachments/YQ1hZ3UxTNqCWD0YHtAl_csi-driver-1.gif)
