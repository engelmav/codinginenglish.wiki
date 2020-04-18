# Deploy
Ensure db credentials configured in k8s - see [here](https://github.com/engelmav/codinginenglish/wiki/Ops#cie-database)

Deploy via kubectl:
```
./deploy-api -e [prod|dev] | k apply -f -
```