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

Install cert-manager
```bash
kubectl create namespace cert-manager
kubectl apply k8s/cert-manager/cert-manager.yaml
```

Create an Ingress
```bash
kubectl apply k8s/ingress-nginx/mandatory.yaml
```

Create an ingress resource (to be parameterized in node) - be sure to change cert to prod or stg depending on environment

```bash
kubectl apply k8s/cie-ingress[-prod].yaml
```

Verify cert:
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

# Database Setup
1. Setup Secrets
```
kubectl create secret generic cie-db-user-creds \
      --from-literal=MYSQL_USER=appuser \
      --from-literal=MYSQL_PASSWORD=<your cie instance app passwd here> \
      --from-literal=MYSQL_ROOT_PASSWORD=<your cie instance root db passwd>
```
2. Deploy MySQL
```
k apply -f cie-deploy-db[-prod].yaml
```
3. Set up permissions and schema
After setting up the secrets, you can pipe this into the running mysql pod:
```
k exec -i <mysql-pod> -- mysql -uroot -p<mysql root password> << END
    CREATE USER 'appuser'@'<host>' IDENTIFIED BY '<mysql app passwd here>';
    GRANT SELECT,INSERT,UPDATE,DELETE ON cie TO 'appuser'@'<host>';
END
```
where `<host>` is the pod accessing the database.
 
And the CIE database schema,
```
k exec -i <mysql-pod> -- mysql -uroot -p<mysql root password> < codinginenglish/api/database/schema.sql
```

## Guacamole database
The below is derived from original [apache guacamole docs](https://github.com/apache/guacamole-client/blob/master/guacamole-docker/README.md#deploying-guacamole-with-mysql-authentication).

1. Create secret for database
```
kubectl create secret generic cie-db-guac-creds \
      --from-literal=MYSQL_USER=guacamole_user \
      --from-literal=MYSQL_PASSWORD=<your guac instance passwd here>
```
*NOTE:* retain this MYSQL_PASSWORD value in a safe place for use in step 4.

2. Get or generate the Guacamole schema initialization script
According to the Guacamole docs here, you can generate the guac init sql like this, which is what I did to kick off the first CIE platform install:
```
docker run --rm guacamole/guacamole /opt/guacamole/bin/initdb.sh --mysql > initdb.sql
```
3. Add this schema to the existing `cie` mysql database.
```
k exec -i <mysql-pod> -- mysql -uroot -p<mysql root password> < $YOUR_DIR/initdb.sql
```
The output that produces may change faster than this documentation, so I'm leaving an initdb.sql script in the `guac/` directory.

4. Add the Guacamole user

```
k exec -i <mysql-pod> -- mysql -uroot -p<mysql root password> << END
    CREATE USER 'guacamole_user'@'<host>' IDENTIFIED BY '<your guacamole passwd';
    GRANT SELECT,INSERT,UPDATE,DELETE ON guacamole_db.* TO 'guacamole_user'@'<host>';
END
```
*NOTE:* This must be the password you noted in step 1.

# Database Backup
```
k exec -it <cie-db-pod-name> -- mysqldump --databases cie guacamole_db -uroot -p > $YOUR_DIR/cie-data-dump
```
where `$YOUR_DIR` is wherever you want to store it.