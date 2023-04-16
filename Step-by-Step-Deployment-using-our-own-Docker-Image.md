**Kubernetes Deployment from your own Dockerhub registry or private registry**


**Step 1:**

To connect your Kubernetes cluster to DockerHub, you can follow these steps:

Create a DockerHub account: If you don't already have a DockerHub account, create one at https://hub.docker.com/.

Create a DockerHub repository: Create a new repository in DockerHub to store your Docker images.

Log in to DockerHub from your Kubernetes cluster: To log in to DockerHub from your Kubernetes cluster, you can create a Kubernetes secret that contains your DockerHub credentials. Here's an example command to create a secret:

```
kubectl create secret docker-registry dockerhub \
  --docker-server=https://index.docker.io/v1/ \
  --docker-username=<DOCKERHUB-USERNAME> \
  --docker-password=<DOCKERHUB-PASSWORD> \
  --docker-email=<DOCKERHUB-EMAIL>
```

```
Replace <DOCKERHUB-USERNAME>, <DOCKERHUB-PASSWORD>, and <DOCKERHUB-EMAIL> with your DockerHub username, password, and email address, respectively.
```

**Step 2:**

After confirm connection, create the Deployment YAML

Create YAML

```
nano postgresql.yaml
```

COPY and PASTE

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgres-deployment
spec:
  selector:
    matchLabels:
      app: postgres
  replicas: 1
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
        - name: postgres
          image: <DOCKERHUB-USERNAME>/<DOCKERHUB-REPOSITORY>:<TAG>
          ports:
            - containerPort: 5432
          env:
            - name: POSTGRES_PASSWORD
              value: <POSTGRES_PASSWORD>
            - name: POSTGRES_DB
              value: <POSTGRES_DB>

---

apiVersion: v1
kind: Service
metadata:
  name: postgres-service
spec:
  selector:
    app: postgres
  ports:
    - name: postgres
      port: 5432
      targetPort: 5432
  type: LoadBalancer

```

`
Replace <DOCKERHUB-USERNAME>, <DOCKERHUB-REPOSITORY>, and <TAG> with the DockerHub username, repository name, and image tag of the PostgreSQL Docker image you want to use.
`

`
Replace <POSTGRES_PASSWORD> with your desired PostgreSQL password and <POSTGRES_DB> with the name of the PostgreSQL database you want to create.
`

*To deploy this YAML file to your Kubernetes cluster, save it to a file (e.g. postgres.yaml) and use the kubectl apply command:*

```
kubectl apply -f postgresql.yaml
```

This will create a deployment with one replica of the PostgreSQL container and a service that exposes the PostgreSQL container port (5432) using a load balancer.

You can get the external IP address of the load balancer using the kubectl get command:

```
kubectl get services postgres-service -o wide
```

This will list the details of the postgres-service service, including the external IP address of the load balancer.

Now you can use the external IP address to connect to the PostgreSQL database using the exposed port (5432).





