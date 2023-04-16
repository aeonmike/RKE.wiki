Installing HELM

**Helm Prerequisites**

You should have the following before getting started with the helm setup.

* A running [Kubernetes cluster]
* The Kubernetes cluster API endpoint should be reachable from the machine you are running helm.
* Authenticate the cluster using kubectl and it should have cluster-admin permissions.

**Step 1:** Download the latest helm 3 installation script.

```
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/master/scripts/get-helm-3
```

**Step 2:** Add execute permissions to the downloaded script.

```
chmod +x get_helm.sh
```

**Step 3:** Execute the installation script. This script will automatically find the right binary for your system.

```
./get_helm.sh
```

**Step 4:** Validate helm installation by executing the helm command.

```
helm
```