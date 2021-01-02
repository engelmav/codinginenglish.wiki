# Pods on nodes

get nodes:
```
kubectl get nodes
```

Pods on nodes:
```
kubectl get pods --all-namespaces -o wide --field-selector spec.nodeName=<node>
```

# Multiple terminated k8s pods

try deleting pods,

```
kubectl get pods | grep 'Terminating' | awk '{ print $1 }' | xargs kubectl delete pod --grace-period=0 --force
```

Check Prod DB
```
kubectl exec --stdin --tty <db pod> -- /bin/bash
```