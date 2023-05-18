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
 helm upgrade -i rancher rancher-latest/rancher --create-namespace --namespace cattle-system --set hostname=rancher.devsecops-academe.com --set bootstrapPassword=Devsecops#2023 --set replicas=3 --set ingress.tls.source=letsEncrypt --set letsEncrypt.email=mike.cabalin@gmail.com
```


Run the following command to check the cattle-system namespace for running pods to verify that the namespace is deployed correctly:

```
kubectl get all –n cattle-system
```

Result: Rancher is up and running.

```
kubectl get pods --namespace cert-manager
  NAME                                      READY   STATUS    RESTARTS   AGE
  cert-manager-56b686b465-hlt8s             1/1     Running   0          25s
  cert-manager-cainjector-75c94654d-rc4g8   1/1     Running   0          25s
  cert-manager-webhook-69bd5c9d75-9nvvs     1/1     Running   0          25s
```

```
kubectl -n cattle-system rollout status deploy/rancher
```

```
kubectl -n cattle-system get deploy rancher
  NAME      DESIRED   CURRENT   UP-TO-DATE   AVAILABLE   AGE
  rancher   3         3         3            3           3m
```
  
## Check Running Service

```
kubectl get svc -n cattle-system
  NAME              TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)          AGE
  rancher           ClusterIP   10.100.77.253   <none>        80/TCP,443/TCP   5m37s
  rancher-webhook   ClusterIP   10.100.168.69   <none>        443/TCP          2m57s
  webhook-service   ClusterIP   10.100.88.79    <none>        443/TCP          2m57s
```

**Update the Type to LoadBalancer from ClusterIP for service rancher.**

```
kubectl edit svc rancher -n cattle-system
```

service/rancher edited

```
kubectl get svc -n cattle-system
```


Go to https://rancher.devsecops-academe.com to access the UI

## Restarting Pods rollout

kubectl -n cattle-system rollout restart deploy/rancher


