# Multiple terminated k8s pods

check node health,
```
kubectl get nodes
```

try deleting pods,

```
kubectl get pods | grep 'Terminating' | awk '{ print $1 }' | xargs kubectl delete pod --grace-period=0 --force
```