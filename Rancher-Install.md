# Rancher Install

```
 helm repo add rancher-latest https://releases.rancher.com/server-charts/latest
 helm repo add jetstack https://charts.jetstack.io
```
 
Quick note about Rancher. Rancher needs jetstack/cert-manager to create the self signed TLS certificates. We need to install it with the Custom Resource Definition (CRD). Please pay attention to the helm install for Rancher. The URL will need to be changed to fit your FQDN. Also notice I am setting the bootstrapPassword and replicas. This allows us to skip a step later. 


# Add the cert-manager CRD

```
 kubectl apply -f https://github.com/jetstack/cert-manager/releases/download/v1.6.1/cert-manager.crds.yaml
```

# Helm install jetstack

```
helm upgrade -i cert-manager jetstack/cert-manager --namespace cert-manager --create-namespace
```

# Helm install rancher

```
 helm upgrade -i rancher rancher-latest/rancher --create-namespace --namespace cattle-system --set hostname=rancher.devsecops-academe.com --set bootstrapPassword=Devsecops#2023 --set replicas=1
```

---------

Option 2: Long version

1. Run the following command to add the Helm chart repository that contains charts to install Rancher:

```
helm repo add rancher-latest https://releases.rancher.com/server-charts/latest
helm repo update
```

2. Run the following command to create a namespace for SUSE Rancher as cattle-system:

```
kubectl create ns cattle-system
```

**Option 1:**
`Self Signed-Certificate`

```
helm install rancher rancher-latest/rancher \
  --namespace cattle-system \
  --set hostname=rancher.my.org
```

**Option 2:**

`Using LetsEncrypt Free SSL Certificate`

```
helm install rancher rancher-latest/rancher \
  --namespace cattle-system \
  --set hostname=rancher.my.org \
  --set ingress.tls.source=letsEncrypt \
  --set letsEncrypt.email=me@example.org
```

**Option 3:**
`Using SSL Certificate from file`

```
helm install rancher rancher-latest/rancher \
  --namespace cattle-system \
  --set hostname=rancher.my.org \
  --set ingress.tls.source=secret
```
Browse to https://rancher.devsecops-academe.com
 
Run the following command to check the cattle-system namespace for running pods to verify that the namespace is deployed correctly:

```
kubectl get pods –-namespace cattle-system
```

Result: Rancher is up and running.

11. Go to https://rancher.devsecops-academe.com to access the UI

------------------

Note: If you have not install docker

RUN this compound CLI

```
{
sudo apt update
sudo apt install apt-transport-https ca-certificates curl software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
apt-cache policy docker-ce
sudo apt install docker-ce
sudo usermod -aG docker ${USER}
}
```

# Using stable version 2.0
Stable Rancher Version
2.6.2
2.5.12
v2.5.7

```
docker run -d --name=rancher-server --restart=unless-stopped -p 80:80 -p 443:443 --privileged rancher/rancher:v2.0.5
```


```
docker run -d --name=rancher-server --restart=unless-stopped -p 80:80 -p 443:443 --privileged rancher/rancher:v2.5.7
```

# if using a rancher latest/stable

`LATEST`

```
docker run -d --name=rancher-devops --restart=unless-stopped -p 80:80 -p 443:443 --privileged rancher/rancher:latest
```

`STABLE`

```
docker run -d --name=rancher-devops --restart=unless-stopped -p 80:80 -p 443:443 --privileged rancher/rancher:stable
```

CHECK running Docker

```
docker ps -a
```

```
docker ps -a
CONTAINER ID   IMAGE                    COMMAND           CREATED              STATUS              PORTS                                      NAMES
c22694f57387   rancher/rancher:latest   "entrypoint.sh"   About a minute ago   Up About a minute   0.0.0.0:80->80/tcp, 0.0.0.0:443->443/tcp   rancher-server
```

on docker container-id "change"

```
docker logs  c22694f57387  2>&1 | grep "Bootstrap Password:"
```

2023/04/09 08:06:59 [INFO] Bootstrap Password: **mr5kc5vkn2pcrkt2n28ptplgqlbpgmmqn9d5mrx5ft8czdk6rq8jg5**



# Run Rancher with Letsencrypt

* First create a port forwarding in your firewall to the rancher server : 80, 443

* Purchase a valid domain 

* On your Linux Server install docker and ensure it can access the WWW

```
docker run -d --name=rancher-server --restart=unless-stopped -p 80:80 -p 443:443 --privileged rancher/rancher:latest --acme-domain rancher.devsecops-academe.com
```

-----------

# Delete cluster on nodes

```
docker rm -vf $(docker ps -aq)
```

# Check cluster health

```
kubectl get --raw='/readyz?verbose'
```

```
kubectl get cs -o wide
```

---

`
Troubleshooting Issues
`

```
**STATUS: TERMINATING**
sample namespace: cattle-system
```

```
kubectl get namespace "cattle-system" -o json \
  | tr -d "\n" | sed "s/\"finalizers\": \[[^]]\+\]/\"finalizers\": []/" \
  | kubectl replace --raw /api/v1/namespaces/cattle-system/finalize -f -
```

# Delete all un-used Docker images

docker system prune -a