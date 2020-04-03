# About
## Guacamole (frontend HTTP server)
```bash
 sudo docker run --name some-guacamole \
    -v /home/ubuntu:/some-directory -e GUACAMOLE_HOME=/some-directory \
    -e GUACD_HOSTNAME=localhost \
    -e GUACD_PORT=4822 -d -p 8080:8080 \
    --network=host \
    guacamole/guacamole
```

## guacd (talks to VNC servers on hosts for remote access)
```bash
sudo docker run --name some-guacd -d -p 4822:4822 --network=host guacamole/guacd
```

Both the above docker commands exist in their k8s equivalent yaml in the `k8s` directory at the root of the `cie_platform` repo ([here](https://github.com/engelmav/cie_platform/tree/master/k8s)).

# k8s config highlights
## deploy
Setup in k8s as follows,
```bash
kubectl apply -f k8s/cie-deploy-guac.yaml
```
## guac config
We're using Auth0 to keep the VMs secure behind Guacamole.
### OpenId (Auth0 Integration)
#### Java .properties file
This is inlined in the k8s deployment yaml,
```
openid-authorization-endpoint=https://dev-nougy3g5.auth0.com/authorize
openid-jwks-endpoint=https://dev-nougy3g5.auth0.com/.well-known/jwks.json
openid-issuer=https://dev-nougy3g5.auth0.com/
openid-redirect-uri=http://$HOST:8080/guacamole
openid-client-id=$CLIENT_ID
openid-some-dummy=nothing
```
where `$HOST` is either your local development machine or your production Guacamole endpoint, and $CLIENT_ID resides in [the CIE Auth0 application settings](https://manage.auth0.com/dashboard/us/dev-nougy3g5/).
That last line `openid-some-dummy=nothing` prevents some other k8s config from being appended to the second to last line, `openid-client-id`.
#### the openid library
This is added using a persistent volume mount. The k8s _host_ currently must have the guacamole openid jar located in `/mnt/guaclib/extensions`. The library itself can be found and downloaded at http://guacamole.apache.org/releases/1.1.0/.

### Frontend Peculiarities
There is a known issue where using Guacamole viewer in an iframe causes loss of focus on the iframe. There is logic to get around this within the Guacamole `IFrame` instance, using a React `ref`.
