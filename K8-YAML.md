# Kubectl YAML Dry Run Examples

Let’s look at the examples to generate YAML using a dry run and write it to an output file.

## Create Pod YAML

Create a pod YAML named myapp which uses image nginx:latest.

```
kubectl run mypod --image=nginx:latest \
            --labels type=web \
            --dry-run=client -o yaml > mypod.yaml
```

This will create mypod.yaml

## Create a Pod service YAML

Generate YAML for a Pod Service that exposes a NodePort. This will only work if you have a running pod.

```
kubectl expose pod mypod \
    --port=80 \
    --name mypod-service \
    --type=NodePort \
    --dry-run=client -o yaml > mypod-service.yaml
```

This will create mypod-service.yaml

## Create NodePort Service YAML

Create a service type nodeport with port 30001 with service to pod TCP port mapping on port 80.

```
kubectl create service nodeport mypod \
    --tcp=80:80 \
    --node-port=30001 \
    --dry-run=client -o yaml > mypod-service.yaml
```



## Create Deployment YAML

Create a deployment named mydeployment with image Nginx

```
kubectl create deployment mydeployment \
    --image=nginx:latest \
    --dry-run=client -o yaml > mydeployment.yaml
```


## Create Deployment Service YAML

Create a NodePort service YAML for deployment mydeployment with service port 8080

```
kubectl expose deployment mydeployment \
    --type=NodePort \
    --port=8080 \
    --name=mydeployment-service \
    --dry-run=client -o yaml > mydeployment-service.yaml
```

## Create Job YAML

Crate job named myjob with nginx image.

```
kubectl create job myjob \
    --image=nginx:latest \
    --dry-run=client -o yaml
```

## Create Cronjob YAML


Create a cronjob named mycronjob with nginx image and a corn schedule.

```
kubectl create cj mycronjob \
    --image=nginx:latest \
    --schedule="* * * * *" \
    --dry-run=client -o yaml
```

I have given generic YAML examples. You can further change parameters and use them as per your requirements.