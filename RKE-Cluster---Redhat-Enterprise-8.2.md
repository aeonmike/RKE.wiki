Set up a Highly Available Kubernetes Cluster using Rancher RKE - Redhat Enterprise 8.2

Follow this documentation to set up a highly available Kubernetes cluster on Ubuntu 20.04 LTS machines using Rancher's RKE.

This documentation guides you in setting up a cluster with three nodes all of which play master, etcd and worker role.

Virtual Environment
<pre>
Role	                FQDN	                        IP	          OS	        Disk   RAM	CPU  
PFsenese FW	        pf.devsecops-academe.com         172.16.16.1	FreeBSD	        20GB    2G	2
docker	                docker.devsecops-academe.com	 172.16.16.101	Ubuntu 20.04	80GB    2G	2
Jenkins	                jenkins.devsecops-academe.com	 172.16.16.102	Ubuntu 20.04	80GB    2G	2
clustermgmt             clustermgr.devsecops-academe.com 172.16.16.108	Ubuntu 20.04	40GB    2G	2
Master, etcd, worker	node1.devsecops-academe.com      172.16.16.230	RHEL 8	        80GB    8G	2
Master, etcd, worker	node2.devsecops-academe.com      172.16.16.231	RHEL 8	        80GB    8G	2
Master, etcd, worker	node3.devsecops-academe.com      172.16.16.232	RHEL 8	        80GB    8G	2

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


# Redhat Entrprise 8.2 ISO Link

To be able to download Redhat Enterprise ISO, you need to have a developer account registered.

[Redhat Enterprise 8.2 Download Link](https://access.cdn.redhat.com/content/origin/files/sha256/ea/ea5f349d492fed819e5086d351de47261c470fc794f7124805d176d69ddf1fcd/rhel-8.2-x86_64-dvd.iso?_auth_=1687506797_07c9ba9d6730b13a50bf177c1f554d20)

![](https://github.com/aeonmike/RKE/blob/b69d40d8588c9ba5cfdf050a94e86936dfb80e8d/TABLE_RHEL_84.png)

**Install Rhel 8.2**
- User Default Disk - Using LVM (Logical Volume Manager)

# After installation, run OS pre-requisite

```
{
sudo swapoff -a
systemctl disable firewalld
sudo sed -i 's/enforcing/disabled/g' /etc/selinux/config
reboot
}
```

# After reboot Run all the procedure below

Download RKE Binary

Download the latest release from the Github releases page

[Rancher RKE Releases - Github](https://github.com/rancher/rke/releases)


**RKE Version 1.2.8**

```
{
wget https://github.com/rancher/rke/releases/download/v1.2.8/rke_linux-amd64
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
172.16.16.230   master.devsecops-academe.com     master
172.16.16.231   worker1.devsecops-academe.com    worker1
172.16.16.232   worker2.devsecops-academe.com    worker2
```

# Install kubectl 

```
{
cat >>/etc/yum.repos.d/kubernetes.repo <<EOF 
[kubernetes] 
name=Kubernetes
baseurl=https://packages.cloud.google.com/yum/repos/kubernetes-el7-x86_64
enabled=1
gpgcheck=1
repo_gpgcheck=1
gpgkey=https://packages.cloud.google.com/yum/doc/yum-key.gpg https://packages.cloud.google.com/yum/doc/rpm-package-key.gpg
exclude=kubelet kubeadm kubectl
EOF
}
```

# Refresh Repo and install kubectl packages

```
{
dnf repolist 
sudo dnf install -y kubelet-1.26.1 -y
sudo systemctl enable kubelet
sudo systemctl start kubelet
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
cat >>/etc/modules-load.d/k8s.conf<<EOF
overlay
br_netfilter
EOF
sudo modprobe overlay
sudo modprobe br_netfilter
}
```



```
{
cat >>/etc/sysctl.d/kubernetes.conf<<EOF
net.bridge.bridge-nf-call-iptables  = 1
net.ipv4.ip_forward                 = 1
net.bridge.bridge-nf-call-ip6tables = 1
EOF
sysctl --system
}
```




**Install docker engine**


```
{
dnf repolist
dnf remove docker docker-common docker-selinux docker-engine -y
dnf -y install device-mapper-persistent-data lvm2 -y
dnf install docker-ce docker-ce-cli containerd.io docker-compose-plugin -y
systemctl enable docker --now
docker version
dnf install wget -y
mkdir /cluster
wget https://releases.rancher.com/install-docker/20.10.sh
cd /cluster
chmod +x 20.10.sh
./20.10.sh
}
```

# Minimum Node is 3

`VM - Clone Source VM instance to 2 and rename host file and change IP`


`Physical - Setup 2 physical server with same procedure`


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

