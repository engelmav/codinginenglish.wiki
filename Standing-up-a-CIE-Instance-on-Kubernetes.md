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

5. Set up Cert Manager
```
kubectl create namespace cert-manager
kubectl apply -f https://github.com/jetstack/cert-manager/releases/download/v1.1.0/cert-manager.crds.yaml

helm install  cert-manager jetstack/cert-manager --namespace cert-manager   --version v1.1.0
```

```
k apply -f $REPO_HOME/k8singress-nginx-controller/mandatory.yaml
```







