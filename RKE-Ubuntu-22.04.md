Set up a Highly Available Kubernetes Cluster using Rancher RKE
Follow this documentation to set up a highly available Kubernetes cluster on Ubuntu 20.04 LTS machines using Rancher's RKE.

This documentation guides you in setting up a cluster with three nodes all of which play master, etcd and worker role.

Virtual Environment
<pre>
Role	                FQDN	                        IP	          OS	        RAM	CPU
PFsenese FW	        pf.devsecops-academe.com        172.16.16.1	FreeBSD	        2G	2
Jenkins	                jenkins.devsecops-academe.com	172.16.16.110	Ubuntu 22.04	2G	2
docker	                docker.devsecops-academe.com	172.16.16.109	Ubuntu 22.04	2G	2
Rancher UI	        rancherui.devsecops-academe.com	172.16.16.108	Ubuntu 22.04	2G	2
Master, etcd, worker	master.devsecops-academe.com    172.16.16.172	Ubuntu 22.04	2G	2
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
ssh-copy-id root@172.16.16.172
ssh-copy-id root@172.16.16.174
ssh-copy-id root@172.16.16.175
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
Lab Setup
•	Master Node:        172.16.16.172 – master.devsecops-academe.com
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
#  Install Container runtime (Master and Worker nodes)

Install required packages

```
{
sudo apt install -y curl gnupg2 software-properties-common apt-transport-https ca-certificates
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
}
```

# Install containerd

```
sudo apt update
sudo apt install -y containerd.io
```

# Configure containerd and start service

```
sudo su -
mkdir -p /etc/containerd
containerd config default>/etc/containerd/config.toml
```

Restart containerd

```
sudo systemctl restart containerd
sudo systemctl enable containerd
systemctl status containerd
```

# Install docker-ce runtime

Add repo and Install packages

```
{
sudo apt update
sudo apt install -y curl gnupg2 software-properties-common apt-transport-https ca-certificates
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
sudo apt update
sudo apt install -y containerd.io docker-ce docker-ce-cli
}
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

# Install Kubernetes components Kubectl, kubeadm & kubelet

Install Kubernetes components like kubectl, kubelet and Kubeadm utility on all the nodes. Run following set of commands,


```

{
sudo apt update
sudo apt install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
}
```

```
sudo tee /etc/default/kubelet <<EOF
KUBELET_EXTRA_ARGS="--cgroup-driver=cgroupfs"
EOF
```

```
nano /etc/systemd/system/kubelet.service.d/10-kubeadm.conf
```

ADD

```
Environment="KUBELET_EXTRA_ARGS=--fail-swap-on=false"

```

```
systemctl daemon-reload
systemctl enable kubelet
systemctl restart kubelet
systemctl status  kubelet
```

# Initialize Kubernetes cluster with Kubeadm command

Now, we are all set to initialize Kubernetes cluster. Run the following Kubeadm command from the master node only.

```
sudo kubeadm init --control-plane-endpoint=master.devsecops-academe.com
```

# ADM join

Your Kubernetes control-plane has initialized successfully!

To start using your cluster, you need to run the following as a regular user:

  mkdir -p $HOME/.kube
  sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
  sudo chown $(id -u):$(id -g) $HOME/.kube/config

Alternatively, if you are the root user, you can run:

  export KUBECONFIG=/etc/kubernetes/admin.conf

You should now deploy a pod network to the cluster.
Run "kubectl apply -f [podnetwork].yaml" with one of the options listed at:
  https://kubernetes.io/docs/concepts/cluster-administration/addons/

**You can now join any number of control-plane nodes by copying certificate authorities**
**and service account keys on each node and then running the following as root:**

```
  kubeadm join master.devsecops-academe.com:6443 --token 4xpzfa.nh0yf9hy0nmmyatl \
        --discovery-token-ca-cert-hash sha256:044ba61f2048d6500768de8980cd85e285dc9ee8e4efe195bbb4555b6ac94f8c \
        --control-plane
```

**Then you can join any number of worker nodes by running the following on each as root:**

```
**kubeadm join master.devsecops-academe.com:6443 --token 4xpzfa.nh0yf9hy0nmmyatl \**
        **--discovery-token-ca-cert-hash sha256:044ba61f2048d6500768de8980cd85e285dc9ee8e4efe195bbb4555b6ac94f8c**
```


Output of above command,
 
As the output above confirms that control-plane has been initialize successfully. In output also we are getting set of commands for interacting the cluster and also the command for worker node to join the cluster.

So, to start interacting with cluster, run following commands from the master node,

```
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

Now, try to run following kubectl commands to view cluster and node status

```
kubectl cluster-info
kubectl get nodes
```

Join both the worker nodes to the cluster, command is already there is output, just copy paste on the worker nodes,

```
sudo kubeadm join master.devsecops-academe.com:6443 --token vt4ua6.wcma2y8pl4menxh2 \
   --discovery-token-ca-cert-hash sha256:0494aa7fc6ced8f8e7b20137ec0c5d2699dc5f8e616656932ff9173c94962a36
```

Check the nodes status from master node using kubectl command,

```
kubectl get nodes
```
 
As we can see nodes status is ‘NotReady’, so to make it active. We must install CNI (Container Network Interface) or network add-on plugins like Calico, Flannel and Weave-net.

# Install Calico Pod Network Add-on

Run following kubectl command to install Calico network plugin from the master node,

```
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.25.0/manifests/calico.yaml
```

Verify the status of pods in kube-system namespace,

```
kubectl get pods -n kube-system
```

```
kubectl get nodes
```
 

# Test Kubernetes Installation

To test Kubernetes installation, let’s try to deploy nginx based application and try to access it.

```
kubectl create deployment nginx-app --image=nginx --replicas=2
```

Check the status of nginx-app deployment

```
kubectl get deployment nginx-app
```

```
NAME        READY   UP-TO-DATE   AVAILABLE   AGE
nginx-app   2/2     2            2           68s
```

Expose the deployment as NodePort,

```
kubectl expose deployment nginx-app --type=NodePort --port=80 service/nginx-app exposed
```

Run following commands to view service status

```
kubectl get svc nginx-app
kubectl describe svc nginx-app
```
 
Use following command to access nginx based application,

```
curl http://<woker-node-ip-addres>:31246
```




















