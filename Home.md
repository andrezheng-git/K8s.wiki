Welcome to the K8s wiki!

### Preparation
***
Kernel update:a higher kernel version would be better for kubeadm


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








