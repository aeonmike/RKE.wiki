Set up a Highly Available Kubernetes Cluster using Rancher RKE
Follow this documentation to set up a highly available Kubernetes cluster on Ubuntu 20.04 LTS machines using Rancher's RKE.

This documentation guides you in setting up a cluster with three nodes all of which play master, etcd and worker role.

My Virtual Environment
<pre>
Role	                FQDN	                           IP	                 OS	         Disk   RAM    vCPU  

Gitlab	                gitlab.devsecops-academe.com	   172.16.16.101        Ubuntu 20.04	80GB    2G	2
Jenkins	                jenkins.devsecops-academe.com	   172.16.16.102	Ubuntu 20.04	80GB    2G	2
Registry                registry.devsecops-academe.com	   172.16.16.102	Ubuntu 20.04	80GB    2G	2
Master, etcd, worker	node1.devsecops-academe.com        172.16.16.102	Ubuntu 20.04	80GB    8G	2
Master, etcd, worker	node2.devsecops-academe.com        172.16.16.103	Ubuntu 20.04	80GB    8G	2
Master, etcd, worker	node3.devsecops-academe.com        172.16.16.104	Ubuntu 20.04	80GB    8G	2
clustermgmt             clustermgr.devsecops-academe.com   172.16.16.108	Ubuntu 20.04	40GB    2G	2

</pre>

![DevOps Process Flow](https://github.com/aeonmike/RKE/blob/324bdf54acfefad6d2c1e7232a63568a533828cb/VIRTUAL_LAB_v2.png)

# Production Cluster

## Minimum Nodes
**3 Node Cluster **

**CPU:** 6 Intel Xeon

**RAM:** 12Gb RAM

`Add 10% for system overhead`

_Each pod is typically deployed with 2 CPU and 4GB RAM which when multiplied by 3 yields:_

![Production Server](https://github.com/aeonmike/RKE/blob/1f87e3af000106fe87ffb83f696022ae7efd4d81/k8_cluster_physical2.jpg)


## Note: If you run the "ubuntu20_rkesetup.sh" this whole process is done, you just need to clone the Virtual Node

### Physical Server - Perform the procedure on all Node


----------------------------------------------------------------

# Physical Server

* Password for the root account on all these virtual machines is Devsecops#2023 generated from our "ubuntu20_rkesetup.sh" script
* Perform all the commands as root user unless otherwise specified

# Pre-requisites

If you want to try this in a virtualized environment on your workstation

**Any Virtualized Environment**

* Virtualbox installed
* VMWARE Workstation installed

--
* Host machine has atleast 8 cores
* Host machine has atleast 8G memory
* Bring up all the virtual machines


![Stable Version](https://github.com/aeonmike/RKE/blob/f08400940074e5e792b46b62a1688479d19daae6/Stable_Versions.png)


***

# PHYSICAL OR VIRTUAL PROCESS IF NOT CLONE


# STEP 1 - RKE CLI DOWNLOAD AND INSTALL


## Download RKE Binary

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


# STEP 2 - HOST CONFIG

*Modify IP and hostname according to your own INFRA*

```
{
rm /etc/hosts
touch  /etc/hosts
cat >>/etc/hosts<<EOF 
127.0.0.1       localhost.localdomain            localhost
172.16.16.170   gitlab.devsecops-academe.com     gitlab
172.16.16.171   jenkins.devsecops-academe.com    jenkins
172.16.16.172   registry.devsecops-academe.com   registry
172.16.16.173   worker1.devsecops-academe.com    worker1
172.16.16.174   worker2.devsecops-academe.com    worker2
172.16.16.175   worker3.devsecops-academe.com    worker3
172.16.16.176   clustermgr.devsecops-academe.com clustermgr
EOF
}
```



# STEP 3 - KUBECTL INSTALL

## Install kubectl 

```
{
curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add
echo "deb https://apt.kubernetes.io/ kubernetes-xenial main" >> ~/kubernetes.list	
sudo mv ~/kubernetes.list /etc/apt/sources.list.d
sudo apt update
sudo apt-get install -y kubectl=1.21.14-00 
}
```


# STEP 4 - SSH PASSWORD--LESS SETUP

## Set up password less SSH Logins on all nodes

We will be using SSH Keys to login to root account on all the kubernetes nodes. I am not going to set a passphrase for this ssh keypair.

**Create an ssh keypair on the RANCHER UI host machine**

**RUN in ClusterManager**

```
ssh-keygen -t rsa -b 2048
```

**Copy SSH Keys to all the kubernetes nodes**

The root password is VM pass you set

`Note: password is **Devsecops#2023** if you run the ubuntu20_rkesetup.sh`

```
ssh-copy-id root@worker1
ssh-copy-id root@worker2
ssh-copy-id root@worker3
```



# STEP 5 - OS SYSCTL, FIREWALL, & SWAP SETTINGS

## Prepare the kubernetes nodes (node1, node2, node3)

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


# STEP 6 - DOCKER INSTALL


## **Install docker engine**

```
{
apt install -y apt-transport-https ca-certificates curl gnupg-agent software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | apt-key add -
add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
apt-cache policy docker-ce 
apt update && apt install -y docker-ce=5:20.10.0~3-0~ubuntu-focal docker-ce-cli=5:20.10.0~3-0~ubuntu-focal docker-ce-rootless-extras=5:20.10.0~3-0~ubuntu-focal containerd.io 
}
```



# STEP 7 - KUBERNETES STORAGE PLUGINS INSTALL

## Enable Kubernetes storage dependency (Longhorn)

```
{
sudo apt install nfs-common -y
sudo systemctl enable iscsid
}
```

# STEP 8 - KUBERNETES CLUSTER CONFIGURATION

## Bring up Kubernetes cluster - Create cluster.yml configuration below

-copy and paste-

```
cat >>cluster.yml<<EOF 
cluster_name: mycluster
nodes:
  # Controlplane & Etcd nodes
  - address: 172.16.16.173
    user: root
    role:
      - controlplane
      - etcd
      - worker
    hostname_override: worker1
  # Worker nodes
  - address: 172.16.16.174
    user: root
    role:
      - controlplane
      - etcd
      - worker
    hostname_override: worker2
  - address: 172.16.16.175
    user: root
    role:
      - controlplane
      - etcd
      - worker
    hostname_override: worker3
EOF
```

# STEP 9 - Bring up the cluster configuration

```
rke up --config cluster.yml
``` 
OR

``` 
rke up
``` 



# STEP 10  - KUBECTL SETUP FOR KUBERNETES CLUSTER MANAGEMENT

**Once this command completed provisioning the cluster, you will have cluster state file (cluster.rkestate) and kube config file (kube_config_cluster.yml) in the current directory.**

```
mkdir ~/.kube
cp kube_config_cluster.yml ~/.kube/config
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

