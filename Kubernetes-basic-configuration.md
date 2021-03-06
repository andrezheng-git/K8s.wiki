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

### 5.



