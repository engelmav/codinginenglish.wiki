# k8s config highlights
## deploy
Setup in k8s as follows,
```bash
kubectl apply -f k8s/cie-deploy-guac.yaml
```
## guac config
We're using Auth0 to keep the VMs secure behind Guacamole.

guacamole.properties is bundled with the docker image. within it are the open id [CIE Auth0 application settings](https://manage.auth0.com/dashboard/us/dev-nougy3g5/).

there are two guacamole auth extensions also bundled. ORDER MATTERS! You want to keep openid extension loading BEFORE the mysql extension.

prod: https://remote.codinginenglish.com/guacamole

# guac admin

Used for permissioning. https://remote-admin.codinginenglish.com/guacamole

### Frontend Peculiarities
There is a known issue where using Guacamole viewer in an iframe causes loss of focus on the iframe. There is logic to get around this within the Guacamole `IFrame` instance, using a React `ref`.
