```
root@clustermgmt:~# docker ps -a
CONTAINER ID        IMAGE                    COMMAND             CREATED             STATUS                        PORTS               NAMES
c25a5304eba1        rancher/rancher:latest   "entrypoint.sh"     22 minutes ago      Restarting (1) 1 second ago                       frosty_diffie

```



`docker ps -a c25a5304eba1`

```
docker logs --tail 50 --follow --timestamps c25a5304eba1
```

```
root@clustermgmt:~# docker logs --tail 50 --follow --timestamps c25a5304eba1
2024-01-30T09:04:48.321031711Z ERROR: Rancher must be ran with the --privileged flag when running outside of Kubernetes
2024-01-30T09:04:50.159194705Z ERROR: Rancher must be ran with the --privileged flag when running outside of Kubernetes
2024-01-30T09:04:51.286105252Z ERROR: Rancher must be ran with the --privileged flag when running outside of Kubernetes
2024-01-30T09:04:52.643604411Z ERROR: Rancher must be ran with the --privileged flag when running outside of Kubernetes
2024-01-30T09:04:54.352067706Z ERROR: Rancher must be ran with the --privileged flag when running outside of Kubernetes
2024-01-30T09:04:56.855725206Z ERROR: Rancher must be ran with the --privileged flag when running outside of Kubernetes
2024-01-30T09:05:00.892150708Z ERROR: Rancher must be ran with the --privileged flag when running outside of Kubernetes
2024-01-30T09:05:23.290116112Z ERROR: Rancher must be ran with the --privileged flag when running outside of Kubernetes
2024-01-30T09:05:46.998555281Z ERROR: Rancher must be ran with the --privileged flag when running outside of Kubernetes
2024-01-30T09:06:13.459208198Z ERROR: Rancher must be ran with the --privileged flag when running outside of Kubernetes
2024-01-30T09:07:05.507142069Z ERROR: Rancher must be ran with the --privileged flag when running outside of Kubernetes
2024-01-30T09:08:06.312784464Z ERROR: Rancher must be ran with the --privileged flag when running outside of Kubernetes
2024-01-30T09:09:07.147905774Z ERROR: Rancher must be ran with the --privileged flag when running outside of Kubernetes
2024-01-30T09:10:07.950898499Z ERROR: Rancher must be ran with the --privileged flag when running outside of Kubernetes
2024-01-30T09:11:08.778209794Z ERROR: Rancher must be ran with the --privileged flag when running outside of Kubernetes
2024-01-30T09:12:09.640913618Z ERROR: Rancher must be ran with the --privileged flag when running outside of Kubernetes
2024-01-30T09:13:10.488467156Z ERROR: Rancher must be ran with the --privileged flag when running outside of Kubernetes
2024-01-30T09:14:11.355881147Z ERROR: Rancher must be ran with the --privileged flag when running outside of Kubernetes
2024-01-30T09:15:12.191756693Z ERROR: Rancher must be ran with the --privileged flag when running outside of Kubernetes
2024-01-30T09:16:13.198758605Z ERROR: Rancher must be ran with the --privileged flag when running outside of Kubernetes
2024-01-30T09:17:14.087075352Z ERROR: Rancher must be ran with the --privileged flag when running outside of Kubernetes
2024-01-30T09:18:14.918827639Z ERROR: Rancher must be ran with the --privileged flag when running outside of Kubernetes
2024-01-30T09:19:15.840915130Z ERROR: Rancher must be ran with the --privileged flag when running outside of Kubernetes
2024-01-30T09:20:16.684879822Z ERROR: Rancher must be ran with the --privileged flag when running outside of Kubernetes
2024-01-30T09:21:17.509884425Z ERROR: Rancher must be ran with the --privileged flag when running outside of Kubernetes
2024-01-30T09:22:18.381250984Z ERROR: Rancher must be ran with the --privileged flag when running outside of Kubernetes
2024-01-30T09:23:19.705760202Z ERROR: Rancher must be ran with the --privileged flag when running outside of Kubernetes
2024-01-30T09:24:20.603143866Z ERROR: Rancher must be ran with the --privileged flag when running outside of Kubernetes
2024-01-30T09:25:21.480965815Z ERROR: Rancher must be ran with the --privileged flag when running outside of Kubernetes
2024-01-30T09:26:53.307480405Z ERROR: Rancher must be ran with the --privileged flag when running outside of Kubernetes
2024-01-30T09:26:54.391419837Z ERROR: Rancher must be ran with the --privileged flag when running outside of Kubernetes
2024-01-30T09:26:55.517370507Z ERROR: Rancher must be ran with the --privileged flag when running outside of Kubernetes
2024-01-30T09:26:56.850958619Z ERROR: Rancher must be ran with the --privileged flag when running outside of Kubernetes
2024-01-30T09:26:58.523831202Z ERROR: Rancher must be ran with the --privileged flag when running outside of Kubernetes
2024-01-30T09:27:00.966526682Z ERROR: Rancher must be ran with the --privileged flag when running outside of Kubernetes
2024-01-30T09:27:05.008640670Z ERROR: Rancher must be ran with the --privileged flag when running outside of Kubernetes
2024-01-30T09:27:12.432097089Z ERROR: Rancher must be ran with the --privileged flag when running outside of Kubernetes
2024-01-30T09:27:26.220272750Z ERROR: Rancher must be ran with the --privileged flag when running outside of Kubernetes
2024-01-30T09:27:53.001647025Z ERROR: Rancher must be ran with the --privileged flag when running outside of Kubernetes
2024-01-30T09:28:45.210260677Z ERROR: Rancher must be ran with the --privileged flag when running outside of Kubernetes
```

