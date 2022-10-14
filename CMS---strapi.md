# k8s

codinginenglish/k8s/strapi-depl.yaml

# mysql config

strapi's mysql user is "strapiuser" - and the user needs to have mysql_native_password authentication, see https://www.digitalocean.com/community/questions/how-to-change-caching_sha2_password-to-mysql_native_password-on-a-digitalocean-s-managed-mysql-database

# Create strapi account
strapi needs a "mysql_native_password" user account, which is created with the following command:

```
CREATE USER 'your_user'@'your_server_ip ' IDENTIFIED WITH mysql_native_password BY 'your_password';
```