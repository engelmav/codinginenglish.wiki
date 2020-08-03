# k8s config highlights
## deploy
Setup in k8s as follows,
```bash
kubectl apply -f k8s/cie-deploy-guac.yaml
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

## guac config
We're using Auth0 to keep the VMs secure behind Guacamole.

guacamole.properties is bundled with the docker image. within it are the open id [CIE Auth0 application settings](https://manage.auth0.com/dashboard/us/dev-nougy3g5/).

there are two guacamole auth extensions also bundled. ORDER MATTERS! You want to keep openid extension loading BEFORE the mysql extension.

prod: https://remote.codinginenglish.com/guacamole

# guac admin

Used for permissioning. https://remote-admin.codinginenglish.com/guacamole

### Frontend Peculiarities
There is a known issue where using Guacamole viewer in an iframe causes loss of focus on the iframe. There is logic to get around this within the Guacamole `IFrame` instance, using a React `ref`.
