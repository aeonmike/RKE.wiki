# Installation

```
{
curl -LO https://github.com/k8sgpt-ai/k8sgpt/releases/download/v0.2.7/k8sgpt_amd64.deb
sudo dpkg -i k8sgpt_amd64.deb
}
```

# Test install

```
k8sgpt --help
```

# Authenticate with OpenAI

First, you will need to authenticate with your chosen backend. The backend is the AI provider such as OpenAI's ChatGPT.
[Ensure that you have created an account.](https://chat.openai.com/auth/login)

Next, generate a token from the backend:

```
k8sgpt generate
```

This will provide you with a URL to generate a token, follow the URL from the command line to your browser to then generate the token.


# Copy the token for the next step.

Then, authenticate with the following command:

```
k8sgpt auth new
```

This will request the token that has just been generated. Paste the token into the command line.

You should then see the following success message:
Enter openai Key: openai added to the AI backend provider list

# Analyze your cluster

Ensure that you are connected the correct Kubernetes cluster, for this initial example is preferable to use KinD or Minikube as discussed earlier.

```
kubectl config current-context
kubectl get nodes
```

# We will now create a new "broken Pod", simply create a new YAML file named broken-pod.yml with the following contents:

```
apiVersion: v1
kind: Pod
metadata:
  name: broken-pod
  namespace: default
spec:
  containers:
    - name: broken-pod
      image: nginx:1.a.b.c
      livenessProbe:
        httpGet:
          path: /
          port: 81
        initialDelaySeconds: 3
        periodSeconds: 3
```

You might have noticed, this Pod has a wrong image tag. This is ok for this example, we simply want to have an issue in our cluster. The simply run:

```
kubectl apply -f broken-pod.yml
```

This will create the "broken Pod" in the cluster. You can verify this by running:

```
kubectl get pods
```

```
NAME         READY   STATUS         RESTARTS   AGE
broken-pod   0/1     ErrImagePull   0          5s
```

# Now, you can go ahead and analyse your cluster:

```
k8sgpt analyze
```

Executing this command will generate a list of issues present in your Kubernetes cluster. In the case of our example, a message should be displayed highlighting the problem related to the container image.

```
0 default/broken-pod(broken-pod)
- Error: Back-off pulling image "nginx:1.a.b.c"
Info
```

To become acquainted with the available flags supported by the analyse command, type k8sgpt analyse -h for more information. This will provide you with a comprehensive list of all the flags that can be utilized.

# For a more engaging experience and a better understanding of the capabilities of k8sgpt and LLMs (Large Language Models), run the following command:

```
k8sgpt analyse --explain
```


