Welcome to the K8s wiki!

### Preparation
***
1. Kernel update:a higher kernel version would be better for kubeadm.  
$ wget https://cbs.centos.org/kojifiles/packages/kernel/4.9.220/37.el7/x86_64/kernel-4.9.220-37.el7.x86_64.rpm  
$ rpm -ivh kernel-4.9.220-37.el7.x86_64.rpm  
$ reoot  
$ uname -r  

2. Close selinux  
$ setenforce 0  
$ getenforce

3. Close swap portion  
$ cat vi /etc/fstab  
```
/dev/mapper/centos-home /home                   xfs     defaults        0 0
#/dev/mapper/centos-swap swap                    swap    defaults        0 0
/dev/mapper/vgdata-lv01 /data                   xfs     defaults        0 0
```
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$ reboot  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$ free -h  

### Docker install
***
docker mirror config:
$ cat /etc/docker/daemon.json
```
{"registry-mirrors": ["http://f1361db2.m.daocloud.io"]}
```

### Master install
***



### Node deploy.
***



### dashboard deploy.
***



### Create admin and binding role for dashboard

$ cat admin-user.yaml  

```
apiVersion: v1  
 kind: ServiceAccount  
metadata:  
 name: admin-user  
 namespace: kube-system  
```


$ kubectl create -f admin-user.yaml


$ cat admin-user-role-binding.yaml
```
apiVersion: rbac.authorization.k8s.io/v1beta1  
kind: ClusterRoleBinding  
metadata:  
  name: admin-user  
roleRef:  
  apiGroup: rbac.authorization.k8s.io  
  kind: ClusterRole  
  name: cluster-admin  
subjects:  
- kind: ServiceAccount  
  name: admin-user  
  namespace: kube-system  
```

$ kubectl create -f  admin-user-role-binding.yaml


$ kubectl -n kube-system describe secret $(kubectl -n kube-system get secret | grep admin-user | awk '{print $1}')

Get a token to login.








