### 1. Add the repo for getting the latest version:
```
$ wget http://mirrors.aliyun.com/docker-ce/linux/centos/docker-ce.repo -O /etc/yum.repos.d/docker-ce.repo
$ yum install docker-ce-<VERSION-STRING> docker-ce-cli-<VERSION-STRING> containerd.io

```
If manually download rpm from https://download.docker.com/linux/centos/
```
yum install nfs-utils 
nfs exports settings:
```

cni0 IP address wrong, check the cni0 and flannel subnet.env
```
$ ifconfig
cni0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 172.XXXX netmask 255.255.255.0  broadcast 172.XXXX


```
iptables -P OUTPUT ACCEPT && iptables -P FORWARD ACCEPT && iptables -F && iptables -L -n

systemctl stop kubelet && systemctl stop docker && ifconfig cni0 down && ifconfig flannel.1 down && ifconfig docker0 down && ip link delete cni0 && ip link delete flannel.1 && systemctl start docker && systemctl start kubelet
```
$ vim /run/flannel/subnet.env 
```
delete the wrong cni
```
$ ifconfig cni0 down
$ ip link delete cni0
``` 



####For changing the port range of NodePort
http://www.thinkcode.se/blog/2019/02/20/kubernetes-service-node-port-range
Take care of the backup file automatically generated in the same direction. Delete the bakupfile and the api-server pod would restart using the updated yaml. 