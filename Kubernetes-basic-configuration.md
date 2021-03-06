### 1. NFS

```
## nfs server
$ vi /etc/exports

/root/mounttest *(insecure,rw,sync,all_squash)

## to let the exports configuration 
$ exportfs -rv

## to show the mount info on  server 
$ showmount

## nfs client
## to show the client mount info  
$ df 
```

### 2. Systemctl & Docker configuration
Different docker version, the conf files are different.
#### The .service start file configuration
```
$ systemctl status docker
docker.service - Docker Application Container Engine
**   Loaded: loaded (/usr/lib/systemd/system/docker.service; disabled; vendor preset: disabled)**
   Active: active (running) since Thu 2021-03-04 23:47:28 CST; 1 day 11h ago
     Docs: https://docs.docker.com
 Main PID: 87260 (dockerd)
    Tasks: 36
   Memory: 1.0G
   CGroup: /system.slice/docker.service
           └─87260 /usr/bin/dockerd -H fd:// --containerd=/run/containerd/containerd.sock
## /usr/lib/systemd/system/docker.service is the docker service start configuration file.

$ systemctl daemond-reload
$ systemctl restart docker
```

#### the daemon.json start configuration
```
$ cat /etc/docker/daemon.json
{
  "registry-mirrors": ["https://f4qs770y.mirror.aliyuncs.com"],
  "bip": "172.15.1.1/16"l  
}
```

### 3. network bridges
#### brctl
brctl is a bridge control tool. For docker and kubernetes, docker bridge and flannel would use network bridge to build the kubernetes cluster network. 
```
$ yum install bridge-utils

## kubernetes network clean
$ systemctl stop kubelet
$ systemctl stop docker
$ rm -rf /var/lib/cni/
$ rm -rf /var/lib/kubelet/*
$ rm -rf /etc/cni/
$ ifconfig cni0 down
$ ifconfig flannel.1 down
$ ifconfig docker0 down
$ ip link delete cni0
$ ip link delete flannel.1
$ systemctl start docker
$ systemctl start kublet
$ kubeadm reset

## docker default brdge confige
$ cat /etc/docker/daemon.json
{
 bip: "172.15.0.0"
}

## or 
dockerd --bridge== mybridge

## docker network check
$ docker network list
$ docker network inspect mybridge

```

### 4. docker pull speed up
Back up some docker mirror addresses
```
{
    "registry-mirrors": ["https://docker.mirrors.ustc.edu.cn", "http://hub-mirror.c.163.com", "https://registry.docker-cn.com"]
}
```

### 5. Yum Repository & Docker installation

#### A. Add the repo for getting the latest version:
```
$ wget http://mirrors.aliyun.com/docker-ce/linux/centos/docker-ce.repo -O /etc/yum.repos.d/docker-ce.repo
$ yum install docker-ce-<VERSION-STRING> docker-ce-cli-<VERSION-STRING> containerd.io
```
#### B. If manually download rpm from https://download.docker.com/linux/centos/
#### C. Add yum repo and directly install by yum
```
## to add the mainland mirror for docker yum repo
$ yum install yum-utils
$ yum-config-manager --add-repo http://mirrors.aliyun.com/docker-ce/linux/centos/docker-ce.repo

## to check the list of repo
$  ll /etc/yum.repos.d/

## clean the local cache 
$ yum clean all

```

### 6. Network check
cni0 IP address wrong, check the cni0 and flannel subnet.env
```
$ ifconfig
cni0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 172.XXXX netmask 255.255.255.0  broadcast 172.XXXX

## set iptalbes 
$ iptables -P OUTPUT ACCEPT && iptables -P FORWARD ACCEPT && iptables -F && iptables -L -n

$ systemctl stop kubelet && systemctl stop docker && ifconfig cni0 down && ifconfig flannel.1 down && ifconfig docker0 down && ip link delete cni0 && ip link delete flannel.1 && systemctl start docker && systemctl start kubelet

$ vim /run/flannel/subnet.env 
##delete the wrong cni

$ ifconfig cni0 down
$ ip link delete cni0
``` 

### 7. NodePort range configuration
For changing the port range of NodePort
[http://www.thinkcode.se/blog/2019/02/20/kubernetes-service-node-port-range](http://www.thinkcode.se/blog/2019/02/20/kubernetes-service-node-port-range)

** Take care of the backup file automatically generated in the same direction. Delete the bakupfile and the api-server pod would restart using the updated yaml. **



