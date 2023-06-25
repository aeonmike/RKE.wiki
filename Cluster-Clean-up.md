# Run this script on each cluster node for Clean-up and re-setup

Run as root

```
{
docker system prune
docker container stop $(docker container ls -aq)
docker container rm $(docker container ls -aq)
docker rmi $(docker images -aq)
docker volume prune
rm -f /etc/kubernetes/
reboot
}
```