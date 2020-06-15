# Deploy app tier
Ensure db credentials configured in k8s - see [here](https://github.com/engelmav/codinginenglish/wiki/Ops#cie-database)

Deploy via kubectl:
```
./deploy-api -e [prod|dev] | k apply -f -
```

# Deploy redis

via helm. https://bitnami.com/stack/redis/helm

# Dev environment

## Redis

A local Kind/microk8s install will require you to create PersistentVolumes. To do so, run:

```
kubectl apply -f $THIS_REPO/k8s/cie-redis-dev.yaml
```

This will also require MetalLB for the LoadBalancer. Tweak the local IP if it doesn't fit.

Get or set redis password. Add to secrets for use with the api component (to be deployed next).
```
kubectl get secret --namespace default cie-redis -o jsonpath="{.data.redis-password}" | base64 --decode
```

## MySQL

See [database setup instructions](https://github.com/engelmav/codinginenglish/wiki/Ops---Database#database-setup).

