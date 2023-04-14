# Deploy MetalLB

On our cluster manager node. clone github repo: https://github.com/aeonmike/RKE/

**ENSURE**

```
kubectl is connected to our cluster and git must be installed on our system
```

**Run**

1. 
```
git clone git@github.com:aeonmike/RKE.git
```

2.
```
{
cd RKE
kubectl create namespace metallb-system
kubectl config set-context --namespace  metallb-system --current
kubectl apply -f Metal_LB.yaml
}
```
# First install only

```
kubectl create secret generic -n metallb-system memberlist --from-literal=secretkey="$(openssl rand -base64 128)"
```

On your baremetal servers, identify the IP network that MetalLB will be able to allocate addresses from, on my RKE LAB
172.16.16.10-172.16.16.99

on the github REPO we have: ip_address_pool.yaml

```
The ConfigMap above tells MetalLB to allocate IP address from 172.16.16.10-172.16.16.99
```

RUN

```
kubectl apply -f ip_address_pool.yaml
```

**Edit ip_address_pool.yaml depending on your network layout**

# Create a Deployment

```
kubctl apply -f nginx_deploy.yaml
```

# Expose the Deployment as type LoadBalancer

**type=Loadbalancer states we use our "Metal LB IP Address pool"**

```
kubctl expose deploy nginx-web  --type=LoadBalancer
```

Check that MetalLB allocated an external IP from the range we specified in the ConfigMap


RUN

```
kubectl get svc -o wide
```

`
NAME        TYPE           CLUSTER-IP     EXTERNAL-IP     PORT(S)          AGE   SELECTOR
nginx-web   LoadBalancer   10.xx.xx.xx   172.16.16.10   8080:30486/TCP   12h   app=nginx-web
`

From any of your baremetal servers, access the service via the external IP

```
curl  172.16.16.10:8080
```

Hello, world!
Version: 1.0.0
Hostname: nginx-web-7675865c58-b5lfw

# Installing our Persistent Storage

# Overview of Longhorn

**LONGHORN - Longhorn is a lightweight, reliable and easy-to-use distributed block storage system for Kubernetes. Longhorn is free, open source software. Originally developed by Rancher Labs, it is now being developed as a sandbox project of the Cloud Native Computing Foundation.**

RUN to install Longhorn
```
kubectl apply -f longhorn_storage.yaml
kubectl apply -f storage_class.yaml
kubectl patch storageclass longhorn  -p '{"metadata": {"annotations": {"storageclass.kubernetes.io/is-default-class": "true"}}}'
```

# Check Status

Calico NetworkPolicies and IPAM

```
calicoctl ipam show
```

+----------+----------------+-----------+------------+--------------+
| GROUPING |      CIDR      | IPS TOTAL | IPS IN USE |   IPS FREE   |
+----------+----------------+-----------+------------+--------------+
| IP Pool  | 172.16.16.0/24 |     65536 | 0 (0%)     | 65536 (100%) |
+----------+----------------+-----------+------------+--------------+

# Get Nodes

```
calicoctl get nodes
```
