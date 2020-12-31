# Docker Build API

```
sudo docker build -t vengelmann/cie-api ./api/ && sudo docker push vengelmann/cie-api
```

# Deploy API

Ensure db credentials configured in k8s - see [here](https://github.com/engelmav/codinginenglish/wiki/Ops#cie-database)

Deploy via kubectl:
```
./deploy-api -e [prod|dev] | k apply -f -
```

# Deploy redis

via helm. https://bitnami.com/stack/redis/helm

```
helm install cie-redis bitnami/redis
```

# Dev environment

## Redis

A local Kind/microk8s install will require you to create PersistentVolumes. To do so, run:

```
kubectl apply -f $THIS_REPO/k8s/cie-redis-dev.yaml
```

This config includes a MetalLB entry. Tweak the local IP if it doesn't fit, or use a port forward:

```
kubectl port-forward --namespace default svc/cie-redis-headless 6379:6379
```

Get or set redis password. Add to secrets for use with the api component.
```
kubectl get secret --namespace default cie-redis -o jsonpath="{.data.redis-password}" | base64 --decode
```

## MySQL

See [database setup instructions](https://github.com/engelmav/codinginenglish/wiki/Ops---Database#database-setup).

