Set up a Highly Available Kubernetes Cluster using Rancher RKE
Follow this documentation to set up a highly available Kubernetes cluster on Ubuntu 20.04 LTS machines using Rancher's RKE.

This documentation guides you in setting up a cluster with three nodes all of which play master, etcd and worker role.

Virtual Environment
<pre>
Role	                FQDN	                        IP	          OS	        RAM	CPU
PFsenese FW	        pf.devsecops-academe.com        172.16.16.1	FreeBSD	        2G	2
Jenkins	                jenkins.devsecops-academe.com	172.16.16.110	Ubuntu 20.04	2G	2
docker	                docker.devsecops-academe.com	172.16.16.109	Ubuntu 20.04	2G	2
Rancher UI	        rancherui.devsecops-academe.com	172.16.16.108	Ubuntu 20.04	2G	2
Master, etcd, worker	node1.devsecops-academe.com     172.16.16.102	Ubuntu 20.04	2G	2
Master, etcd, worker	node2.devsecops-academe.com     172.16.16.103	Ubuntu 20.04	2G	2
Master, etcd, worker	node3.devsecops-academe.com     172.16.16.104	Ubuntu 20.04	2G	2

</pre>

Password for the root account on all these virtual machines is kubeadmin
Perform all the commands as root user unless otherwise specified

Pre-requisites

If you want to try this in a virtualized environment on your workstation

**Any Virtualized Environment**

* Virtualbox installed
* VMWARE Workstation installed

--
* Host machine has atleast 8 cores
* Host machine has atleast 8G memory
* Bring up all the virtual machines


Download RKE Binary

Download the latest release from the Github releases page

[Rancher RKE Releases - Github](https://github.com/rancher/rke/releases)

```
{
wget https://github.com/rancher/rke/releases/download/v1.4.4/rke_linux-amd64
chmod +x rke_linux-amd64
sudo mv rke_linux-amd64 /usr/local/bin/rke
which rke
rke --version
}
```

# Install kubectl 

```
{
curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add
echo "deb https://apt.kubernetes.io/ kubernetes-xenial main" >> ~/kubernetes.list	
sudo mv ~/kubernetes.list /etc/apt/sources.list.d
sudo apt update
sudo apt install kubectl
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
ssh-copy-id root@172.16.16.102
ssh-copy-id root@172.16.16.103
ssh-copy-id root@172.16.16.104
```

# Prepare the kubernetes nodes (node1, node2, node3)

Prepare node1 and clone for node2 & node3

```
{
sudo apt update
sudo apt -y full-upgrade
[ -f /var/run/reboot-required ] && sudo reboot -f
}
```
The System will reboot, upon reboot continue to step

```
{
sudo apt install curl apt-transport-https -y
curl -fsSL  https://packages.cloud.google.com/apt/doc/apt-key.gpg|sudo gpg --dearmor -o /etc/apt/trusted.gpg.d/k8s.gpg
curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -
echo "deb https://apt.kubernetes.io/ kubernetes-xenial main" | sudo tee /etc/apt/sources.list.d/kubernetes.list
sudo apt update
sudo apt install wget curl vim git kubelet kubeadm kubectl -y
sudo apt-mark hold kubelet kubeadm kubectl
}
```

Confirm installation by checking the version of kubectl.

```
$ kubectl version --client && kubeadm version
```



**Disable Firewall and Swap**

```
{
ufw disable
swapoff -a; sed -i '/swap/d' /etc/fstab
sudo modprobe overlay
sudo modprobe br_netfilter
}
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
sudo apt update
sudo apt install -y curl gnupg2 software-properties-common apt-transport-https ca-certificates
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
sudo apt update
sudo apt install -y containerd.io docker-ce docker-ce-cli
sudo mkdir -p /etc/systemd/system/docker.service.d
}
```

```
{
sudo tee /etc/docker/daemon.json <<EOF
{
  "exec-opts": ["native.cgroupdriver=systemd"],
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "100m"
  },
  "storage-driver": "overlay2"
}
EOF
}
```

# Start and enable Services

```
sudo systemctl daemon-reload 
sudo systemctl restart docker
sudo systemctl enable docker
```

# Configure persistent loading of modules

```
{
sudo tee /etc/modules-load.d/k8s.conf <<EOF
overlay
br_netfilter
EOF
}
```

# Ensure you load modules

```
sudo modprobe overlay
sudo modprobe br_netfilter
```

# Set up required sysctl params

```
{
sudo tee /etc/sysctl.d/kubernetes.conf<<EOF
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1
EOF
}

```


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

# Create cluster.yaml configuration below



```nano cluster.yaml```

copy and paste

```
nodes:
  # Controlplane & Etcd nodes
  - address: 172.16.16.102
    user: root
    role:
      - controlplane
      - etcd
      - worker
    hostname_override: node1
  # Worker nodes
  - address: 172.16.16.103
    user: root
    role:
      - controlplane
      - etcd
      - worker
    hostname_override: node2
  - address: 172.16.16.104
    user: root
    role:
      - controlplane
      - etcd
      - worker
    hostname_override: node3

```

# Bring up the cluster configuration

rke up --config ./cluster.yaml


#Provision the cluster

rke up


Once this command completed provisioning the cluster, you will have cluster state file (cluster.rkestate) and kube config file (kube_config_cluster.yml) in the current directory.

Downloading kube config to your local machine On your host machine

```
mkdir ~/.kube
cp kube_config_cluster.yaml ~/.kube/config
```

Verifying the cluster

```
kubectl cluster-info
kubectl get nodes
kubectl get cs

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

