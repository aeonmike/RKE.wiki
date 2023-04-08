To install ArgoCD in a Rancher cluster, you can follow these general steps:

1. First, create a Kubernetes namespace where ArgoCD will be installed:
```
kubectl create namespace argocd
```

2. Next, install ArgoCD by applying the YAML manifest file provided by the ArgoCD project:

```
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

This will create all the necessary Kubernetes resources (deployments, services, etc.) for ArgoCD to run.


3. After ArgoCD is installed, you need to expose its web UI and API to the outside world. You can do this by creating a Kubernetes service of type LoadBalancer:

```
kubectl create -n argocd service loadbalancer argocd-server --tcp=8080:8080
```

This will create a load balancer service that exposes the ArgoCD web UI and API on port 8080.

Finally, you can access the ArgoCD web UI by navigating to the IP address of the load balancer service in your web browser. You can find the IP address of the service by running:

```
kubectl get -n argocd service argocd-server
```

This will display the external IP address of the load balancer service.

That's it! You should now have ArgoCD up and running in your Rancher cluster. From here, you can use the ArgoCD UI or API to manage your cluster's applications and deployments.