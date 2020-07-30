# Setup your kubectl for DigitalOcean

Download the DO k8s config file. If you are using this in conjunction with a local dev k8s (or other), merge with that one by moving the DO k8s config into `~/.kube` and adding setting the `KUBECONFIG` environment variable,

```bash
echo export KUBECONFIG=<your config file>:<cie config file> >> ~/.bashrc
```

Set up config for private repo cie-api
```bash
kubectl create secret generic regcred \
  --from-file=.dockerconfigjson=/home/<your user>/.docker/config.json \
  --type=kubernetes.io/dockerconfigjson
```

# Deploying/updating images

 ```bash
docker build -t <repo>/cie-api:latest && docker push vengelmann/cie-api
```
# k8s Loadbalancer, Ingress, TLS

https://www.digitalocean.com/community/questions/cert-manager-does-not-issue-a-certificate

## Install cert-manager

Keep up to date by using direct documentation from cert-manager here: https://cert-manager.io/docs/installation/kubernetes/

### Create an Ingress
```bash
kubectl apply k8s/ingress-nginx/mandatory.yaml
```

### Create an ingress resource (to be parameterized in node) - be sure to change cert to prod or stg depending on environment

```bash
kubectl apply k8s/cie-ingress[-prod].yaml
```

### Verify cert:
```
k get certificate.cert-manager.io --all-namespaces
```

# Deploy Guacamole (remote desktop)

Set up the Guacamole file.

*WARNING*: Do not commit to git without encryption.

```
openid-authorization-endpoint=https://dev-nougy3g5.auth0.com/authorize
openid-jwks-endpoint=https://dev-nougy3g5.auth0.com/.well-known/jwks.json
openid-issuer=https://dev-nougy3g5.auth0.com/
openid-redirect-uri=https://remote.codinginenglish.com/guacamole
openid-client-id=<get from auth0>
mysql-hostname=cie-db
mysql-database=guacamole_db
mysql-username=guacamole_user
mysql-password=$GUAC_DB_PASSWD
```

where `$GUAC_DB_PASSWD` is defined in the Guacamole Database section of this guide.

```
k apply -f cie-deploy-guac[-prod].yaml 
```

Note: append `-prod` if deploying to prod. https://github.com/engelmav/codinginenglish/issues/17