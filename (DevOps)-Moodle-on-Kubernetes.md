Install with Helm (integrate with CIE DB later) - https://bitnami.com/stack/moodle/helm

If k8s API incompatible (as with k3d), [download manifests and rewrite](https://stackoverflow.com/a/59038999/1258020).


helm install moodle ./
NAME: moodle
LAST DEPLOYED: Sat May 21 14:40:33 2022
NAMESPACE: default
STATUS: deployed
REVISION: 1
TEST SUITE: None
NOTES:
CHART NAME: moodle
CHART VERSION: 14.1.1
APP VERSION: 4.0.1** Please be patient while the chart is being deployed **

1. Get the Moodle&trade; URL:

  NOTE: It may take a few minutes for the LoadBalancer IP to be available.
        Watch the status with: 'kubectl get svc --namespace default -w moodle'

  export SERVICE_IP=$(kubectl get svc --namespace default moodle --template "{{ range (index .status.loadBalancer.ingress 0) }}{{ . }}{{ end }}")
  echo "Moodle&trade; URL: http://$SERVICE_IP/"

2. Get your Moodle&trade; login credentials by running:

  echo Username: user
  echo Password: $(kubectl get secret --namespace default moodle -o jsonpath="{.data.moodle-password}" | base64 --decode)

To port forward until we can figure out how to make lb work in k3d,
```
k port-forward deployment/moodle 8080:8080
```


