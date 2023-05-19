## Create a Kubernetes secret with your DockerHub credentials:

```
kubectl create secret docker-registry <SECRET_NAME> \
--docker-server=<your-registry-server> \
--docker-username=<DOCKERHUB_USERNAME> \
--docker-password=<DOCKERHUB_PASSWORD> \
--docker-email=<DOCKERHUB_EMAIL>
```

Note: --docker-server= **docker.io**

sample

```
kubectl create secret docker-registry mydockerhub \
--docker-server=https://index.docker.io/v1/ \
--docker-username=mikejc30 \
--docker-password='YourStrongPassword' \
--docker-email=mike.cabalin@gmail.com
```


same CLI

```
kubectl create secret docker-registry regcred --docker-server=<your-registry-server> --docker-username=<your-name> --docker-password=<your-pword> --docker-email=<your-email>
```
--------------

#Using Bash Script

```
nano dockerhub.sh
```

```
#!/bin/bash

#Step1

for ns in $(kubectl get namespaces |grep -v NAME|awk '{print $1}')
do
   kubectl create secret docker-registry mydockerhub\
       --docker-username=mikejc30 \
       --docker-password='MyDockerHubPassword' -n $ns
done


#Patch all the dynamic service accounts in all the 
#namespaces with the secret you created in step 1

for ns in $(kubectl get namespaces|grep -v NAME|awk '{print $1}')
do
        for sa in $(kubectl -n $ns get sa|grep -v SECRETS|awk '{print $1}')
        do
           kubectl patch serviceaccount $sa -p '{"imagePullSecrets": [{"name": "mydockerhub"}]}' -n $ns
           if [ $? -eq 0 ]; then
                echo $ns $sa patched
           else
                echo Error patching $ns $sa
           fi
        done
done
```

**Replace <SECRET_NAME>, <DOCKERHUB_USERNAME>, <DOCKERHUB_PASSWORD>, and <DOCKERHUB_EMAIL> with your own values.**

## Verify that the secret was created:

```
kubectl get secret <SECRET_NAME> --output=yaml
```

This command should output the YAML representation of the secret you just created.

Add the secret to your Kubernetes deployment configuration:

`nano deployment.yaml`

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
spec:
  replicas: 1
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
      - name: myapp
        image: myimage:latest
      imagePullSecrets:
      - name: <SECRET_NAME>
```

**Replace <SECRET_NAME> with the name of the secret you created in step 1.**

## Apply the deployment configuration:

kubectl apply -f <DEPLOYMENT_FILE>

Replace <DEPLOYMENT_FILE> with the path to your deployment configuration file.

After these steps, your Kubernetes deployment will be able to authenticate with DockerHub using the secret you created, and will be able to pull Docker images from your DockerHub account.


