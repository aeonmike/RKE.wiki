
**In the context of Kubernetes, stateful and stateless applications refer to different types of workloads or services that can be deployed and managed within a Kubernetes cluster.**

## Stateless Applications:

Stateless applications are designed in such a way that they do not rely on storing or maintaining persistent data on the local instance where they are running. These applications treat each request as independent and do not need to remember past interactions. Each request can be processed in isolation. Stateless applications are often scalable and can be easily replicated to handle high traffic loads or failure scenarios. Examples of stateless applications include web servers, microservices, and RESTful APIs.

## Stateful Applications:

Stateful applications, on the other hand, require persistent storage to maintain their state or data across different instances or restarts. They rely on storing and managing data in a consistent manner. Stateful applications maintain information about past interactions and require access to previous state or data to process requests correctly. Examples of stateful applications include databases, key-value stores, and file systems.

`In Kubernetes, managing stateful applications introduces additional challenges compared to stateless applications. StatefulSets, a Kubernetes resource, is used to manage stateful applications and ensure that each replica (or instance) of the application has a stable network identity and stable storage. StatefulSets provide guarantees on the order of deployment, scaling, and termination of stateful application instances, allowing for consistent and reliable data management.`


**Stateful applications often require a persistent storage solution, such as Kubernetes Persistent Volumes (PVs) and Persistent Volume Claims (PVCs), to provide durable storage that can be attached to different instances as needed.**

In summary, stateless applications do not require persistent storage and can be easily scaled and replicated, while stateful applications rely on persistent storage and require special considerations for managing their state and data across instances.


## Daemonsets Applications

In Kubernetes, a DaemonSet is a type of workload that ensures a copy of a specific pod is running on each node within a cluster. It is designed to run a single instance of a pod on every node or a subset of nodes in the cluster, rather than managing replicas like Deployments or ReplicaSets.

DaemonSets are commonly used for deploying system-level services or agents that need to be available on every node in the cluster. Some typical use cases for DaemonSets include:

* Log collectors: Agents that collect logs from node-level sources and send them to a centralized logging system.
* Monitoring agents: Components that gather metrics and monitoring data from individual nodes and expose them to a monitoring system.
* Networking components: Agents responsible for network configuration or providing network-related services on each node.
* Security agents: Tools that perform security-related tasks, such as scanning containers or managing access controls, on each node.


# Running Statefulset Applications

The StatefulSet Controller works differently than the ReplicaSet Controller. The StatefulSet Controller is aware of Persistent Volume and its Persistent Volume Claims. When a stateful application Pod becomes faulty, the StatefulSet Controller will ensure the same Persistent Volume that was used by the faulty Pod is mounted to the new Pod that replaces the faulty Pod. Pods get replaced in the process of scaling down and up as well.

The StatefulSet controller

adds Pod references to PersistentVolumeClaims (PVC)
makes the Pod sticky to a PVC
retains the Pod name even when new Pod replaces a faulty Pod
it has options to gracefully shutdown a Pod to ensure data is saved before the Pod is terminated

Let’s create a secret as shown below

```
nano mysql-secret.yml
```

```
apiVersion: v1
kind: Secret
metadata:
  name: mysql-pass
  namespace: default
type: Opaque
data:
  password: QWRtaW5AMTIzCg==
```

## Let’s create the mysql password as a secret in Kubernetes cluster

```
kubectl apply -f mysql-secret.yml
```

## Let’s create the manifest file for Persistent Volume

```
nano mysql-pv.yml
```

```
apiVersion: v1
kind: PersistentVolume
metadata:
  name: mysql-pv
  labels:
    type: local
spec:
  storageClassName: manual
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: "/mnt/data/mysql"
```

Notice the storage class is manual, this Persistent volume can satisfy any PersistentVolumeclaim whose storage class is manual and its size is less than or equal to 1Gi and the access mode is ReadWriteOnce.

## Let’s create the Persistent Volume in Kubernetes cluster

```
kubectl apply -f mysql-pv.yml
```

In a cloud environment, the cloud provider supports a default storage class. PersistentVolumeClaim that doesn’t have a storageClassName mentioned will be served by the Persistent Volumes that are marked as default. Typically, AWS uses EBS as a default storage volume, however this is configurable.

In case of bare-metal K8s setup, we need to create a Persistent Volume with storage class that matches the persistent volume claim without which the PVC will be never bound with any PV.

## Let’s now create a Persistent volume claim manifest file.

```
nano mysql-pvc.yml
```

```
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mysql-pv-claim
  labels:
    app: mysql
spec:
  storageClassName: manual
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
```

## Let’s create the PersistentVolumeClaim in our Kubernetes cluster

```
kubectl apply -f mysql-pvc.yml
```

## Let’s create a service manifest file for the mysql StatefulSet

```
nano mysql-service.yml
```

```
apiVersion: v1
kind: Service
metadata:
  name: mysql
  labels:
    app: mysql
spec:
  ports:
    - port: 3306
  selector:
    app: mysql
    tier: backend
  clusterIP: None
```

## Let’s create the service in our Kubernetes cluster

```
kubectl apply -f mysql-service.yml
```

## Let’s create the mysql StatefulSet manifest file.

```
nano mysql-statefulset.yml
```

```
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mysql
  labels:
    app: mysql
spec:
  selector:
    matchLabels:
      app: mysql
      tier: backend
  serviceName: mysql
  replicas: 2
  minReadySeconds: 10
  template:
    metadata:
      labels:
        app: mysql
        tier: backend
    spec:
      terminationGracePeriodSeconds: 10
      containers:
      - image: mysql:5.6
        name: mysql
        env:
        - name: MYSQL_ROOT_PASSWORD
          valueFrom:
            secretKeyRef:
              name: mysql-pass
              key: password
        ports:
        - containerPort: 3306
          name: mysql
        volumeMounts:
        - name: mysql-persistent-storage
          mountPath: /var/lib/mysql
      volumes:
      - name: mysql-persistent-storage
        persistentVolumeClaim:
          claimName: mysql-pv-claim
```

## Let’s create the StatefulSet into our Kubernetes cluster

```
kubectl apply -f mysql-statefulset.yml
```

## Let’s now list out all the resources we created so far

```
kubectl get statefulset,service,po,pv,pvc
```

The expected output is

```
[mikec@devsecops-academe.com ~]$ kubectl get statefulset,service,po,pv,pvc
NAME                     READY   AGE
statefulset.apps/mysql   2/2     148m
NAME                 TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)    AGE
service/kubernetes   ClusterIP   10.96.0.1    <none>        443/TCP    3h36m
service/mysql        ClusterIP   None         <none>        3306/TCP   148m
NAME          READY   STATUS    RESTARTS       AGE
pod/mysql-0   1/1     Running   0              141m
pod/mysql-1   1/1     Running   1 (139m ago)   140m
NAME                        CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS   CLAIM                    STORAGECLASS   REASON   AGE
persistentvolume/mysql-pv   1Gi        RWO            Retain           Bound    default/mysql-pv-claim   manual                  148m
NAME                                   STATUS   VOLUME     CAPACITY   ACCESS MODES   STORAGECLASS   AGE
persistentvolumeclaim/mysql-pv-claim   Bound    mysql-pv   1Gi        RWO            manual         148m
```

## Let’s observe on which nodes these mysql-0 and mysql-1 pods are running.

```
kubectl get po -o wide
```

The expected out is

```
[mikec@devsecops-academe.com ~]$ kubectl get po -o wide
NAME      READY   STATUS    RESTARTS       AGE    IP                NODE                   NOMINATED NODE   READINESS GATES
mysql-0   1/1     Running   0              146m   192.168.145.212   worker1.tektutor.org   <none>           <none>
mysql-1   1/1     Running   1 (144m ago)   145m   192.168.72.129    worker2.tektutor.org   <none>           <none>
```

Let’s now forcefully delete mysql pod and observe how the StatefulSet Controller repairs the damage. In my case, mysql-0 pod was running in worker1 node before deleting it.

```
kubectl delete pod/mysql-0
```

## Let’s see where the new Pod is scheduled after we delete the old mysql-0 Pod.

```
kubectl get po -o wide
```

The expected output is

```
[mikec@devsecops-academe.com ~]$ kubectl get po -o wide
NAME      READY   STATUS    RESTARTS       AGE    IP                NODE                   NOMINATED NODE   READINESS GATES
mysql-0   1/1     Running   0              146m   192.168.145.212   worker1.tektutor.org   <none>           <none>
mysql-1   1/1     Running   1 (144m ago)   145m   192.168.72.129    worker2.tektutor.org   <none>           <none>
```

```
[mikec@devsecops-academe.com ~]$ kubectl delete pod/mysql-0
pod "mysql-0" deleted
```

```
[mikec@devsecops-academe.com ~]$ kubectl get po -o wide
```

```
NAME      READY   STATUS              RESTARTS       AGE    IP               NODE                   NOMINATED NODE   READINESS GATES
mysql-0   0/1     ContainerCreating   0              2s     <none>           worker1.tektutor.org   <none>           <none>
mysql-1   1/1     Running             1 (148m ago)   149m   192.168.72.129   worker2.tektutor.org   <none>           <none>
```

```
[mikec@devsecops-academe.com ~]$ kubectl get po -o wide
```

```
NAME      READY   STATUS    RESTARTS       AGE    IP                NODE                   NOMINATED NODE   READINESS GATES
mysql-0   1/1     Running   0              10s    192.168.145.214   worker1.tektutor.org   <none>           <none>
mysql-1   1/1     Running   1 (148m ago)   149m   192.168.72.129    worker2.tektutor.org   <none>           <none>
```


As you can see, the new Pod name hasn’t changed. StatefulSet created a new Pod with the same Pod name mysql-0 and it is scheduled on the same node the old mysql-0 Pod was running.


# Running Stateless Applications

```
nano stateless-app-deployment.yaml
```

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-stateless-app
spec:
  replicas: 3  # Number of instances to run
  selector:
    matchLabels:
      app: my-stateless-app
  template:
    metadata:
      labels:
        app: my-stateless-app
    spec:
      containers:
      - name: my-app-container
        image: my-app-image:latest  # Replace with your container image
        ports:
        - containerPort: 80  # Port your application listens on
```

`This example creates a Deployment resource that manages three replicas of a stateless application. Each replica is created from the same container image (my-app-image:latest) and exposes port 80.`

To deploy this YAML file, save it to a file (e.g., stateless-app-deployment.yaml) and run the following command:

```
kubectl apply -f stateless-app-deployment.yaml
```

Kubernetes will create the necessary resources (e.g., pods) based on the deployment configuration, and the specified number of replicas of the stateless application will be deployed and managed within the cluster.

Remember to replace my-app-image:latest with the actual image name and version of your stateless application. You can also modify other parameters according to your specific requirements, such as resource limits, environment variables, or additional container specifications.

# Running Daemonsets Applications

```
nano daemonset-app-deployment.yaml
```

```
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: my-daemonset-app
spec:
  selector:
    matchLabels:
      app: my-daemonset-app
  template:
    metadata:
      labels:
        app: my-daemonset-app
    spec:
      containers:
      - name: my-app-container
        image: my-app-image:latest  # Replace with your container image
        ports:
        - containerPort: 80  # Port your application listens on
```

In this example, a DaemonSet resource is defined to ensure that the specified application is running on all nodes of the Kubernetes cluster. The DaemonSet creates and maintains one instance of the application container on each node.

To deploy this YAML file, save it to a file (e.g., daemonset-app-deployment.yaml) and run the following command:

```
kubectl apply -f daemonset-app-deployment.yaml
```

Kubernetes will create the necessary resources, and the specified application container will be deployed as a DaemonSet, running on each node of the cluster.

Make sure to replace my-app-image:latest with the actual image name and version of your application. You can also modify other parameters according to your specific requirements, such as resource limits, environment variables, or additional container specifications.


---------------------------------------

# EXERCISE 1A - PostgreSQL Stateful App Deployment

To deploy a stateful PostgreSQL application in Kubernetes using Longhorn PVC, you can follow these steps:

Create a PersistentVolumeClaim (PVC) YAML file (e.g., pvc.yaml) to define the storage requirements for your PostgreSQL database. Here's an example:


```
nano pvc.yaml
```

```
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
  storageClassName: longhorn
```

This YAML file requests a 10GB storage volume from Longhorn by setting the storageClassName to "longhorn".

Create a ConfigMap YAML file (e.g., configmap.yaml) to provide the PostgreSQL configuration. Here's an example:

```
nano configmap.yaml
```

```
apiVersion: v1
kind: ConfigMap
metadata:
  name: postgres-config
data:
  POSTGRES_DB: mydatabase
  POSTGRES_USER: myuser
  POSTGRES_PASSWORD: mypassword
```

This ConfigMap specifies the database name, username, and password for your PostgreSQL deployment. You can customize these values according to your requirements.

Create a StatefulSet YAML file (e.g., statefulset.yaml) to define the stateful PostgreSQL application deployment. Here's an example:

```
nano statefulset.yaml
```

```
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres-statefulset
spec:
  serviceName: postgres
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
        - name: postgres
          image: postgres:latest
          envFrom:
            - configMapRef:
                name: postgres-config
          ports:
            - containerPort: 5432
          volumeMounts:
            - name: postgres-storage
              mountPath: /var/lib/postgresql/data
  volumeClaimTemplates:
    - metadata:
        name: postgres-storage
      spec:
        accessModes:
          - ReadWriteOnce
        resources:
          requests:
            storage: 10Gi
        storageClassName: longhorn
```

* In this example, we define a StatefulSet with the name "postgres-statefulset" and a single replica. 
* The StatefulSet template specifies a PostgreSQL container that uses the postgres:latest image. 
* The environment variables are set from the postgres-config ConfigMap, which provides the database configuration. 
* The container port is set to 5432, the default PostgreSQL port. 
* The volumeClaimTemplates section defines the PVC template for the PostgreSQL data storage.

Save the changes to the YAML files.

## Apply the PVC, ConfigMap, and StatefulSet configurations by running the following command:

```
kubectl apply -f pvc.yaml -f configmap.yaml -f statefulset.yaml
```

* Kubernetes will create the PVC using Longhorn and deploy the StatefulSet with a PostgreSQL container. 
* The PostgreSQL container will use the PVC for data storage, ensuring persistence.

**Your stateful PostgreSQL application will now be deployed with Longhorn PVCs, providing persistent storage for the database.**

-------

# YAML Settings to change to set type of Deployment

# Stateless App YAML

```
apiVersion: apps/v1
**kind: Deployment**
```

# Statefulset App YAML

```
apiVersion: apps/v1
**kind: StatefulSet**
```

# Statefulset App YAML

```
apiVersion: apps/v1
**kind: DaemonSet**
```



