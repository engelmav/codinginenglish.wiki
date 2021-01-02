# Deploy Redis

via helm. https://bitnami.com/stack/redis/helm

```
helm install cie-redis bitnami/redis
```


After Helm install, it might be useful to capture its output.

```
NAME: cie-redis
LAST DEPLOYED: Sat Jan  2 14:36:13 2021
NAMESPACE: default
STATUS: deployed
REVISION: 1
TEST SUITE: None
NOTES:
** Please be patient while the chart is being deployed **
Redis can be accessed via port 6379 on the following DNS names from within your cluster:

cie-redis-master.default.svc.cluster.local for read/write operations
cie-redis-slave.default.svc.cluster.local for read-only operations


To get your password run:

...(truncated)...

To connect to your Redis server:

1. Run a Redis pod that you can use as a client:
   kubectl run --namespace default cie-redis-client --rm --tty -i --restart='Never' \
    --env REDIS_PASSWORD=$REDIS_PASSWORD \
   --image docker.io/bitnami/redis:6.0.9-debian-10-r38 -- bash

2. Connect using the Redis CLI:
   redis-cli -h cie-redis-master -a $REDIS_PASSWORD
   redis-cli -h cie-redis-slave -a $REDIS_PASSWORD

To connect to your database from outside the cluster execute the following commands:

    kubectl port-forward --namespace default svc/cie-redis-master 6379:6379 &
    redis-cli -h 127.0.0.1 -p 6379 -a $REDIS_PASSWORD
```