# Download MetalLB installation manifest

Get the latest MetalLB release tag:

```
metallb_devsecops=$(curl -s https://api.github.com/repos/metallb/metallb/releases/latest|grep tag_name|cut -d '"' -f 4|sed 's/v//')
```

To check release tag use echo command:

```
echo $metallb_devsecops
```

# Create directory where manifests will be downloaded to.

```
mkdir ~/metallb
cd ~/metallb
```

# Download MetalLB installation manifest:

```
wget https://raw.githubusercontent.com/metallb/metallb/v$metallb_devsecops/config/manifests/metallb-native.yaml
```

#Below are the components in the manifest file:

* The metallb-system/controller deployment – Cluster-wide controller that handles IP address assignments.
* The metallb-system/speaker daemonset – Component that speaks the protocol(s) of your choice to make the services reachable.
* Service accounts for both controller and speaker, along with RBAC permissions that the needed by the components to function.

# Install MetalLB Load Balancer on Kubernetes cluster

Install MetalLB in your Kubernetes cluster by apply the manifest:

```
$ kubectl apply -f metallb-native.yaml
```

```
namespace/metallb-system created
customresourcedefinition.apiextensions.k8s.io/addresspools.metallb.io created
customresourcedefinition.apiextensions.k8s.io/bfdprofiles.metallb.io created
customresourcedefinition.apiextensions.k8s.io/bgpadvertisements.metallb.io created
customresourcedefinition.apiextensions.k8s.io/bgppeers.metallb.io created
customresourcedefinition.apiextensions.k8s.io/communities.metallb.io created
customresourcedefinition.apiextensions.k8s.io/ipaddresspools.metallb.io created
customresourcedefinition.apiextensions.k8s.io/l2advertisements.metallb.io created
serviceaccount/controller created
serviceaccount/speaker created
Warning: policy/v1beta1 PodSecurityPolicy is deprecated in v1.21+, unavailable in v1.25+
podsecuritypolicy.policy/controller created
podsecuritypolicy.policy/speaker created
role.rbac.authorization.k8s.io/controller created
role.rbac.authorization.k8s.io/pod-lister created
clusterrole.rbac.authorization.k8s.io/metallb-system:controller created
clusterrole.rbac.authorization.k8s.io/metallb-system:speaker created
rolebinding.rbac.authorization.k8s.io/controller created
rolebinding.rbac.authorization.k8s.io/pod-lister created
clusterrolebinding.rbac.authorization.k8s.io/metallb-system:controller created
clusterrolebinding.rbac.authorization.k8s.io/metallb-system:speaker created
secret/webhook-server-cert created
service/webhook-service created
deployment.apps/controller created
daemonset.apps/speaker created
validatingwebhookconfiguration.admissionregistration.k8s.io/metallb-webhook-configuration created
```

# The command we executed deploys MetalLB to your Kubernetes cluster, under the metallb-system namespace.

```
watch kubectl get all -n metallb-system
kubectl get pods -n metallb-system --watch
```

Waif for everything to be in running state, then you can list running Pods:

```
$ kubectl get pods  -n metallb-system
NAME                              READY   STATUS    RESTARTS   AGE
pod/controller-5bd9496b89-fkgwc   1/1     Running   0          7m25s
pod/speaker-58282                 1/1     Running   0          7m25s
pod/speaker-bwzfz                 1/1     Running   0          7m25s
pod/speaker-q78r9                 1/1     Running   0          7m25s
pod/speaker-vv6nr                 1/1     Running   0          7m25s
```


To list all services instead, use the commands:

```
$ kubectl get all  -n metallb-system
NAME                              READY   STATUS    RESTARTS   AGE
pod/controller-5bd9496b89-fkgwc   1/1     Running   0          7m25s
pod/speaker-58282                 1/1     Running   0          7m25s
pod/speaker-bwzfz                 1/1     Running   0          7m25s
pod/speaker-q78r9                 1/1     Running   0          7m25s
pod/speaker-vv6nr                 1/1     Running   0          7m25s

NAME                      TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE
service/webhook-service   ClusterIP   10.98.112.134   <none>        443/TCP   7m25s

NAME                     DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   NODE SELECTOR            AGE
daemonset.apps/speaker   4         4         4       4            4           kubernetes.io/os=linux   7m25s

NAME                         READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/controller   1/1     1            1           7m25s

NAME                                    DESIRED   CURRENT   READY   AGE
replicaset.apps/controller-5bd9496b89   1         1         1       7m25s
```


The installation manifest does not include a configuration file required to use MetalLB. All MetalLB components are started, but will remain in idle state until you finish necessary configurations.

# Create Load Balancer services Pool of IP Addresses

MetalLB needs a pool of IP addresses to assign to the services when it gets such request. We have to instruct MetalLB to do so via the IPAddressPool CR.

Let’s create a file with configurations for the IPs that MetalLB uses to assign IPs to services. In the configuration the pool has 
IPs range 172.16.16.10-172.16.16.99

```
$ nano ~/metallb/ipaddress_pools.yaml

```

Paste value

```
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: production
  namespace: metallb-system
spec:
  addresses:
  - 172.16.16.10-172.16.16.99
```

The IP addresses can be defined by CIDR, by range, and both IPV4 and IPV6 addresses can be assigned.


```
...
spec:
  addresses:
  - 172.16.16.0/24
```

You can define multiple instances of IPAddressPoolin single definition. See example below:

```
...
spec:
  addresses:
  - 172.16.16.0/24
  - 172.20.20.30-172.20.20.50
  - fc00:f853:0ccd:e799::/124
```

## CIDR

```
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: devsecops-cidr
  namespace: metallb-system
spec:
  addresses:
  - 192.168.100.0/24
  - 192.168.200.0/24
  - 192.168.255.1-192.168.255.5
```

## RESERVE IP

```
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: decsecops-reserved
  namespace: metallb-system
spec:
  addresses:
  - 10.0.100.0/28
  autoAssign: false
```

## IP RANGES

```
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  namespace: metallb-system
  name: devsecops-range
  labels: 
    zone: local
spec:
  addresses:
  - 172.16.16.10-172.16.16.99
  - 172.16.16.180-172.16.16.254
```

Announce service IPs after creation

This is a sample configuration used to advertise all IP address pools created in the cluster.

```
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata:
  name: l2-advert
  namespace: metallb-system
```

Advertisement can also be limited to a specific Pool. In the example the limit is to the production pool.

```
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata:
  name: pool1-advert
  namespace: metallb-system
spec:
  ipAddressPools:
  - production
```

A complete configuration with both IP Address Pool and L2 advertisement is shown here.

```
$ vim ~/metallb/ipaddress_pools.yaml
```

Value

```
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: production
  namespace: metallb-system
spec:
  addresses:
  - 172.16.16.10-172.16.16.99
---
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata:
  name: l2-advert
  namespace: metallb-system
```

Apply the configuration using kubectl command:

```
$ kubectl apply -f  ~/metallb/ipaddress_pools.yaml
```

```
ipaddresspool.metallb.io/production created
l2advertisement.metallb.io/l2-advert created
```

List created IP Address Pools and Advertisements:

```
$ kubectl get ipaddresspools.metallb.io -n metallb-system
NAME         AGE
production   23s
```

```

$ kubectl get l2advertisements.metallb.io -n metallb-system
NAME        AGE
l2-advert   49s
```

Get more details using describe kubectl command option:

```
$ kubectl describe ipaddresspools.metallb.io production -n metallb-system
Name:         production
Namespace:    metallb-system
Labels:       <none>
Annotations:  <none>
API Version:  metallb.io/v1beta1
Kind:         IPAddressPool
Metadata:
  Creation Timestamp:  2022-08-03T22:49:25Z
  Generation:          1
  Managed Fields:
    API Version:  metallb.io/v1beta1
    Fields Type:  FieldsV1
    fieldsV1:
      f:metadata:
        f:annotations:
          .:
          f:kubectl.kubernetes.io/last-applied-configuration:
      f:spec:
        .:
        f:addresses:
        f:autoAssign:
        f:avoidBuggyIPs:
    Manager:         kubectl-client-side-apply
    Operation:       Update
    Time:            2022-08-03T22:49:25Z
  Resource Version:  26542
  UID:               9ef543a2-a96f-4383-893e-2cd0ea1d8cbe
Spec:
  Addresses:
    172.16.16.10-172.16.16.99
  Auto Assign:       true
  Avoid Buggy I Ps:  false
Events:              <none>
```

Deploying services that use MetalLB LoadBalancer

With the MetalLB installed and configured, we can test by creating service with spec.type set to LoadBalancer, and MetalLB will do the rest. This exposes a service externally.


MetalLB attaches informational events to the services that it’s controlling. If your LoadBalancer is misbehaving, run kubectl describe service <service name> and check the event log.

We can test with this service:

```
$ vim web-app-demo.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: web
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-server
  namespace: web
spec:
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: httpd
        image: httpd:alpine
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: web-server-service
  namespace: web
spec:
  selector:
    app: web
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
  type: LoadBalancer
```


Apply configuration manifest:

```
$ kubectl apply -f web-app-demo.yaml
namespace/web created
deployment.apps/web-server created
service/web-server-service created
```

Let’s check the IP assigned by Load Balancer to the service:

```
$ kubectl get svc -n web
NAME                 TYPE           CLUSTER-IP       EXTERNAL-IP    PORT(S)        AGE
web-server-service   LoadBalancer   10.104.209.218   172.16.16.99   80:30510/TCP   105s
```


----
# Example using kubectl

```
kubectl run my-nginx --image=nginx --replicas=2 --port=80
kubectl expose deployment my-nginx --port=80 --type=LoadBalancer
kubectl get services --watch
```


