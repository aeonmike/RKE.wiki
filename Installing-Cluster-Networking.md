# MetalLB Installed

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
