# Platform layer

Cluster-wide components installed once per cluster. Apply after the base
cluster is up (see repo root `README.md` for the kubeadm bootstrap) and
before applying `kubernetes/base/`.

Install order:

```bash
# 1. Ingress controller (binds :80 and :443 on every node via hostNetwork)
kubectl apply -f platform/ingress-nginx.yaml

# 2. cert-manager (CRDs + controllers + webhook)
kubectl apply --server-side -f https://github.com/cert-manager/cert-manager/releases/download/v1.15.3/cert-manager.yaml
kubectl -n cert-manager rollout status deploy/cert-manager-webhook --timeout=180s

# 3. Let's Encrypt ClusterIssuer (edit the email first)
kubectl apply -f platform/clusterissuer.yaml

# 4. Namespace-level ingress resources (apply AFTER kubernetes/base is deployed)
kubectl apply -f platform/ingresses.yaml
```

Dashboards resolve at:

| Service     | URL                                           |
|-------------|-----------------------------------------------|
| App         | https://app.cloudenvironment.online           |
| Grafana     | https://grafana.cloudenvironment.online       |
| Prometheus  | https://prometheus.cloudenvironment.online    |
| Argo CD     | https://argocd.cloudenvironment.online        |

Prometheus is protected with basic auth. Replace `platform/prom-basic-auth.secret.example.yaml` with your own `htpasswd` output before applying.
