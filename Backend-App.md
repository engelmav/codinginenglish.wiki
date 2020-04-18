# Deploy
## Ensure db credentials configured in k8s
See [here](https://github.com/engelmav/codinginenglish/wiki/Ops#cie-database)
```
./deploy-api -e [prod|dev] | k apply -f -
```