# Run this script on each cluster node for Clean-up and re-setup


 ###  WARNING: This will delete all docker cluster data of your Cluster node
Run as root

```
{
docker system prune
docker container stop $(docker container ls -aq)
docker container rm $(docker container ls -aq)
docker rmi $(docker images -aq)
docker volume prune
rm -rf /etc/kubernetes/ /var/lib/kubelet/ /var/lib/etcd/
reboot
}
```