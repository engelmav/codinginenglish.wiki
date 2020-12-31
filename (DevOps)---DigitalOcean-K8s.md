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

# Building/Publishing Images

 ```bash
sudo docker build -t <repo>/cie-api:latest && sudo docker push vengelmann/cie-api
# or
sudo docker build -t vengelmann/cie-web ./web/ && sudo docker push vengelmann/cie-web
```
# Deploying Apps

```
```

# k8s Loadbalancer, Ingress, TLS

https://www.digitalocean.com/community/questions/cert-manager-does-not-issue-a-certificate

## Install cert-manager

Keep up to date by using direct documentation from cert-manager here: https://cert-manager.io/docs/installation/kubernetes/

### Create an Ingress
```bash
kubectl apply k8s/ingress-nginx/mandatory.yaml
```

### Create an ingress resource (to be parameterized in node) - be sure to change cert to prod or stg depending on environment

```bash
kubectl apply k8s/cie-ingress[-prod].yaml
```

### Verify cert:
```
k get certificate.cert-manager.io --all-namespaces
```

