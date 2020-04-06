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
