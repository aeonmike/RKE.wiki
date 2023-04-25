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
# install

```
helm upgrade -i longhorn longhorn/longhorn --namespace longhorn-system --create-namespace
```

--------------

# Deployment Example

My Configuration For This Post, Tweak This As Per Your Requirements

I will NOT install longhorn on my controller node for this post. I will only install longhorn on the worker nodes to save the controller from additional stress.
I will use three replica counts per volume. This is also the default value.
I will change the service type of the longhorn dashboard from ClusterIP to NodePort to access it via a web browser.


## Step-1: Check For The Dependencies And Pre-Requisites For Longhorn In Your Cluster

Download the official script from longhorn and run the script to check whether the dependencies are satisfied or not in your cluster. The problem with this script is that it works incrementally and will only show one dependency missing during a run. Once you fix and rerun it, the script will show other missing dependencies.

#download the script to check env

```
wget https://raw.githubusercontent.com/longhorn/longhorn/v1.3.0/scripts/environment_check.sh
```

The script will spit out the errors for every dependency needed for longhorn. Therefore, you must install all the dependencies and ensure this script throws no error before moving forward.

```
bash environment_check.sh 
[INFO]  Required dependencies are installed.
[INFO]  Waiting for longhorn-environment-check pods to become ready (0/0)...
[INFO]  Waiting for longhorn-environment-check pods to become ready (2/4)...
[INFO]  All longhorn-environment-check pods are ready (4/4).
[INFO]  Required packages are installed.
[INFO]  MountPropagation is enabled.
[INFO]  Cleaning up longhorn-environment-check pods...
[INFO]  Cleanup completed.
```

## Step-2: Resolve The Errors Shown In The Above Output By Installing Dependencies


`You would likely see errors for nfs-common not being installed in your nodes and iscsid not running in your node. If you get those errors, you can run the following commands on all the nodes.`

```
sudo apt install nfs-common -y
sudo systemctl enable iscsid
```

I will do an environment check again with the script downloaded in the first step. You should get the blessing to move ahead if there are no more errors.

## Step-3: Install Longhorn Using Helm

There are multiple ways to install longhorn, but I prefer using helm. If you wish not to use helm due to some reasons, you can find other alternatives at the following link:

`https://longhorn.io/docs/1.3.0/deploy/install/`


## Step-3A: Add Longhorn Helm Repo

```
helm repo add longhorn https://charts.longhorn.io
```

"longhorn" has been added to your repositories

## Step-3B: Update The Helm Repo To Reflect The Latest Changes

```
helm repo update
```
`
Hang tight while we grab the latest from your chart repositories...
...Successfully got an update from the "longhorn" chart repository
...Successfully got an update from the "falcosecurity" chart repository
...Successfully got an update from the "fluent" chart repository
...Successfully got an update from the "armo" chart repository
...Successfully got an update from the "elastic" chart repository
...Successfully got an update from the "jetstack" chart repository
...Successfully got an update from the "jenkinsci" chart repository
...Successfully got an update from the "bitnami" chart repository
...Successfully got an update from the "deliveryhero" chart repository
Update Complete. ⎈Happy Helming!⎈
`

```
helm search repo longhorn  --max-col-width 80
```

```
NAME             	CHART VERSION	APP VERSION	DESCRIPTION                                                   
longhorn/longhorn	1.3.0        	v1.3.0     	Longhorn is a distributed block storage system for Kubernetes.
```

## Step-3C: Customization As Per My Environment, Tweak As Per Your Environment

```
helm show  values longhorn/longhorn > longhorn_values.yml
```

`I will make UI service as NodePort type over port 30090`

To exclude the controller node from longhorn installation, I will taint the controller node using the below command (in my case, it was already tainted).
Alternatively, you can set the labels for each node and leverage the node selector in values.yml to exclude the installation.

```
kubectl taint node kube-controller-1  node-role.kubernetes.io/master=true:NoSchedule
```


Following are the few crucial attributes of the values.yml worth highlighting; you may skip making modifications to any of these values if you want to proceed with default values. However, there are many more attributes like resources request and limits in the value.yml, which you may find interesting for your environment. Feel free to update those as per your requirements. you can use helm upgrade to tweak the values after the upgrade. OR modify the things from the dashboard, I would prefer using helm upgrade to keep things unform and easy to track via code.

## Attribute	

By default, the UI of longhorn will be of ClusterIP, which is accessible via port-forwarding. If you wish to make it NodePort or anything else, this is the attribute you may change.	

```
service:
ui:
type: NodePort
nodePort: 30090
```

The values on the right column: make longhorn the default storage class FS type set to ext4, The desired replica count to 3. Reclaim Policy to delete. If you wish to update any values, you can update the file.	

```
persistence:
defaultClass: true
defaultFsType: ext4
defaultClassReplicaCount: 3
defaultDataLocality: disabled
reclaimPolicy: Delete
```

Ingress can be enabled, but for that, there are additional fields that need to be configured. Like TLS, hostname, etc.	ingress:

```
enabled: false
```

Node selector may be used to install longhorn selectively. I have used taint to prevent touching the controller node. But you can further customize the behavior here.	longhornManager:

```
nodeSelector: {}
longhornDriver:
nodeSelector: {}
longhornUI:
nodeSelector: {}
```

## Step-3D: Perform Helm Install With Your Values.Yml

```
helm install longhorn longhorn/longhorn --namespace longhorn-system --create-namespace -f longhorn_values.yml
```

## Step-4: Validate That Installation Is Completed

Run the below command to dump the status of all the pods, services, and deployments running in the longhorn-system namespace. All of the pods should be in a Running and READY state.

```
kubectl get pod -n longhorn-system 
kubectl get deployments.apps -n longhorn-system 
kubectl get daemonsets.apps -n longhorn-system
```

`notice the longhorn-frontend service is of type NodePort and listning over 30090`

```kubectl get svc -n longhorn-system```

` 
NAME                          TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
csi-attacher                  ClusterIP   10.233.15.100   <none>        12345/TCP      11m
csi-provisioner               ClusterIP   10.233.26.14    <none>        12345/TCP      11m
csi-resizer                   ClusterIP   10.233.44.193   <none>        12345/TCP      11m
csi-snapshotter               ClusterIP   10.233.46.8     <none>        12345/TCP      11m
longhorn-admission-webhook    ClusterIP   10.233.33.185   <none>        9443/TCP       11m
longhorn-backend              ClusterIP   10.233.13.132   <none>        9500/TCP       11m
longhorn-conversion-webhook   ClusterIP   10.233.34.138   <none>        9443/TCP       11m
longhorn-engine-manager       ClusterIP   None            <none>        <none>         11m
longhorn-frontend             NodePort    10.233.1.121    <none>        80:30090/TCP   11m
longhorn-replica-manager      ClusterIP   None            <none>        <none>         11m
`

It would be best if you also verified that a bunch of CRD is created in the cluster.

```
kubectl  get crd -owide|grep -i longhorn
backingimagedatasources.longhorn.io                   2022-06-15T21:23:00Z
backingimagemanagers.longhorn.io                      2022-06-15T21:23:00Z
backingimages.longhorn.io                             2022-06-15T21:23:00Z
backups.longhorn.io                                   2022-06-15T21:23:00Z
backuptargets.longhorn.io                             2022-06-15T21:23:00Z
backupvolumes.longhorn.io                             2022-06-15T21:23:00Z
engineimages.longhorn.io                              2022-06-15T21:23:00Z
engines.longhorn.io                                   2022-06-15T21:23:00Z
instancemanagers.longhorn.io                          2022-06-15T21:23:00Z
nodes.longhorn.io                                     2022-06-15T21:23:00Z
orphans.longhorn.io                                   2022-06-15T21:23:00Z
recurringjobs.longhorn.io                             2022-06-15T21:23:00Z
replicas.longhorn.io                                  2022-06-15T21:23:00Z
settings.longhorn.io                                  2022-06-15T21:23:00Z
sharemanagers.longhorn.io                             2022-06-15T21:23:00Z
snapshots.longhorn.io                                 2022-06-15T21:23:00Z
volumes.longhorn.io                                   2022-06-15T21:23:00Z
```

Note that a new storage class called longhorn is created and set to the default storage class.

```
kubectl  get sc
NAME                 PROVISIONER          RECLAIMPOLICY   VOLUMEBINDINGMODE   ALLOWVOLUMEEXPANSION   AGE
longhorn (default)   driver.longhorn.io   Delete          Immediate           true                   49m
```

Installation is completed, Proceed with the below tests if you wish to validate your longhorn deployment or you are doing this activity for learning.

## TEST-1: Validate Dashboard Access

We should be able to access the frontend-ui/dashboard using any node-IP and configured port in values.yml. Using the dashboard is optional if you have already configured the values.yml properly. However, you can view the stats and modify the attributes in the values.yml from dashboard settings.

Until now, we have verified that longhorn is running and all the volumes are schedulable.


Longhorn dashboard using NodePort, showing three nodes used for replication.

Longhorn dashboard: Showing the nodes’ status and usage in each node.

## TEST-2: Validate The Automatic Volume Creation By Creating PVC And POD.

Create the PVC called “myclaim” notice we have not used any assigning any storage class here. We want the default storage class to take charge of this PV claim.

```
cat << EOF | kubectl create -f -
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: myclaim
spec:
  accessModes:
    - ReadWriteMany
  volumeMode: Filesystem
  resources:
    requests:
      storage: 2Gi
EOF
```

Validate that PVC is created by longhorn storage class

```
kubectl get pvc
NAME      STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   AGE
myclaim   Bound    pvc-69c38b34-81f0-49d8-a0c0-9382d76b3516   2Gi        RWO            longhorn       4m31s
```

Now create a pod using the above PVC called myclaim. Carefully note the volumeMount is used as /var/foo/.

```
cat << EOF |kubectl create -f -
apiVersion: v1
kind: Pod
metadata:
  name: mypod
spec:
  containers:
    - name: myfrontend
      image: nginx
      volumeMounts:
      - mountPath: "/var/foo/"
        name: mypd
  volumes:
    - name: mypd
      persistentVolumeClaim:
        claimName: myclaim
EOF
```

```
kubectl get pod -owide
NAME      READY   STATUS    RESTARTS      AGE     IP               NODE            NOMINATED NODE   READINESS GATES
mypod     1/1     Running   4 (11m ago)   4h32m   10.233.127.174   kube-worker-2   <none>           <none>
```


`#also note that the PV is automatically created`

```
kubectl get pv
NAME                                       CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS   CLAIM             STORAGECLASS   REASON   AGE
pvc-f088c357-dc84-4cae-b427-e45f7bda2687   2Gi        RWO            Delete           Bound    default/myclaim   longhorn                167m
```

The dynamic volume created by the PVC(or by storage class longhorn) is also visible in the dashboard. The snippet below shows that volume “pvc-f088c357-dc84-4cae-b427-e45f7bda2687” is attached to a pod called “mypod.” And the pod is scheduled in the Kube-worker-2 node.


## TEST-3: Validate The Resilience Of The Volume Used By Shutting Down The Node Where Pod Is Scheduled

Let’s create a deployment called “my-deployment” with the Nginx image. That deployment will use the PVC called “myclaim”

```
cat << EOF |kubectl create -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  creationTimestamp: null
  labels:
    app: my-deployment
  name: my-deployment
spec:
  replicas: 1
  selector:
    matchLabels:
      app: my-deployment
  strategy: {}
  template:
    metadata:
      creationTimestamp: null
      labels:
        app: my-deployment
    spec:
      containers:
      - image: nginx
        name: nginx
        resources: {}
        volumeMounts:
        - mountPath: "/var/foo/"
          name: mypd
      volumes:
      - name: mypd
        persistentVolumeClaim:
          claimName: myclaim
status: {}
EOF
```

Now shut down the kube-worker-2(the node where mypod pod is scheduled). The pod is scheduled on kube-worker-2.

```
kubectl get pod -owide
NAME                            READY   STATUS    RESTARTS   AGE   IP               NODE            NOMINATED NODE   READINESS GATES
my-deployment-96c4f78ff-dz2dw   1/1     Running   0          54s   10.233.127.182   kube-worker-2   <none>           <none>
```

Let’s write some dummy data to the mountPath of the volume from within the cluster. We will use this data later to verify that the data is accessible even when the scheduled node is down.

```
kubectl exec -it my-deployment-96c4f78ff-dz2dw  -- bash
```

`root@my-deployment-96c4f78ff-dz2dw:/# echo "$(date): log from the nginx container" > /var/foo/bar.log`

```
root@my-deployment-96c4f78ff-dz2dw:/# cat /var/foo/bar.log 
Thu Jun 16 21:12:47 UTC 2022: log from the nginx container
root@my-deployment-96c4f78ff-dz2dw:/# 
ssh mikec@kube-worker-2 "sudo -S shutdown now"
[sudo] password for mikec:
Connection to kube-worker-2 closed by remote host.
```

```
kubectl get node -owide
NAME                STATUS     ROLES                  AGE   VERSION   INTERNAL-IP     EXTERNAL-IP   OS-IMAGE             KERNEL-VERSION      CONTAINER-RUNTIME
kube-controller-1   Ready      control-plane,master   9d    v1.23.7   192.168.1.156   <none>        Ubuntu 20.04.3 LTS   5.4.0-117-generic   containerd://1.6.4
kube-worker-1       Ready      <none>                 9d    v1.23.7   192.168.1.157   <none>        Ubuntu 20.04.3 LTS   5.4.0-117-generic   containerd://1.6.4
kube-worker-2       NotReady   <none>                 9d    v1.23.7   192.168.1.158   <none>        Ubuntu 20.04.3 LTS   5.4.0-117-generic   containerd://1.6.4
kube-worker-3       Ready      <none>                 9d    v1.23.7   192.168.1.155   <none>        Ubuntu 20.04.3 LTS   5.4.0-117-generic   containerd://1.6.4
```

If you check the dashboard, you will find that node is down.



Once the deployment controlled will realize that the node Kube-worker-2 is down causing the pod replica to go down, it will schedule a new pod using the same volume claim. The new pod is running on the node kube-worker-3.

```
kubectl get pod -owide -w
NAME                            READY   STATUS        RESTARTS   AGE     IP               NODE            NOMINATED NODE   READINESS GATES
my-deployment-96c4f78ff-dz2dw   1/1     Terminating   0          7m57s   10.233.127.182   kube-worker-2   <none>           <none>
my-deployment-96c4f78ff-jtp94   1/1     Running       0          57s     10.233.89.161    kube-worker-3   <none>           <none>
```

Now let’s check the contents of the volume’s mountPath. You will notice that the data which we wrote earlier from the earlier pod instance is still present even when the node is shut down. This showcase the power and simplicity of the longhorn storage solution.

```
kubectl exec -it my-deployment-96c4f78ff-jtp94  -- cat /var/foo/bar.log
```

Thu Jun 16 21:12:47 UTC 2022: log from the nginx container

However, if you would open the dashboard and notice the volume state, it will be in a degraded state. The reason for the degraded state is the current replica count is not equal to the desired replica count (we set during the installation in values.yml)


