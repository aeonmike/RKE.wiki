# RKE2 Overview

```
RKE2 is a lightweight Kubernetes distribution that is designed to be secure, easy to install, and easy to manage. RKE2 is based on the Rancher Kubernetes Engine (RKE), which is a popular Kubernetes installer and cluster management tool.

RKE2 is built with security in mind, and includes several features that help to enhance the security of Kubernetes clusters. For example, RKE2 uses containerd as its container runtime, which provides additional isolation and security features compared to other container runtimes. Additionally, RKE2 includes built-in support for popular security tools like CIS benchmarks, Sysdig Falco, and Istio.

One of the key benefits of RKE2 is its ease of use. RKE2 can be installed on a wide range of operating systems and platforms, including bare metal, virtual machines, and cloud providers. RKE2 also includes a web-based dashboard and command-line tools that make it easy to manage Kubernetes clusters.

Overall, RKE2 is a powerful and user-friendly Kubernetes distribution that is well-suited for a wide range of deployment scenarios.
```


# Installing RKE2 Kubernetes

Set up a Highly Available Kubernetes Cluster using Rancher RKE
Follow this documentation to set up a highly available Kubernetes cluster on Ubuntu 20.04 LTS machines using Rancher's RKE.

# RKE Stable Matrix

![RKE2 Stable Matrix](https://github.com/aeonmike/RKE/blob/d38f3ef078d33051a607863456e225e780f67ba7/RKE2_matrix.png)

This documentation guides you in setting up a cluster with three nodes all of which play master, etcd and worker role.

Virtual Environment
<pre>
Role	                FQDN	                        IP	          OS	        RAM	CPU
PFsenese FW	        pf.devsecops-academe.com        172.16.16.1	FreeBSD	        2G	2
Jenkins	                jenkins.devsecops-academe.com	172.16.16.110	Ubuntu 22.04	2G	2
docker	                docker.devsecops-academe.com	172.16.16.109	Ubuntu 22.04	2G	2
Rancher UI	        rancherui.devsecops-academe.com	172.16.16.108	Ubuntu 22.04	2G	2
Master, etcd, worker	master.devsecops-academe.com    172.16.16.173	Ubuntu 22.04	2G	2
worker	                worker1.devsecops-academe.com   172.16.16.174	Ubuntu 22.04	2G	2
worker	                worker2.devsecops-academe.com   172.16.16.175	Ubuntu 22.04	2G	2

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

# Set up password less SSH Logins on all nodes

We will be using SSH Keys to login to root account on all the kubernetes nodes. I am not going to set a passphrase for this ssh keypair.

**Create an ssh keypair on the RANCHER UI host machine**

```
ssh-keygen -t rsa -b 2048
```

**Copy SSH Keys to all the kubernetes nodes**

The root password is VM pass you set

```
ssh-copy-id root@172.16.16.173
ssh-copy-id root@172.16.16.174
ssh-copy-id root@172.16.16.175
```

# Prepare the kubernetes nodes (node1, node2, node3)

Prepare node1 and clone for node2 & node3

```
{
sudo apt update
sudo apt -y full-upgrade
}
```
The System will reboot if needed continue to step


# Real - Life Scenario : Production System Requirements

`3 Node Cluster`
Each pod is typically deployed with **2 CPU and 4GB RAM which when multiplied by 3 yields**:

```Minimum node requirement: 6 CPU 12 GB RAM```
```Add 10% for system overhead```


```
Lab Setup
•	Master Node:        172.16.16.173 – master.devsecops-academe.com
•	First Worker Node:  172.16.16.174 – worker1.devsecops-academe.com
•	Second Worker Node: 172.16.16.175 – worker2.devsecops-academe.com
```


# Set hostname and add entries in the hosts file

Login to to master node and set hostname using hostnamectl command,

```
hostnamectl set-hostname "master.devsecops-academe.com"
exec bash
```

On the worker nodes, run


```
sudo hostnamectl set-hostname "worker1.devsecops-academe.com"   // 1st worker node
sudo hostnamectl set-hostname "worker2.devsecops-academe.com"   // 2nd worker node
exec bash
```

Add the following entries in /etc/hosts file on each node

```

nano /etc/hosts
```

copy and paste

```
127.0.0.1       localhost.localdomain         localhost
172.16.16.173   master.devsecops-academe.com  master
172.16.16.174   worker1.devsecops-academe.com worker1
172.16.16.175   worker2.devsecops-academe.com worker2
```


# Disable swap & add kernel settings

following commands on all the nodes.

```
sudo swapoff -a
sudo sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab
ufw disable
sudo systemctl disable ufw
sudo systemctl disable apparmor

```

Load the following kernel modules on all the nodes,

```
sudo tee /etc/modules-load.d/containerd.conf <<EOF
overlay
br_netfilter
EOF

```

```
sudo modprobe overlay
sudo modprobe br_netfilter

```


Set the following Kernel parameters for Kubernetes, run beneath 

```
sudo tee /etc/sysctl.d/kubernetes.conf <<EOF
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1
EOF
```
 
Reload the above changes, run


```
sudo sysctl --system

```
#  Install Docker & Container runtime (Master and Worker nodes)


Add repo and Install packages Docker 20.xx Supported version of RKE

```

{
sudo apt update
sudo apt install apt-transport-https ca-certificates curl software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
apt-cache policy docker-ce 
sudo apt install -y containerd.io docker-ce=5:20.10.24~3-0~ubuntu-jammy docker-ce-cli=5:20.10.24~3-0~ubuntu-jammy docker-ce-rootless-extras=5:20.10.24~3-0~ubuntu-jammy
}

```

# Configure containerd and start service

```
mkdir -p /etc/containerd
containerd config default>/etc/containerd/config.toml
```

Restart containerd

```
sudo systemctl restart containerd
sudo systemctl enable containerd
systemctl status containerd
```


# Create required directories

```
sudo mkdir -p /etc/systemd/system/docker.service.d
```


# Create daemon json config file

```

cat <<EOF | sudo tee /etc/docker/daemon.json
{
      "exec-opts": ["native.cgroupdriver=cgroupfs"],
      "log-driver": "json-file",
      "log-opts": {
      "max-size": "100m"
   },
       "storage-driver": "overlay2"
       }
EOF
```

# Start and enable Services

```
sudo systemctl daemon-reload 
sudo systemctl restart docker
sudo systemctl enable docker
```


# Configure persistent loading of modules

```

sudo tee /etc/modules-load.d/k8s.conf <<EOF
overlay
br_netfilter
EOF
```


# Ensure you load modules

```

sudo modprobe overlay
sudo modprobe br_netfilter

```


# Set up required sysctl params

```

sudo tee /etc/sysctl.d/kubernetes.conf<<EOF
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1
EOF
```

---------

# Add apt repository for Kubernetes

Execute following commands to add apt repository for Kubernetes

```
{
sudo curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo gpg --dearmour -o /etc/apt/trusted.gpg.d/kubernetes-xenial.gpg
sudo apt-add-repository "deb http://apt.kubernetes.io/ kubernetes-xenial main"
}
```

Note: At time of writing this guide, Xenial is the latest Kubernetes repository but when repository is available for Ubuntu 22.04 (Jammy Jellyfish) then you need replace xenial word with ‘jammy’ in ‘apt-add-repository’ command.

# Install Kubernetes components Kubectl

Install Kubernetes components like kubectl utility on all the nodes. Run following set of commands,


```

{
sudo apt update
sudo apt install -y kubectl
sudo apt-mark hold kubectl
}
```

## Setup the 3 Node Cluster 

`Install Kubernetes and Set up the RKE2 Server`

RKE2 server runs with embedded etcd so you will not need to set up an external datastore to run in HA mode.

## 1-MASTER NODE
On the first node, you should set up the configuration file with your own pre-shared secret as the token. The token argument can be set on startup.

If you do not specify a pre-shared secret, RKE2 will generate one and place it at /var/lib/rancher/rke2/server/node-token.

To avoid certificate errors with the fixed registration address, you should launch the server with the tls-san parameter set. This option adds an additional hostname or IP as a Subject Alternative Name in the server's TLS cert, and it can be specified as a list if you would like to access via both the IP and the hostname.

First, you must create the directory where the RKE2 config file is going to be placed:

```
mkdir -p /etc/rancher/rke2/
```

Next, create the RKE2 config file at /etc/rancher/rke2/config.yaml using the following example:

```
nano /etc/rancher/rke2/config.yaml
```
```
token: my-shared-secret
tls-san:
  - devsecops-academe.com
  
```

After that, you need to run the install command and enable and start rke2:

```
{
curl -sfL https://get.rke2.io | INSTALL_RKE2_CHANNEL=v1.20 sh -
systemctl enable rke2-server.service
systemctl start rke2-server.service
}
```

## Worker Nodes

**To join the rest of the nodes, you need to configure each additional node with the same shared token or the one generated automatically. Here is an example of the configuration file:**

```
nano /etc/rancher/rke2/config.yaml
```
```
    token: my-shared-secret
    server: https://master.devsecops-academe:9345
    tls-san:
      - devsecops-academe
```

`After that, you need to run the installer and enable, then start, rke2:`

```
{
    curl -sfL https://get.rke2.io | sh -
    systemctl enable rke2-server.service
    systemctl start rke2-server.service
}
```

Repeat the same command on your third RKE2 server node.

## Confirm that RKE2 is Running

Once you've launched the rke2 server process on all server nodes, ensure that the cluster has come up properly with

```
mkdir ~/.kube
cp /etc/rancher/rke2/rke2.yaml ~/.kube/config
```

## Verifying the cluster

```
kubectl cluster-info
kubectl get nodes
kubectl get cs
```

## Health check

```
kubectl get --raw='/readyz?verbose'
```
