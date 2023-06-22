Set up a Highly Available Kubernetes Cluster using Rancher RKE - Redhat Enterprise 8.4

Follow this documentation to set up a highly available Kubernetes cluster on Ubuntu 20.04 LTS machines using Rancher's RKE.

This documentation guides you in setting up a cluster with three nodes all of which play master, etcd and worker role.

Virtual Environment
<pre>
Role	                FQDN	                        IP	          OS	        Disk   RAM	CPU  
PFsenese FW	        pf.devsecops-academe.com         172.16.16.1	FreeBSD	        20GB    2G	2
docker	                docker.devsecops-academe.com	 172.16.16.101	Ubuntu 20.04	80GB    2G	2
Jenkins	                jenkins.devsecops-academe.com	 172.16.16.102	Ubuntu 20.04	80GB    2G	2
clustermgmt             clustermgr.devsecops-academe.com 172.16.16.108	Ubuntu 20.04	40GB    2G	2
Master, etcd, worker	node1.devsecops-academe.com      172.16.16.102	Ubuntu 20.04	80GB    8G	2
Master, etcd, worker	node2.devsecops-academe.com      172.16.16.103	Ubuntu 20.04	80GB    8G	2
Master, etcd, worker	node3.devsecops-academe.com      172.16.16.104	Ubuntu 20.04	80GB    8G	2

</pre>

# Production Cluster

## Minimum Nodes
**3 Node Cluster **

**CPU:** 6 Intel Xeon

**RAM:** 12Gb RAM

`Add 10% for system overhead`

_Each pod is typically deployed with 2 CPU and 4GB RAM which when multiplied by 3 yields:_

![Production Server](https://github.com/aeonmike/RKE/blob/1f87e3af000106fe87ffb83f696022ae7efd4d81/k8_cluster_physical2.jpg)


* Password for the root account on all these virtual machines is Devsecops#2023 generated from our "rkesetup.sh"
* Perform all the commands as root user unless otherwise specified

Pre-requisites

If you want to try this in a virtualized environment on your workstation

**Any Virtualized Environment**

* Virtualbox installed
* VMWARE Workstation installed

--
* Host machine has atleast 8 cores
* Host machine has atleast 8G memory
* Bring up all the virtual machines


# Redhat Entrprise 7.9 ISO Link

To be able to download Redhat Enterprise ISO, you need to have a developer account registered.

https://developers.redhat.com/content-gateway/file/rhel-server-7.9-x86_64-boot.iso


![Stable Version](https://github.com/aeonmike/RKE/blob/f08400940074e5e792b46b62a1688479d19daae6/Stable_Versions.png)

Download RKE Binary

Download the latest release from the Github releases page

[Rancher RKE Releases - Github](https://github.com/rancher/rke/releases)

```
{
wget https://github.com/rancher/rke/releases/download/v1.3.3/rke_linux-amd64
chmod +x rke_linux-amd64
sudo mv rke_linux-amd64 /usr/local/bin/rke
which rke
rke --version
}
```

# Set hostname on all master and worker nodes

`nano /etc/hosts`

COPY and PASTE

```
127.0.0.1       localhost.localdomain            localhost
172.16.16.108   clustermgr.devsecops-academe.com clustermgr
172.16.16.172   master.devsecops-academe.com     master
172.16.16.174   worker1.devsecops-academe.com    worker1
172.16.16.175   worker2.devsecops-academe.com    worker2
```

# Install kubectl 

```
{
curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add
echo "deb https://apt.kubernetes.io/ kubernetes-xenial main" >> ~/kubernetes.list	
sudo mv ~/kubernetes.list /etc/apt/sources.list.d
sudo apt update
sudo apt-get install -y kubectl=1.21.14-00 
}
```


# Set up password less SSH Logins on all nodes

We will be using SSH Keys to login to root account on all the kubernetes nodes. I am not going to set a passphrase for this ssh keypair.

**Create an ssh keypair on the RANCHER UI host machine**

```
ssh-keygen -t rsa -b 2048
```

**Copy SSH Keys to all the kubernetes nodes**

The root password is VM pass you set

`Note: password is **Devsecops#2023** if you run the ubuntu20_rkesetup.sh`

```
ssh-copy-id root@master
ssh-copy-id root@worker1
ssh-copy-id root@worker2
```

# Prepare the kubernetes nodes (node1, node2, node3)

**Disable Firewall and Swap**

```
ufw disable
swapoff -a; sed -i '/swap/d' /etc/fstab
```

**Update sysctl settings for Kubernetes networking**

```
{
cat >>/etc/sysctl.d/kubernetes.conf<<EOF
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
EOF
sysctl --system
}
```




**Install docker engine**

```
{
apt install -y apt-transport-https ca-certificates curl gnupg-agent software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | apt-key add -
add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
apt-cache policy docker-ce 
apt update && apt install -y docker-ce=5:20.10.0~3-0~ubuntu-focal docker-ce-cli=5:20.10.0~3-0~ubuntu-focal docker-ce-rootless-extras=5:20.10.0~3-0~ubuntu-focal containerd.io 
}
```

# Enable Kubernetes storage dependency (Longhorn)

{
sudo apt install nfs-common -y
sudo systemctl enable iscsid
}


# Install RKE on the cluster manager host

```
{
curl -s https://api.github.com/repos/rancher/rke/releases/latest | grep download_url | grep amd64 | cut -d '"' -f 4 | wget -qi -
chmod +x rke_linux-amd64
sudo mv rke_linux-amd64 /usr/local/bin/rke
rke --version
}
```

Bring up Kubernetes cluster

# Create cluster.yml configuration below



```nano cluster.yml```

copy and paste

```
nodes:
  # Controlplane & Etcd nodes
  - address: 172.16.16.173
    user: root
    role:
      - controlplane
      - etcd
      - worker
    hostname_override: master
  # Worker nodes
  - address: 172.16.16.174
    user: root
    role:
      - controlplane
      - etcd
      - worker
    hostname_override: worker1
  - address: 172.16.16.175
    user: root
    role:
      - controlplane
      - etcd
      - worker
    hostname_override: worker2

```

`Detailed YML`

```
# Cluster Nodes
#v1 - Aeonmike
nodes:
  - address: 172.16.16.172
    user: root
    role: 
      - controlplane
      - etcd
      - worker
    docker_socket: /var/run/docker.sock
  - address: 172.16.16.174
    user: root
    role:
      - controlplane
      - etcd
      - worker
    docker_socket: /var/run/docker.sock
  - address: 172.16.16.175
    user: root
    role:
      - controlplane
      - etcd
      - worker
    docker_socket: /var/run/docker.sock

# Name of the K8s Cluster
cluster_name: devops-cluster

services:
  kube-api:
    # IP range for any services created on Kubernetes
    # This must match the service_cluster_ip_range in kube-controller
    service_cluster_ip_range: 172.16.0.0/16
    # Expose a different port range for NodePort services
    service_node_port_range: 30000-32767    
    pod_security_policy: false

  kube-controller:
    # CIDR pool used to assign IP addresses to pods in the cluster
    cluster_cidr: 172.15.0.0/16
    # IP range for any services created on Kubernetes
    # This must match the service_cluster_ip_range in kube-api
    service_cluster_ip_range: 172.16.0.0/16
  
  kubelet:
    # Base domain for the cluster
    cluster_domain: devsecops-academe.com
    # IP address for the DNS service endpoint
    cluster_dns_server: 172.16.0.10
    # Fail if swap is on
    fail_swap_on: false

network:
  plugin: calico

# Specify DNS provider (coredns or kube-dns)
dns:
  provider: coredns

# Kubernetes Authorization mode
# Enable RBAC
authorization:
  mode: rbac

# Specify monitoring provider (metrics-server)
monitoring:
  provider: metrics-server 
```
------



# Bring up the cluster configuration

rke up --config ./cluster.yaml


#Provision the cluster

rke up


Once this command completed provisioning the cluster, you will have cluster state file (cluster.rkestate) and kube config file (kube_config_cluster.yml) in the current directory.

Downloading kube config to your local machine On your host machine

```
mkdir ~/.kube
cp kube_config_cluster.yml ~/.kube/config
```

Verifying the cluster

```
kubectl cluster-info
kubectl get nodes
kubectl get cs

```

Health check

```
kubectl get --raw='/readyz?verbose'
```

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

