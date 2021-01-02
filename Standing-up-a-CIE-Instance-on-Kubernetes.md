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


