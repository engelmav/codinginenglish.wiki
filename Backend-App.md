# Deploy redis

via helm. https://bitnami.com/stack/redis/helm

Get or set redis password. Add to secrets for use with the api component (to be deployed next).

# Deploy app layer
Ensure db credentials configured in k8s - see [here](https://github.com/engelmav/codinginenglish/wiki/Ops#cie-database)

Deploy via kubectl:
```
./deploy-api -e [prod|dev] | k apply -f -
```