# K8 Scaling

![Scale](https://github.com/aeonmike/RKE/blob/0c52803e074e0f04a0b042bf9f04b1c0ae8742e6/scale_summary.png)


## Vertical Scaling

`Vertical scaling is the process of increasing the capacity of an existing resource. Examples include adding CPU or RAM to an existing virtual machine or adding storage to an existing database instance.`

Vertical scaling is simpler than horizontal because it does not require resources to be deployed in a distributed architecture the way horizontal scaling does.

The scaling dimension attributed to vertical scaling is scaling up and scaling down. Scaling up means increasing the capacity of a resource, while scaling down means reducing its capacity.

## Horizontal Scaling

`Horizontal scaling is the process of adding a resource to a set or cluster of resources. An example would be adding a virtual machine to a cluster of virtual machine clusters or adding a database to a database cluster.`

Horizontal scaling requires resources to be deployed in a distributed architecture, commonly in a cluster, so that additional resources can be added to the system. Systems that are not designed to be operated in a cluster cannot be scaled horizontally.

The scaling dimensions attributed to horizontal scaling are scaling out and scaling in. Scaling out is the operation of adding additional resources to a cluster to increase capacity. Scaling in is the operation of removing resources from a cluster to decrease capacity.


-------------------

# Horizontal Scaling Example

First, we need to edit the deployment configuration to increase the number of replicas. We can do this using the kubectl scale command:

```
kubectl scale deployment my-app --replicas=3
```

This command will increase the number of replicas of the my-app deployment to 3.

Next, we can use kubectl get pods to see the status of the new pods that have been created:

```
kubectl get pods
```

This command will show us the status of all the pods in the my-app deployment, including the new replicas.

If we want to verify that our application is actually being scaled horizontally, we can simulate a high traffic load using a tool like Apache JMeter, or by simply sending a lot of HTTP requests to the application. As we do this, we should see Kubernetes automatically create more replicas to handle the increased traffic.

Finally, once we're satisfied with the new scale of our deployment, we can use the kubectl scale command again to decrease the number of replicas if necessary:

```
kubectl scale deployment my-app --replicas=1
```

This command will decrease the number of replicas of the my-app deployment back down to 1.

Horizontal scaling in Kubernetes is a powerful feature that allows you to easily scale your applications up or down to handle changing traffic loads. By increasing the number of replicas of your application, you can distribute the load across multiple instances, improving performance and availability.

---------------------

# Vertical Scaling Example


First, we need to edit the deployment configuration to increase the resource limits for each container. We can do this using the kubectl edit command:

```
kubectl edit deployment my-app
```

`This command will open the deployment configuration in an editor.`

In the editor, we can add or modify the resources section to specify the new resource limits. For example, we might increase the CPU limit from 0.5 to 1.0 and the memory limit from 256Mi to 512Mi:

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
      - name: my-app
        image: my-image:latest
        resources:
          limits:
            cpu: "1.0"
            memory: "512Mi"
```

`After making the changes, save and exit the editor.`

`Once we've saved the updated configuration, Kubernetes will automatically update the running containers to apply the new resource limits.`

We can verify that the changes were applied by using kubectl describe to view the details of the container:

```
kubectl describe pod <POD_NAME>
```

```
kubectl describe pod my-app
```

This command will show us the details of the specified pod, including the new resource limits.

Vertical scaling in Kubernetes allows you to increase the resources available to each container, which can improve performance and handle more traffic. By modifying the resource limits in your deployment configuration, you can quickly and easily scale your application up or down as needed.