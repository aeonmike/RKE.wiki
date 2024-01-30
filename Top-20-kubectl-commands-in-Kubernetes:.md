Top 20 kubectl commands in Kubernetes:

List all Pods in the current namespace:

kubectl get pods

List all Deployments in the current namespace:

bash
Copy code
kubectl get deployments
List all Services in the current namespace:

bash
Copy code
kubectl get services
List all Nodes in the cluster:

bash
Copy code
kubectl get nodes
List all PersistentVolumes:

bash
Copy code
kubectl get pv
List all PersistentVolumeClaims in the current namespace:

bash
Copy code
kubectl get pvc
Get detailed information about a Pod:

bash
Copy code
kubectl describe pod <pod-name>
Get detailed information about a Deployment:

bash
Copy code
kubectl describe deployment <deployment-name>
Get logs from a Pod:

bash
Copy code
kubectl logs <pod-name>
Execute a command in a running Pod:

bash
Copy code
kubectl exec -it <pod-name> -- /bin/sh
Create or apply a resource from a YAML file:

bash
Copy code
kubectl apply -f <filename.yaml>
Delete a resource by name:

bash
Copy code
kubectl delete <resource-type> <resource-name>
Scale a Deployment to a specific number of replicas:

bash
Copy code
kubectl scale deployment <deployment-name> --replicas=<num-replicas>
Expose a service using NodePort:

bash
Copy code
kubectl expose deployment <deployment-name> --type=NodePort --port=<port>
Get the status of a resource in real-time:

bash
Copy code
kubectl get events --watch
Edit a resource in your default editor:

bash
Copy code
kubectl edit <resource-type> <resource-name>
Create a ConfigMap from key-value pairs:

bash
Copy code
kubectl create configmap <configmap-name> --from-literal=key1=value1 --from-literal=key2=value2
Get information about API resources supported by the server:

bash
Copy code
kubectl api-resources
List all roles and role bindings in a namespace:

bash
Copy code
kubectl get roles,rolebindings
Get the usage of resources in a namespace:

bash
Copy code
kubectl top pod
Feel free to customize these commands based on your specific use cases and requirements. The kubectl command is versatile, and you can explore various options and flags to suit your needs.