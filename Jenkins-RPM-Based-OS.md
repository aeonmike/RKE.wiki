# Jenkins Installation in RPM Based OS

# CentOS / RHEL / Rockylinux 8


Copy and paste to new Install OS

```
{
echo 'Disabled SELINUX'
sleep 2s
sed -re 's/^SELINUX=enforcing/SELINUX=disabled/' -i /etc/selinux/config
sysctl --system
systemctl stop firewalld
systemctl disable firewalld
}
```



```
{
sudo dnf -y install java-11-openjdk
java -version
sudo dnf -y install wget
sudo wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/redhat-stable/jenkins.repo
sudo rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io.key
sudo dnf repolist
sudo dnf install jenkins
}
```

```
{
sudo systemctl start jenkins
sudo systemctl enable jenkins
systemctl status jenkins
}
```


sudo cat /var/lib/jenkins/secrets/initialAdminPassword


# NGINX Reverse Proxy for Jenkins - CentOS / RHEL / ROCKYLINUX

{
sudo yum -y install nginx nano
sudo dnf -y install epel-release
sudo yum -y install certbot python3-certbot-nginx
}


## Copy and Paste Config

```
sudo nano /etc/nginx/conf.d/jenkins.conf
```

```
################################################
# Jenkins Nginx Proxy configuration
#################################################
upstream jenkins {
  server 127.0.0.1:8080 fail_timeout=0;
}

server {
  listen 80;
  server_name yourservername.example.com;

  location / {
    proxy_set_header        Host $host:$server_port;
    proxy_set_header        X-Real-IP $remote_addr;
    proxy_set_header        X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header        X-Forwarded-Proto $scheme;
    proxy_pass              http://127.0.0.1:8080;
    # Required for new HTTP-based CLI
    proxy_http_version 1.1;
    proxy_request_buffering off;
    proxy_buffering off; # Required for HTTP-based CLI to work over SSL
  }
}
```

```
{
sudo nginx -t
sudo systemctl enable --now nginx
sudo systemctl restart nginx
}
```



## Install FREE SSL - Letsencrypt

Input necessary input

export DOMAIN="yourjenkinsdomain.example.com"
export ALERTS_EMAIL="youremail@example.com"

example I'll input my info.

```
export DOMAIN="jenkins.devsecops-academe.com"
export ALERTS_EMAIL="mike.cabalin@gmail.com"
```

```
sudo certbot --nginx --redirect -d $DOMAIN --preferred-challenges http --agree-tos -n -m $ALERTS_EMAIL --keep-until-expiring
```