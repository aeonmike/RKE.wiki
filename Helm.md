# What is HELM ?

`is a package manager for Kubernetes that helps in the installation and management of applications on a Kubernetes cluster. It provides a simple way to define, install, and upgrade complex Kubernetes applications.`

With HELM, users can package Kubernetes applications as charts, which are collections of files that describe a set of Kubernetes resources, such as deployments, services, and ingress rules. These charts can be easily versioned, shared, and deployed to different Kubernetes clusters.

`
HELM charts can be hosted in a chart repository, which can be a public repository, such as the official HELM Hub, or a private repository that organizations can host themselves.
`

`
Using HELM, users can easily install and manage Kubernetes applications with a single command, which simplifies the deployment and management of complex applications. Additionally, HELM provides a mechanism for application upgrades and rollback, making it easy to manage application updates.
`

Overall, HELM is a powerful tool that makes it easier to manage Kubernetes applications and simplifies the process of deploying and managing complex applications on a Kubernetes cluster.

# Installing HELM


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


------------

# Install & Validate Helm Chart

To validate the helm setup let’s set up the [Nginx ingress controller ](https://devopscube.com/setup-ingress-kubernetes-nginx-controller/)using the helm chart available in Artifacthub.

**Step 1:** First add the nginx-ingress helm repo.

```
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
```

**Step 2:** Update the chart repo.

```
helm repo update
```

**Step 3:** Let’s install a stable Nginx chart and test the setup. The ingress controller gets deployed in the default namespace.

```
helm install ingress-controller ingress-nginx/ingress-nginx
```

Here ingress-controller is the custom release name. You can give the name of your preference.

**Step 4:** Now, check the status of the ingress helm deployment using the following command. It should show the status of the deployment.

```
helm ls
```

Alternatively, you can use the kubectl command to check the ingress deployment in the default namespace.

```
kubectl get deployments
```

**Step 4:** 

Now, to remove the deployment after validation, all you have to do is uninstall the deployment using its release name.

```
helm uninstall ingress-controller
```

----

# Helm Charts

There are many HELM charts available in public repositories, including the official HELM Hub, which is the central repository for HELM charts. Here are some of the major HELM charts that are available in public repositories:

* Kubernetes Dashboard: This chart provides a web-based dashboard for managing Kubernetes clusters.

* Prometheus: This chart provides a monitoring solution for Kubernetes clusters using the Prometheus monitoring system.

* Elasticsearch: This chart provides a scalable search and analytics engine that is often used for log analysis.

* WordPress: This chart provides a complete WordPress installation on Kubernetes, including the web server, database, and other required components.

* Grafana: This chart provides a visualization and analytics platform that is often used in conjunction with Prometheus.

* Nginx-ingress: This chart provides an Nginx-based ingress controller for Kubernetes, which allows for routing of incoming traffic to different services within the cluster.

* MySQL: This chart provides a MySQL database deployment for Kubernetes.

* Jenkins: This chart provides a CI/CD pipeline automation tool that is often used in software development workflows.

* GitLab: This chart provides a complete GitLab installation on Kubernetes, including the code repository, continuous integration, and other features.

* JupyterHub: This chart provides a multi-user environment for Jupyter notebooks, which allows for collaboration and sharing of data science projects.

`These are just a few examples of the many HELM charts that are available in public repositories. You can search for more charts in the official HELM Hub or other chart repositories.`