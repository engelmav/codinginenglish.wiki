1. Switch to local dev k8s context.
2. k exec -it cie-db-<container-hash> -- /bin/bash or connect via MetalLB (if present in something like microk8s)
3. make schema changes
4. test
5. capture DDL into a file or wherever
6. login to prod database and run DDL

(No Alembic...yet?)