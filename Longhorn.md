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