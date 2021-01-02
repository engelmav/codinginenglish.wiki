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

5. Deploy Ingress




