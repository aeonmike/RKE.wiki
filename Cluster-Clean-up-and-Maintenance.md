# Run this script on each cluster node for Clean-up and re-setup


 ###  WARNING: This will delete all docker cluster data of your Cluster node
Run as root

```
{
docker system prune -a
docker container stop $(docker container ls -aq)
docker container rm $(docker container ls -aq)
docker rmi $(docker images -aq)
docker volume prune
systemctl stop docker
rm -rf /etc/kubernetes/ /var/lib/kubelet/ /var/lib/etcd/
reboot
}
```

***

-----

# Adding and Removing Nodes


RKE supports adding/removing [nodes](https://rke.docs.rancher.com/config-options/nodes) for worker and controlplane hosts.

In order to add additional nodes, you update the original cluster.yml file with any additional nodes and specify their role in the Kubernetes cluster.

In order to remove nodes, remove the node information from the nodes list in the original cluster.yml.

After you've made changes to add/remove nodes, run rke up with the updated cluster.yml.

# Adding/Removing Worker Nodes

You can add/remove only worker nodes, by 

```
running rke up --update-only
```

This will ignore everything else in the cluster.yml except for any worker nodes.

----

# Adding Worker Nodes

To add worker nodes to an RKE cluster, you can follow these general steps:

Ensure that your RKE cluster is up and running.

Obtain the RKE configuration file that was used to create the cluster. This file contains the necessary information for RKE to manage the cluster.

Edit the RKE configuration file to add the new worker node information. Specifically, you will need to add a new "node" section with the appropriate IP address and SSH key information for the new worker node.

Copy the updated configuration file to the machine that you will use to add the new worker node.

```
Install Docker on the new worker node, if it is not already installed.
```

Run the RKE command on the machine you copied the updated configuration file to. The command should be in the following format:

```
rke up --config <path-to-config-file>
```

This will read the updated configuration file and add the new worker node to the cluster.

Wait for the new worker node to be added and for the cluster to finish updating.

-----

# Removing a Worker node

To remove a worker node from an RKE cluster, you can follow these general steps:

Ensure that your RKE cluster is up and running.

Identify the name or IP address of the worker node that you want to remove from the cluster.

SSH into any of the control plane nodes in the cluster.

Run the following command to remove the worker node from the cluster:

```
rke remove --config <path-to-config-file> <node-name>
```

Replace <path-to-config-file> with the path to your RKE configuration file, and <node-name> with the name or IP address of the worker node that you want to remove.

Wait for RKE to remove the worker node from the cluster. This may take some time depending on the size of your cluster and the amount of data stored on the node.

Verify that the node has been successfully removed from the cluster by running the following command on any of the remaining control plane nodes:

```
kubectl get nodes
```

The removed node should no longer be listed.

