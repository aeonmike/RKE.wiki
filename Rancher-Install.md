# Install the Rancher Helm Chart

```
helm repo add rancher-latest https://releases.rancher.com/server-charts/latest
```
```
helm repo update
```

# Create a Namespace for Rancher

kubectl create namespace cattle-system

#  Install cert-manager

```
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.11.0/cert-manager.crds.yaml
```

# Add the Jetstack Helm repository

```
helm repo add jetstack https://charts.jetstack.io
```

# Update your local Helm chart repository cache

helm repo update

# Install the cert-manager Helm chart

```
helm install cert-manager jetstack/cert-manager --namespace cert-manager --create-namespace --version v1.11.0
```

# Once you’ve installed cert-manager, you can verify it is deployed correctly by checking the cert-manager namespace for running pods:

```
kubectl get pods --namespace cert-manager
```

```
NAME                                       READY   STATUS    RESTARTS   AGE
cert-manager-5c6866597-zw7kh               1/1     Running   0          2m
cert-manager-cainjector-577f6d9fd7-tr77l   1/1     Running   0          2m
cert-manager-webhook-787858fcdb-nlzsq      1/1     Running 
```

# Install Rancher Latest - Self Signed Cert Only

```
helm install rancher rancher-latest/rancher --namespace cattle-system --set hostname=rancher.devsecops-academe.com --set bootstrapPassword=Password 
```

```
kubectl -n cattle-system rollout status deploy/rancher
```

Waiting for deployment "rancher" rollout to finish: 0 of 3 updated replicas are available...
deployment "rancher" successfully rolled out

# Edit the Rancher Service to configure External IP address from Metal LB

```
kubectl edit svc rancher -n cattle-system
```

It will open the rancher service config YML, using VIM.

Edit the Config "ClusterIP" to "LoadBalancer"

-----------

## Rancher Install using Docker


**Using /opt/storage as persistent volume**

```
docker run -d --restart=unless-stopped -p 80:80 -p 443:443 --privileged \
-v /opt/storage:/var/lib/rancher rancher/rancher:latest 
```
```
root@clustermgmt:~# docker ps -a
```
```
CONTAINER ID        IMAGE                    COMMAND             CREATED              STATUS              PORTS                                      NAMES
cd284c432bd2        rancher/rancher:latest   "entrypoint.sh"     About a minute ago   Up 7 seconds        0.0.0.0:80->80/tcp, 0.0.0.0:443->443/tcp   optimistic_gould
```

# Check bootstrap password
```
root@clustermgmt:~# docker logs cd284c432bd2 2>&1 |grep "Bootstrap Password:"
```

```
2024/01/30 09:36:34 [INFO] Bootstrap Password: **gld6j7mhph5pdgqz2hqfwdlmf42mw9kznvbw48wwc2pqxpz9rkxct8**
```

