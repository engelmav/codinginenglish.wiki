# Kubernetes Development Setup

If using k3d, 

```
mkdir ~/cie-data
k3d cluster create cie-local --volume ~/cie_data:/data --api-port 6550 -p "8081:80@loadbalancer"
kubectl apply -f $REPO/k8s/k3d-loadbalancer.yaml
<secrets creation>
kubectl apply -f $REPO/k8s/database/cie-deploy-db.yaml
mysql -uappuser -h 172.20.0.2 -p -P33060
```

If using microk8s, and you want to use kubectl,
```
microk8s.kubectl config view --raw > $HOME/.kube/microk8s.config
```

To enable load balancers in microk8s,
```
microk8s enable metallb
```

Get token for dashboard.
```
$ sudo microk8s.kubectl -n kube-system describe secret $token
```

Get loadbalancer (External IP) of frontend:
```
$ k get svc -o wide
```

# Building and Publishing Docker Images

```
$ docker build ./frontend/ -t vengelmann/cie-frontend
$ docker push vengelmann/cie-frontend
```

# Frontend Development Setup
To setup for frontend development, run the below in your command line:
```bash
git pull https://github.com/engelmav/cie_platform.git && \
    cd cie_platform/frontend && \
    npm install
```
## styleguidist
We use styleguidist for component-driven design. If you've run the setup steps above, you can run
```bash
npx styleguidist server
```
to start styleguidist.

# Infra Dependencies
## Redis

See [redis docs](https://github.com/engelmav/codinginenglish/wiki/Backend-App#dev-environment).

# Backend
