## Rancher Kubernetes Engine (RKE) is a lightweight Kubernetes distribution that is easy to install and configure. To add nodes to an RKE-managed Kubernetes cluster, you can follow these general steps:

## Prepare the New Nodes:

Ensure that the new nodes meet the requirements for running RKE and Kubernetes.
Install Docker on the new nodes. RKE uses Docker as its container runtime.

Generate the RKE Cluster YAML Configuration:

**On the machine where you initially ran rke up to create the cluster, you can generate a YAML file that describes the current cluster configuration:**

```
rke config -u
```

This command generates a YAML configuration file based on the existing cluster.

Edit the YAML Configuration File:

Open the generated YAML configuration file in a text editor. Add the IP addresses or hostnames of the new nodes under the nodes section. For example:
yaml

```
nodes:
  - address: <node-1-ip>
    user: <ssh-user>
    role:
      - controlplane
      - etcd
      - worker
  - address: <node-2-ip>
    user: <ssh-user>
    role:
      - worker
  # Add more nodes as needed
Run RKE to Update the Cluster:
```

**Use the updated YAML configuration file to update the cluster with the new nodes:**

```
rke up --config <path-to-updated-config-file>
```
Replace <path-to-updated-config-file> with the actual path to your updated configuration file.

#Verify the New Nodes:

After the rke up command completes successfully, verify that the new nodes are part of the cluster:

```
kubectl get nodes
```

This general process outlines how to add new nodes to an existing RKE-managed Kubernetes cluster. Make sure to customize the YAML configuration file based on your specific requirements and environment.

Always refer to the official RKE documentation for the most accurate and up-to-date information, as there may be specific considerations or changes in newer versions of RKE.

# Delete Nodes in the cluster

**Same procedure update the cluster.yml and delete the node parameters then re-run**

```
rke up --config <path-to-updated-config-file>
```