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


# k8s resources and their verbs
In other words, things that you can permission for.
```
kubectl api-resources -o wide
```


```

# Check Prod DB
```
kubectl exec --stdin --tty <db pod> -- /bin/bash
```

# Check on Prod Redis
```
    kubectl port-forward --namespace default svc/cie-redis-master 6379:6379 &
    redis-cli -h 127.0.0.1 -p 6379 -a $REDIS_PASSWORD
```

# Can't connect to Redis in local dev. Getting WRONGPASS

Ensure you are pointing to the DO K8s context before port forwarding