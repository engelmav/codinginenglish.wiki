1. Docker Credentials for k8s
```
# set up docker credentials
kubectl create secret generic regcred \
  --from-file=.dockerconfigjson=/home/<your user>/.docker/config.json \
  --type=kubernetes.io/dockerconfigjson
```
2. Database Credentials, Schema for API and Guac
Follow Database Steps here: https://github.com/engelmav/codinginenglish/wiki/(DevOps)---Database

3. Deploy Redis
https://github.com/engelmav/codinginenglish/wiki/(DevOps)---API-and-Redis
(*NOTE:* You will need to update the API component's Redis password, or change it to match)

4. Deploy API
https://github.com/engelmav/codinginenglish/wiki/(DevOps)---API-and-Redis#deploy-api

4. Deploy WebApp
https://github.com/engelmav/codinginenglish/wiki/(DevOps)-WebApp#deploy-cie-webapp

Note - the rest of these steps are not in the best order. I went by vague memory and also this guide: https://cert-manager.io/docs/tutorials/acme/ingress/#step-6-configure-let-s-encrypt-issuer.

5. Set up Cert Manager
```
kubectl create namespace cert-manager
kubectl apply -f https://github.com/jetstack/cert-manager/releases/download/v1.1.0/cert-manager.crds.yaml

helm install  cert-manager jetstack/cert-manager --namespace cert-manager   --version v1.1.0
```
6. Deploy the nginx ingress
```
k apply -f $REPO_HOME/k8s/ingress-nginx-controller/mandatory.yaml
```
7. Deploy the mappings between the ingress, subdomains and their respective TLS certs (that don't exist yet)
```
k apply -f$REPO_HOME/k8s/cie-ingress-prod.yaml 
```

8. Prod (Certificate) Cluster Issuer
Modify $REPO_HOME/k8s/issuers/prod-issuer.yaml with a valid email address, such as vincent dot engelmann one at g mail dot com. Then apply it:
```
k apply -f $REPO_HOME/issuers/prod-issuer.yaml 
```
Ensure the issuance was successful by running
```
k describe clusterissuer letsencrypt-prod
```
`Status` should be `True`.

9. Deploy LoadBalancer
```
k apply -f $REPO_HOME/k8s/lb-ingress/cloud-generic.yaml
```
After deploying the LoadBalancer, keep checking for it to display its external address with 
k get services --all-namespaces and look for column "EXTERNAL-IP." After it acquires its IP address, you will probably need to update the A record for codinginenglish.com at Gandi.net.

10. Deploy Guacamole
https://github.com/engelmav/codinginenglish/wiki/Guacamole-(Remote-Desktop-Platform)#deploy-in-cie
