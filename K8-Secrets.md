# Kubernetes secrets

Almost every software application is guaranteed to have some secret data. This secret data can range from database credentials to TLS certificates or access tokens to establish secure connections.

The platform you build your application on should provide a secure means for managing this secret data. This is why Kubernetes provides an object called Secret to store sensitive data you might otherwise put in a Pod specification or your application container image. 

In this article, you will learn what a Kubernetes Secret is, its built-in types, ways to create, view, decode, and edit them, and how to use them in Pods. Also, in the end, you will learn the best practices to follow when using Secrets. 

## What are Kubernetes Secrets?

In Kubernetes, a Secret is an object that contains a small amount of sensitive data such as login usernames and passwords, tokens, keys, etc. The primary purpose of Secrets is to reduce the risk of exposing sensitive data while deploying applications on Kubernetes.

To adequately explain what Kubernetes Secrets are, the following are key points about Kubernetes secrets:

You create Secrets outside of Pods — you create a Secret before any Pod can use it.

When you create a Secret, it is stored inside the Kubernetes data store (i.e., an etcd database) on the Kubernetes Control Plane. 
When creating a Secret, you specify the data and/or stringData fields. The values for all the data field keys must be base64-encoded strings. Suppose you don’t want to convert to base64. In that case, you can choose to specify the stringData field instead, which accepts arbitrary strings as values.

When creating Secrets, you are limited to a size of 1MB per Secret. This is to discourage the creation of very large secrets that could exhaust the kube-apiserver and kubelet memory. 

Also, when creating Secrets, you can mark them as immutable with immutable: true. Preventing changes to the Secret data after creation. Marking a Secret as immutable protects from accidental or unwanted updates that could cause application outages.
After creating a Secret, you inject it into a Pod either by mounting it as data volumes, exposing it as environment variables, or as imagePullSecrets. You will learn more about this later in this article.



## Types of Kubernetes Secrets

The following are several types of Kubernetes Secrets:

*Opaque Secrets: Opaque Secrets are used to store arbitrary user-defined data. Opaque is the default Secret type, meaning that when creating a Secret and you don’t specify any type, the secret will be considered Opaque.

*Service account token Secrets: You use a Service account token Secret to store a token credential that identifies a service account. It is important to note that when using this Secret type, you must ensure that the kubernetes.io/service-account.name annotation is set to an existing service account name.

*Docker config Secrets: You use a Docker config secret to store the credentials for accessing a container image registry. You use Docker config secret with one of the following type values:

```
kubernetes.io/dockercfg
kubernetes.io/dockerconfigjson
```


*Basic authentication Secret: You use this Secret type to store credentials needed for basic authentication.  When using a basic authentication Secret, the data field must contain at least one of the following keys:

```
username: the user name for authentication
password: the password or token for authentication
```


*SSH authentication secrets: You use this Secret type to store data used in SSH authentication. When using an SSH authentication, you must specify a ssh-privatekey key-value pair in the data (or stringData) field as the SSH credential to use.

*TLS secrets: You use this Secret type to store a certificate and its associated key typically used for TLS. When using a TLS secret, you must provide the tls.key and the tls.crt key in the configuration’s data (or stringData) field. 


*Bootstrap token Secrets: You use this Secret type to store bootstrap token data during the node bootstrap process. You typically create a bootstrap token Secret in the kube-system namespace and named it in the form bootstrap-token-<token-id>.
To learn more about these Secret types, check out their documentation.

## Ways to Create Kubernetes Secrets

To create Kubernetes Secrets, you can use one of the following methods:

```
Create Kubernetes Secrets using kubectl.
Create Kubernetes Secrets using a manifest file.
```

`Prerequisites`

Before you learn how to use each of the above methods, ensure you have the following prerequisites:

A Kubernetes cluster. The demos in this article were done using minikube — a single Node Kubernetes cluster.
The kubectl command-line tool configured to communicate with the cluster.

For demo purposes, the Secrets you will create below will store hypothetical credentials (username — admin and password — password) required by Pods to access a database. 

Also, create a namespace to store the demo resources for easy cleanup:

```
kubectl create namespace secrets-devsecops
```

Creating Kubernetes Secrets Using kubectl

There are two ways of providing the Secret data to kubectl when creating Secrets using Kubectl, and there are:

Providing the secret data through a file using the --from-file=<filename> tag or
Providing the literal secret data using the --from-literal=<key>=<value> tag
This article will use the file method.

It is important to note that when providing the secret data --from-literal=<key>=<value> tag, special characters such as $, \, *, =, and ! require escaping. However, you can easily escape in most shells with single quotes (‘).

To start creating a Secret with kubectl providing the Secret data from a file in any directory of your choice. Create files to store the hypothetical user credentials with the following command:

```
echo -n 'admin' > username.txt
echo -n 'password' > password.txt
```

The -n flag in the above command ensures that no newline character is added at the end of the text. This is crucial since kubectl will encode the extra newline character if present when it reads the file and turns the content into a base64 string.

After running the above commands, you can verify that the password and username were written to the file with the cat command, as in the image below.

## kubernetes secrets verify password

Now, create the Kubernetes Secret with the files using the kubectl command below:

```
kubectl create secret generic database-credentials \  
    --from-file=username.txt \ 
    --from-file=password.txt \
    --namespace=secrets-devsecops
```

The generic subcommand tells kubectl to create the Secret with Opaque type. The above command will output the following:

## kubernetes secrets Opaque type

Note: When using the above command, the key of your secret data will be the filename (username.txt and password.txt) by default.  To provide keys for the Secret data, use the following syntax --from-file=[key=]source, for example:

```
kubectl create secret generic database-credentials \
--from-file=username=username.txt \
--from-file=password=password.txt \
--namespace=secrets-devsecops
```

To verify the Secret creation, run the following command:


```
kubectl -n secrets-devsecops get secrets
```

The above command will show an output similar to the image below.


## Creating Secrets Using a Manifest File

Before you create a Secret using a manifest file, you must first decide how you want to add the Secret data using the data field and/or the stringData field.

Using the data field, you must encode the secret data using base64.  To convert the username and password to base64, run the following command:

```
echo -n 'admin' | base64
echo -n 'password' | base64
```

After running the above command, you will get an output similar to the image below. Copy the base64 values and store them as that is what you will put in your manifest file.

## kubernetes secrets base64

Now create a demo-secret.yaml manifest file using any means you prefer (text editor, vim or nano, etc.) and add the following configuration.

```
nano demo-secret.yaml
```

```
apiVersion: v1
kind: Secret
metadata:
  name: demo-secret
type: Opaque
data:
  username: YWRtaW4=
  password: cGFzc3dvcmQ=
```

In the above manifest file, the username and password values in the data field are the base64 encoded values of the original credentials. 

When using the stringData field, the manifest file will be:

```
apiVersion: v1
kind: Secret
metadata:
  name: demo-secret
type: Opaque
stringData:
  username: admin
  password: password
```

To create the Secret, run the following command:

```
kubectl -n secrets-demo apply -f demo-secret.yaml
```

To view the Secret data, you will need to decode the secret. 

## Decoding a Kubernetes Secret

To view the data of the Secret you created, run the following command:

```
kubectl -n secrets-demo get secret demo-secret -o jsonpath='{.data}'
```

After running the above commands, it will output the encoded key-value pairs of the secret data as in the image below. 

kubernetes secrets encoded key-value pairs
To decode the encoded strings, you can use the following command:

```
echo 'YWRtaW4=' | base64 --decode
echo 'cGFzc3dvcmQ=' | base64 --decode
```

## Editing a Kubernetes Secret

To edit the content of the Secret you created, run the following kubectl command:

```
kubectl -n secrets-demo edit secrets demo-secret
```

The above command will open your terminal’s default editor to allow you to update the base64 encoded Secret data in the data field as in the image below.

## Editing kubernetes secrets - immutable

Note: It is important to note that when you set a `Secret as immutable upon creation, you can’t edit it`. Nonetheless, you can edit any existing mutable Secret to make it immutable by adding immutable: true in the manifest file like the following:


```
apiVersion: v1
kind: Secret
metadata:
  ...
data:
  ...
immutable: true
```

## How to Use Kubernetes Secrets

The following are the three main ways a Pod can use a Secret:

*As container environment variables 
*As files in a volume mounted on one or more of its containers.
*By the kubelet when pulling images for the Pod — imagePullSecrets.


-------------

## Exercise deploy postgresql using Kubernetes secrets

To use a Kubernetes Secret in a PostgreSQL deployment, you can follow these steps:

Create a Secret manifest file, for example, postgresql-secret.yaml, to define the credentials for PostgreSQL. Here's an example:

```
nano postgresql-secret.yaml
```

```
apiVersion: v1
kind: Secret
metadata:
  name: postgresql-secret
type: Opaque
data:
  POSTGRES_DB: base64-encoded-value
  POSTGRES_USER: base64-encoded-value
  POSTGRES_PASSWORD: base64-encoded-value
```

Replace base64-encoded-value with the base64-encoded values for your PostgreSQL database name, username, and password. You can encode the values using the echo command and the -n flag to avoid adding a newline character:

Run in Linux Terminal
```
echo -n "your_database_name" | base64
echo -n "your_username" | base64
echo -n "your_password" | base64
```

Note: To generate a strong password we can install pwgen in linux

```
apt install pwgen
```

Then we can generate 16 alpha-numeric password with Capital word using the CLI below

```
root@clustermgr:~# pwgen -cycC 16
uuwo[ga+fie6Uil6 ieyee}kahv5Eisho ietahj8eiw:eiX5e onu8eiQu~eiZohw9
aethu.wae2aeH>ae goolei7Cae8Ji-yi oigeit3Rox0Doh&c Thon_eeYaif0ceef
ahph1va+r1AibeeW Eig(aikoh]cee4oh gaese}e4It%aiH2e Chei_doong5ta1oo
ceeThoo4Eime:mie vaoCi?H@ai`V4pha tho3Aifae\mieph1 Kaefai0aw!ei!kei
phozahzoh1Heosh} koo:r2ohWai5uZoo uu5eu6xahzee+tiK Ba[quohch9oop5ie
ahdieKet4eelee&x ie]Xoh)ro3paim.o thei[S5phit=ei/h noo0ied4dee|Teeg
ua}c,ah7Fu0aeyoh Ainoh(sheel6hohr veichah7ooM7mi|j aeC6qua?n\ae4hoo
aeCi;ucuNg6la4ei Beithahve8Choh$g Eif2Vieng7lie%Pi saeh=iequie,yuP7
ha]a5rou@Sai\wi9 Ohga{abieLu5chi4 dahchoh8ohY0yei> Vi_i`th)uH2airae
eL0Toh0aem:eePh{ aht8vah`z5eaH4ai iyaBie8oza!h-ei% too3Ucoh~r1ooquo
ohpahD%aGo0zi(qu jah~R6chaeThai>b un0eik*iFiin1moo Eez5eil%ahth5moh
oXoh5ahr;ee`gee5 oonera2Teica<uke Eazahgh{ahsoh]B8 eisa}c4Phaa<xohG
thei0ohD8iset'oh ubuo3Oqu+oh6xait yai8vuong:izie3O Beshe2aesh^io9ba
aipi?eQu_ux7eeco Eek2gaip7Tii=j{e eiDee2jie`m9ie$t uj?ai3neegae4Pha
ain.aBoi,Y5veng} dohP;iw5Do9tew4u Thee\hu1geexeiZa fie9neg+eibie|Z5
beo1Ahfeifaeph:o aigh;oo7eeK9ieh% Teed4ei8suh!ahvu soo"TheiCe6ahu}g
Jei2Ieba$o7fae7e hoo4thaijae=G+oh Laeph)axie7Phain IGh3shoo$yee8iev
ap9Xo5yaex-a0eic uu0wae9ieV6Eep@a Eib8gee0dee=xuH5 iez/aeTh5ooPiep1
moht/uicee5ohYoK kahboh{looG9roo1 beif9Ohgh+as4ine quee&y4aeyaTeej6
ahjeP2shi)g8oph` fe9Xo-quaosoochi aG8eo}lieh0chu6y eij4Lue5eej7iep]
```


```
echo -n "Devsecops" | base64
echo -n "d3v4dmin" | base64
echo -n "uuwo[ga+fie6Uil6" | base64
```

```
root@clustermgr:~# echo -n "Devsecops" | base64
RGV2c2Vjb3Bz
root@clustermgr:~# echo -n "d3v4dmin" | base64
ZDN2NGRtaW4=
root@clustermgr:~# echo -n "uuwo[ga+fie6Uil6" | base64
dXV3b1tnYStmaWU2VWlsNg==
```

```
nano postgresql-secret.yaml
```

```
apiVersion: v1
kind: Secret
metadata:
  name: postgresql-secret
type: Opaque
data:
  POSTGRES_DB: RGV2c2Vjb3Bz
  POSTGRES_USER: ZDN2NGRtaW4=
  POSTGRES_PASSWORD: dXV3b1tnYStmaWU2VWlsNg==
```

## Apply the Secret:

```
kubectl apply -f postgresql-secret.yaml
```

Update your PostgreSQL Deployment manifest file (postgresql-deployment.yaml) to use the Secret. Modify the env section to reference the Secret values:

```
nano postgresql-deployment.yaml
```


```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgresql
spec:
  replicas: 1
  selector:
    matchLabels:
      app: postgresql
  template:
    metadata:
      labels:
        app: postgresql
    spec:
      containers:
        - name: postgresql
          image: postgres:latest
          ports:
            - containerPort: 5432
          env:
            - name: POSTGRES_DB
              valueFrom:
                secretKeyRef:
                  name: postgresql-secret
                  key: POSTGRES_DB
            - name: POSTGRES_USER
              valueFrom:
                secretKeyRef:
                  name: postgresql-secret
                  key: POSTGRES_USER
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: postgresql-secret
                  key: POSTGRES_PASSWORD
          volumeMounts:
            - name: postgresql-data
              mountPath: /var/lib/postgresql/data
      volumes:
        - name: postgresql-data
          persistentVolumeClaim:
            claimName: postgresql-pvc
```

# Creating PVC Exercise

To deploy PostgreSQL using Longhorn Persistent Volumes (PV) in a Kubernetes cluster, follow these steps:

* Ensure that you have a Kubernetes cluster up and running and have Longhorn installed. You can install Longhorn by following their official documentation.
* Create a PersistentVolumeClaim (PVC) manifest file, let's say postgresql-pvc.yaml, to define the storage requirements for PostgreSQL. Here's an example:

```
nano postgresql-pvc.yaml
```

```
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgresql-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi  # Adjust the size as per your requirements
```


## Apply the PVC to create the PersistentVolume (PV) in Longhorn:

```
kubectl apply -f postgresql-pvc.yaml
```


## Apply the updated PostgreSQL Deployment after completing Secrets and PVC Deployment:

```
kubectl apply -f postgresql-deployment.yaml
```

The PostgreSQL deployment will now use the credentials stored in the Kubernetes Secret and used the PVC. Make sure to customize the Secret and Deployment files to match your specific credentials and setup.
