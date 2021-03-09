1. Switch to local dev k8s context.
2. k exec -it cie-db-<container-hash> -- /bin/bash or connect via MetalLB (if present in something like microk8s)
3. make schema changes