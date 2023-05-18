# Kubernetes Storage

In Kubernetes, storage refers to the persistent storage resources that are used to store data for applications running in a Kubernetes cluster. These storage resources can be used by applications to store data that needs to be preserved even if the application or pod is deleted or moved to a different node in the cluster.

**Kubernetes provides several types of storage resources, including:**

1. Volumes: A volume is a directory that is accessible to the containers in a pod. Volumes can be backed by different storage types, including local disk, network file systems, and cloud storage providers. Volumes can be used to store data that needs to be shared across containers within a pod or across pods within a node.

1. PersistentVolumes (PVs): A PersistentVolume is a piece of storage in the cluster that has been provisioned by an administrator or a dynamic provisioner. PVs can be used by PVCs to request and consume storage resources in the cluster.

1. PersistentVolumeClaims (PVCs): A PersistentVolumeClaim is a request for storage resources that is made by a pod or a container. A PVC is used to dynamically provision a PV based on the StorageClass defined in the PVC template.

1. StorageClasses: A StorageClass is an object that defines the type of storage that will be used by PVCs in a Kubernetes cluster. A StorageClass defines the provisioner, parameters, reclaim policy, and mount options for the underlying storage.

1. StatefulSets: A StatefulSet is a type of controller that is used to manage stateful applications in a Kubernetes cluster. StatefulSets use PVCs to manage the storage resources needed by the stateful application.

**Kubernetes provides several benefits when it comes to storage, including:**

* Dynamic Provisioning: Kubernetes enables dynamic provisioning of storage resources, which means that storage resources can be automatically provisioned when a PVC is created.

* Portability: Kubernetes provides a consistent storage API, which enables storage resources to be used across different cloud providers and on-premises environments.

* Resiliency: Kubernetes provides features like replication and failover, which enable applications to continue running even if a node or a pod fails.

* Security: Kubernetes provides security features like role-based access control (RBAC) and network policies, which help to secure the storage resources in the cluster.

Overall, Kubernetes provides a powerful and flexible storage infrastructure that is well-suited for a wide range of application deployment scenarios.

## k8 Volumes

**Kubernetes provides several types of volumes, including:**

* EmptyDir: An EmptyDir volume is a temporary volume that is created when a pod is created and deleted when the pod is deleted. EmptyDir volumes can be used to share files between containers in a pod.

* HostPath: A HostPath volume is a volume that is mounted from the host node's filesystem. HostPath volumes can be used to share data between pods running on the same node.

* ConfigMap: A ConfigMap volume is a volume that is populated with data from a ConfigMap object. ConfigMap volumes can be used to store configuration data that needs to be shared across containers within a pod.

* Secret: A Secret volume is a volume that is populated with data from a Secret object. Secret volumes can be used to store sensitive information, such as passwords and API keys.

* PersistentVolumeClaim (PVC): A PVC volume is a volume that is dynamically provisioned by Kubernetes. PVC volumes can be used to store data that needs to be preserved even if the pod is deleted or moved to a different node.

## PersistentVolume (PV) 

In Kubernetes, a PersistentVolume (PV) is a piece of storage in the cluster that has been provisioned by an administrator or a dynamic provisioner. PVs can be used by PersistentVolumeClaims (PVCs) to request and consume storage resources in the cluster.

A PV is a cluster-level resource that represents a physical piece of storage in the underlying storage infrastructure, such as a disk in a storage array, a network file system (NFS), or a cloud storage provider. A PV can be accessed by one or more PVCs, which are used to request a specific amount of storage from the PV.

When a PVC is created, it can request a specific amount of storage from a PV using the StorageClass defined in the PVC template. The PV that matches the StorageClass is then bound to the PVC, and the requested amount of storage is allocated to the PVC.

A PV can have several properties, including:

* Capacity: The amount of storage that is available in the PV.

* Access modes: The access modes that are supported by the PV, such as ReadWriteOnce, ReadOnlyMany, or ReadWriteMany.

* StorageClass: The StorageClass that is associated with the PV.

* Reclaim policy: The policy that is used to reclaim the PV when it is no longer needed, such as Retain, Delete, or Recycle.

* Volume mode: The mode that is used to mount the PV to the container, such as file or block.

## Volume Access Mode

The access modes in Kubernetes are used to specify how a PersistentVolume (PV) can be accessed by the pods that use it. There are three access modes supported by Kubernetes:

* ReadWriteOnce (RWO): This access mode allows the volume to be mounted as read-write by a single node in the cluster. This is useful for scenarios where a volume needs to be mounted as read-write by a single pod at a time, such as in a database cluster.

* ReadOnlyMany (ROX): This access mode allows the volume to be mounted as read-only by multiple nodes in the cluster. This is useful for scenarios where a volume needs to be shared as read-only across multiple pods, such as in a content delivery network.

* ReadWriteMany (RWX): This access mode allows the volume to be mounted as read-write by multiple nodes in the cluster. This is useful for scenarios where a volume needs to be shared as read-write across multiple pods, such as in a file sharing application.

The access mode is specified when the PersistentVolume is created, and it is used to restrict the types of PersistentVolumeClaims (PVCs) that can be bound to the PV. For example, if a PV is created with ReadWriteOnce access mode, only PVCs with the ReadWriteOnce access mode can be bound to it.

It's important to note that the access mode of a PV is a property of the PV itself, and it cannot be changed after the PV has been created. This means that the access mode of a PV should be carefully chosen based on the requirements of the application that will use it.

Overall, the access modes in Kubernetes provide a flexible and scalable way to manage access to PersistentVolumes in a Kubernetes cluster, making it easier to run stateful applications that require persistent storage.

## PV Reclaim Policy

In Kubernetes, the Reclaim Policy is a property of a PersistentVolume (PV) that determines what should happen to the PV's storage resources when the corresponding PersistentVolumeClaim (PVC) is deleted.

There are three available Reclaim Policies in Kubernetes:

* Retain: This policy allows the PV to remain in the cluster after the PVC is deleted. This means that the data stored in the PV is retained, and it can be manually recovered or deleted by an administrator.

* Delete: This policy causes the PV to be deleted automatically when the PVC is deleted. This means that the data stored in the PV is permanently deleted, and it cannot be recovered.

* Recycle: This policy is now deprecated in favor of the dynamic provisioning feature provided by StorageClasses. The Recycle policy caused the PV to be formatted and returned to a clean state after the PVC was deleted. However, this policy is not recommended as it may not work correctly with all storage types.

The Reclaim Policy is specified when the PV is created, and it cannot be changed after the PV has been created. It is important to choose the correct Reclaim Policy based on the needs of the application and the data stored in the PV. For example, a Retain policy should be used when the data is valuable and needs to be preserved even after the PVC is deleted, while a Delete policy should be used when the data is disposable and does not need to be retained.

Overall, the Reclaim Policy in Kubernetes provides a way to manage the lifecycle of PersistentVolumes and the data stored in them, making it easier to manage and allocate storage resources in a Kubernetes cluster.



Regenerate response


# How Longhorn works

Longhorn is an official CNCF project that delivers a powerful cloud-native distributed storage platform for Kubernetes that can run anywhere. When combined with Rancher, Longhorn makes the deployment of highly available persistent block storage in your Kubernetes environment easy, fast and reliable.

![Replica](https://github.com/aeonmike/RKE/blob/05df53456c4f555431e1d6717ea1b843e4cbf37c/how-longhorn-works.svg)

# get charts
``` 
helm repo add longhorn https://charts.longhorn.io
```

# update
```
helm repo update
```

# Install Longhorn

Gone is cumbersome installing of Longhorn, we can simply use helm to install it.

## On the control node

```
helm repo add longhorn https://charts.longhorn.io
helm repo update
helm install longhorn longhorn/longhorn --namespace longhorn-system --create-namespace 
```


Give it some time. It should deploy, maybe some pods will restart, but in the end, it should look something like this.

Everything under namespace longhorn-system should be 1/1 Running or 2/2 Running.

```
kubectl -n longhorn-system get pod
```
```
NAME                                        READY   STATUS    RESTARTS      AGE
longhorn-ui-5f7f496999-4gln9                1/1     Running   0             16m
longhorn-manager-l77jt                      1/1     Running   0             16m
longhorn-manager-tzjjj                      1/1     Running   1 (12m ago)   16m
longhorn-driver-deployer-76698c6bfd-cnp7k   1/1     Running   0             16m
longhorn-manager-7nkpq                      1/1     Running   0             16m
longhorn-manager-mhlbw                      1/1     Running   0             16m
longhorn-manager-zsgqx                      1/1     Running   0             16m
longhorn-manager-q2xfb                      1/1     Running   0             16m
longhorn-manager-qq924                      1/1     Running   0             16m
longhorn-csi-plugin-t89lc                   2/2     Running   0             11m
longhorn-csi-plugin-7d9v7                   2/2     Running   0             11m
longhorn-csi-plugin-6s797                   2/2     Running   0             11m
longhorn-csi-plugin-bcjzq                   2/2     Running   0             11m
longhorn-csi-plugin-r5rqf                   2/2     Running   0             11m
longhorn-csi-plugin-mpwl2                   2/2     Running   0             11m
longhorn-csi-plugin-pd7dn                   2/2     Running   0             11m
csi-provisioner-869bdc4b79-bvkgf            1/1     Running   0             11m
csi-attacher-6454556647-7k6rs               1/1     Running   0             11m
csi-resizer-6d8cf5f99f-qgmk4                1/1     Running   0             11m
csi-resizer-6d8cf5f99f-7gzgc                1/1     Running   0             11m
csi-snapshotter-588457fcdf-4x4gz            1/1     Running   0             11m
csi-provisioner-869bdc4b79-lxgpt            1/1     Running   0             11m
csi-snapshotter-588457fcdf-fw9g7            1/1     Running   0             11m
csi-attacher-6454556647-kxf5z               1/1     Running   0             11m
csi-snapshotter-588457fcdf-gnfhz            1/1     Running   0             11m
csi-provisioner-869bdc4b79-4slgp            1/1     Running   0             11m
csi-attacher-6454556647-q97vx               1/1     Running   0             11m
csi-resizer-6d8cf5f99f-8j62q                1/1     Running   0             11m
engine-image-ei-4dbdb778-jvfpb              1/1     Running   0             12m
instance-manager-r-29d3635e                 1/1     Running   0             12m
instance-manager-e-2c714582                 1/1     Running   0             12m
engine-image-ei-4dbdb778-t2gjw              1/1     Running   0             12m
instance-manager-e-b4f89992                 1/1     Running   0             12m
instance-manager-r-d4a07a82                 1/1     Running   0             12m
instance-manager-r-04cef88a                 1/1     Running   0             12m
instance-manager-e-5c8ac33e                 1/1     Running   0             12m
instance-manager-e-86f75e23                 1/1     Running   0             12m
instance-manager-r-2ac107c1                 1/1     Running   0             12m
engine-image-ei-4dbdb778-kmrlm              1/1     Running   0             12m
engine-image-ei-4dbdb778-4pspf              1/1     Running   0             12m
engine-image-ei-4dbdb778-qbxwv              1/1     Running   0             12m
instance-manager-r-aa3ce791                 1/1     Running   0             12m
instance-manager-e-d8039cfb                 1/1     Running   0             12m
instance-manager-e-e4dee072                 1/1     Running   0             12m
instance-manager-r-632b7b6b                 1/1     Running   0             12m
instance-manager-r-c87d9b84                 1/1     Running   0             12m
instance-manager-e-59e98d09                 1/1     Running   0             12m
engine-image-ei-4dbdb778-bcb28              1/1     Running   0             12m
engine-image-ei-4dbdb778-shlrt              1/1     Running   1             12m
```

I have reports from users having issue with version 1.3 of Longhorn to which the helm chart default to. 
If you encounter constant CrashLooBackOff you need to uninstall Longhorn with helm uninstall longhorn and then reinstall it with the same command but add --version 


```
kubectl -n longhorn-system get svc
```

```
NAME                       TYPE           CLUSTER-IP      EXTERNAL-IP     PORT(S)        AGE
longhorn-replica-manager   ClusterIP      None            <none>          <none>         15d
longhorn-engine-manager    ClusterIP      None            <none>          <none>         15d
longhorn-frontend          ClusterIP      10.43.111.132   <none>          80/TCP         15d
longhorn-backend           ClusterIP      10.43.122.67    <none>          9500/TCP       15d
csi-attacher               ClusterIP      10.43.9.106     <none>          12345/TCP      15d
csi-provisioner            ClusterIP      10.43.107.135   <none>          12345/TCP      15d
csi-resizer                ClusterIP      10.43.175.174   <none>          12345/TCP      15d
csi-snapshotter            ClusterIP      10.43.180.130   <none>          12345/TCP      15d
```


We can setup external IP for the UI from the range we setup in metallb.

Create file longhorn-service.yaml file with the following contents:


```
nano longhorn-service.yaml
```


```
apiVersion: v1
kind: Service
metadata:
  name: longhorn-ingress-lb
  namespace: longhorn-system
spec:
  selector:
    app: longhorn-ui
  type: LoadBalancer
  loadBalancerIP: 172.16.16.99
  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: http
```

I have chosen IP address 172.16.16.99 for the UI. Next apply and check it out.

```
kubectl apply -f longhorn-service.yaml
```

```
kubectl get svc --all-namespaces | grep longhorn-ingress-lb
```

```
longhorn-system   longhorn-ingress-lb        LoadBalancer   10.43.238.251   172.16.16.99   80:30405/TCP
```


We need to add our mounted storage as a disk for Longhorn. Navigate to Node via the web UI. 

http://172.16.16.99

You need to do this for each node. Click on Operation -> Edit node and disks:

## Longhorn disk settings

You will already have a node populated with default storage /var/lib/longhorn, and some random name.

First, click on Add Disk, and fill in a new disk location, making sure you switch Scheduling to Enable.
Longhorn add disk
Second, on the disk with path /var/lib/longhorn, switch Scheduling to Disable. Then, click on the trash can to remove it.

Do the same for each node.

## Make Longhorn the default StorageClass

We need to make Longhorn the default storage provider, and this should already be the case if you followed my guide from start, so that when using Helm (which already has a pre-set chart to use default storage provider) it will choose Longhorn.

By default, it would look like this after fresh k8s install.

```
kubectl get storageclass
```

```
NAME                 PROVISIONER             RECLAIMPOLICY   VOLUMEBINDINGMODE      ALLOWVOLUMEEXPANSION   AGE
local-path (default)          rancher.io/local-path   Delete          WaitForFirstConsumer   false                  6d1h
longhorn (default)   driver.longhorn.io      Delete          Immediate              true                   6d1h
Execute:
```

```
kubectl patch storageclass local-path -p '{"metadata": {"annotations":{"storageclass.kubernetes.io/is-default-class":"false"}}}'
```

Result:


```
kubectl get storageclass
```

```
NAME                 PROVISIONER             RECLAIMPOLICY   VOLUMEBINDINGMODE      ALLOWVOLUMEEXPANSION   AGE
local-path          rancher.io/local-path   Delete          WaitForFirstConsumer   false                  6d1h
longhorn (default)   driver.longhorn.io      Delete          Immediate              true                   6d1h
```

Now, Longhorn is the default storage class.

`
There are also reports down in comments that the local-path storage class is coming back after a reboot. I have not tested this, but the solution seems to be edit /var/lib/rancher/k3s/server/manifests/local-storage.yaml and look for the storageclass.kubernetes.io/is-default-class: "true" section in the StorageClass definition and comment it out. Do this on all master nodes. `


---------------

## Adding SSD Tier Storage


Kubernetes added SSD

#added xfs filesystem

mkdir /ssd
mkfs.xfs -f /dev/sdb -L /ssd
blkid /dev/sdb
# created mount point

# added line to /etc/fstab
echo "UUID=7cf3fc21-74d6-4c01-a835-f8bd36bc3f7b /ssd xfs defaults 0 0" >> /etc/fstab

mount -a


## Adding the disks in Longhorn UI


This will make the new SSD disks available in Longhorn UI. But we need to somehow target this new storage when creating new disks in Kubernetes.

## New StorageClass


Create a new file longhorn-fast.yaml on your control node 

```
nano longhorn-fast.yaml
```


```
---
kind: StorageClass
apiVersion: storage.k8s.io/v1
metadata:
  name: longhorn-fast
provisioner: driver.longhorn.io
allowVolumeExpansion: true
reclaimPolicy: "Delete"
volumeBindingMode: Immediate
parameters:
  numberOfReplicas: "3"
  staleReplicaTimeout: "30"
  fsType: "ext4"
  diskSelector: "ssd"
  nodeSelector: "ssd"
```

This you can now reference as storage class when creating disks, or in helm charts, and the PV/PVC will be created on the SSD storage we added. This is of course just my setup, but this way you could create tiers of storage in your clusters. For fast SSD storage, slow HDD that needs more space than speed, network attached storage, etc.

## Sample PVC

```
nano pvc.yaml
```

```
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: test-pvc
  namespace: default
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: longhorn-fast
  resources:
    requests:
      storage: 5Gi
```

Apply and check if it created ok.

```
kubectl apply -f pvc.yaml
```

persistentvolumeclaim/test-pvc created

```
kubectl get pvc
```

```
NAME       STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS    AGE
test-pvc   Bound    pvc-a0215745-258c-4cdb-b248-0da96d8b4a3c   5Gi        RWO            longhorn-fast   9s
root@control01:~# kubectl describe pvc test-pvc
Name:          test-pvc
Namespace:     default
StorageClass:  longhorn-fast
Status:        Bound
Volume:        pvc-a0215745-258c-4cdb-b248-0da96d8b4a3c
Labels:        <none>
Annotations:   pv.kubernetes.io/bind-completed: yes
               pv.kubernetes.io/bound-by-controller: yes
               volume.beta.kubernetes.io/storage-provisioner: driver.longhorn.io
               volume.kubernetes.io/storage-provisioner: driver.longhorn.io
Finalizers:    [kubernetes.io/pvc-protection]
Capacity:      5Gi
Access Modes:  RWO
VolumeMode:    Filesystem
Used By:       <none>
Events:
  Type    Reason                 Age                From                                                                                      Message
  ----    ------                 ----               ----                                                                                      -------
  Normal  Provisioning           40s                driver.longhorn.io_csi-provisioner-869bdc4b79-ml6rw_b9a8fb17-d79e-423f-a3a9-88ec6e5d72fe  External provisioner is provisioning volume for claim "default/test-pvc"
  Normal  ExternalProvisioning   40s (x2 over 40s)  persistentvolume-controller                                                               waiting for a volume to be created, either by external provisioner "driver.longhorn.io" or manually created by system administrator
  Normal  ProvisioningSucceeded  38s                driver.longhorn.io_csi-provisioner-869bdc4b79-ml6rw_b9a8fb17-d79e-423f-a3a9-88ec6e5d72fe  Successfully provisioned volume pvc-a0215745-258c-4cdb-b248-0da96d8b4a3c
```


Successfully provisioned volume is what you want to see.

## To remove the PVC, just delete it.

```
kubectl delete pvc test-pvc
```

persistentvolumeclaim "test-pvc" deleted