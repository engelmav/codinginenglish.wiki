# Database Setup
1. Setup Secrets
```
CIE_DB_PASSWORD=<your chosen password>
CIE_DB_ROOT_PASSWORD=<your chosen root password>
kubectl create secret generic cie-db-user-creds \
      --from-literal=MYSQL_USER=appuser \
      --from-literal=MYSQL_PASSWORD=$CIE_DB_PASSWORD \
      --from-literal=MYSQL_ROOT_PASSWORD=$CIE_DB_ROOT_PASSWORD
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
    GRANT SELECT,INSERT,UPDATE,DELETE ON cie.* TO 'appuser'@'<host>';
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
k exec -i <mysql-pod> -- mysql -uroot -p<mysql root password> < $REPO/guac/initdb.sql
```
The output that produces may change faster than this documentation, so I'm leaving an initdb.sql script in the `guac/` directory. `$REPO` is whatever path the `codinginenglish` repo directory resides in.

*WARNING*: This script will create a default guacadmin/guacadmin user, so you must change its password.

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