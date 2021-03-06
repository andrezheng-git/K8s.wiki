### 1. NFS

```
$ vi /etc/exports

/root/mounttest *(insecure,rw,sync,all_squash)

## to let the exports configuration 
$ exportfs -rv
```