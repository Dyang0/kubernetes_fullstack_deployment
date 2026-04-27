# ArgoCD with Ingress Configuration Guide

This guide covers deploying ArgoCD alongside your webapp using Helm and configuring ingress to differentiate traffic between the webapp and ArgoCD instance.

## Prerequisites

- Kubernetes cluster with ingress-nginx controller installed
- Helm 3.x installed
- kubectl configured with cluster access
- DNS configured for your load balancer

## Step 1: Install ArgoCD using Helm

### Add ArgoCD Helm Repository
```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update
```

### Create ArgoCD Namespace
```bash
kubectl create namespace argocd
```

### Create ArgoCD Helm Values File
Create `argocd-values.yaml` with ingress configuration:

```yaml
# argocd-values.yaml
global:
  domain: your-domain.com

server:
  ingress:
    enabled: true
    ingressClassName: nginx
    hosts:
      - argocd.your-domain.com
    paths:
      - /
    pathType: Prefix
    annotations:
      nginx.ingress.kubernetes.io/ssl-redirect: "true"
      nginx.ingress.kubernetes.io/force-ssl-redirect: "true"
      nginx.ingress.kubernetes.io/backend-protocol: "GRPC"
    tls:
      - secretName: argocd-server-tls
        hosts:
          - argocd.your-domain.com

configs:
  params:
    server.insecure: true  # Required for ingress
```

### Deploy ArgoCD with Helm
```bash
helm upgrade --install argocd argo/argo-cd \
  --namespace argocd \
  --values argocd-values.yaml \
  --version 5.51.6
```

## Step 2: Configure DNS and Ingress Routing

### Understanding Traffic Differentiation

With ingress-nginx, traffic differentiation is handled through **host-based routing**:

1. **Webapp Traffic**: `webapp.your-domain.com` → Your webapp pods
2. **ArgoCD Traffic**: `argocd.your-domain.com` → ArgoCD server pods

### DNS Configuration

Configure your DNS provider to point both subdomains to the same load balancer:

```
webapp.your-domain.com  → CNAME → your-nlb-dns-name.elb.region.amazonaws.com
argocd.your-domain.com  → CNAME → your-nlb-dns-name.elb.region.amazonaws.com
```

### Update Webapp Ingress Configuration

Ensure your webapp's ingress uses a different hostname. Update `webapp/values-prod.yaml`:

```yaml
# webapp/values-prod.yaml
ingress:
  enabled: true
  className: nginx
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
  hosts:
    - host: webapp.your-domain.com  # Different subdomain
      paths:
        - path: /
          pathType: Prefix
  tls:
    - secretName: webapp-tls
      hosts:
        - webapp.your-domain.com
```

## Step 3: Deploy Applications

### Deploy Webapp
```bash
helm upgrade --install webapp ./webapp \
  --namespace prod \
  --create-namespace \
  --values ./webapp/values-prod.yaml
```

### Verify Ingress Resources
```bash
# Check ArgoCD ingress
kubectl get ingress -n argocd

# Check webapp ingress  
kubectl get ingress -n prod

# Check all ingress rules
kubectl get ingress --all-namespaces
```

## Step 4: Configure ArgoCD Repository and Application

### Get ArgoCD Initial Password
```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

### Access ArgoCD UI
Navigate to `https://argocd.your-domain.com` and login with:
- Username: `admin`
- Password: (from previous step)

### Add Repository via CLI (Alternative)
```bash
# Install ArgoCD CLI
curl -sSL -o argocd-linux-amd64 https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64
sudo install -m 555 argocd-linux-amd64 /usr/local/bin/argocd

# Login to ArgoCD
argocd login argocd.your-domain.com

# Add repository
argocd repo add https://gitlab.core.sapns2.us/scs-sei-internal/repo-daniel-env.git \
  --username <username-or-any-string> \
  --password <your-PAT-or-token>

# Create application
argocd app create prod \
  --repo https://gitlab.core.sapns2.us/scs-sei-internal/repo-daniel-ingress.git \
  --path webapp \
  --dest-server https://kubernetes.default.svc \
  --dest-namespace prod \
  --values values-prod.yaml
```

## Step 5: Traffic Flow Verification

### Complete Traffic Flow Diagram

```
Internet Request
       │
       ▼
┌─────────────────────────────────────┐
│          AWS NLB                    │
│  your-nlb.elb.amazonaws.com         │
│  (Same load balancer for both)      │
└─────┬─────────────────────┬─────────┘
      │                     │
      ▼                     ▼
┌─────────────────┐   ┌─────────────────┐
│ Host Header:    │   │ Host Header:    │
│ webapp.domain   │   │ argocd.domain   │
└─────┬───────────┘   └─────┬───────────┘
      │                     │
      ▼                     ▼
┌─────────────────┐   ┌─────────────────┐
│ ingress-nginx   │   │ ingress-nginx   │
│ Routes to:      │   │ Routes to:      │
│ webapp service  │   │ argocd service  │
└─────┬───────────┘   └─────┬───────────┘
      │                     │
      ▼                     ▼
┌─────────────────┐   ┌─────────────────┐
│ Webapp Pods     │   │ ArgoCD Pods     │
│ (namespace:prod)│   │ (namespace:argocd)│
└─────────────────┘   └─────────────────┘
```

### Test Connectivity
```bash
# Test webapp
curl -H "Host: webapp.your-domain.com" http://your-nlb-dns-name

# Test ArgoCD
curl -H "Host: argocd.your-domain.com" http://your-nlb-dns-name

# Or with actual DNS
curl https://webapp.your-domain.com
curl https://argocd.your-domain.com
```

## Step 6: SSL/TLS Configuration (Optional)

### Using cert-manager for Automatic Certificates

Install cert-manager:
```bash
helm repo add jetstack https://charts.jetstack.io
helm repo update

helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager \
  --create-namespace \
  --set installCRDs=true
```

Create ClusterIssuer:
```yaml
# letsencrypt-issuer.yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: your-email@domain.com
    privateKeySecretRef:
      name: letsencrypt-prod
    solvers:
    - http01:
        ingress:
          class: nginx
```

Apply and update ingress annotations:
```bash
kubectl apply -f letsencrypt-issuer.yaml
```

Add to both ingress resources:
```yaml
annotations:
  cert-manager.io/cluster-issuer: "letsencrypt-prod"
```

## Troubleshooting

### Check Ingress Controller Status
```bash
kubectl get pods -n ingress-nginx
kubectl logs -n ingress-nginx deployment/ingress-nginx-controller
```

### Verify Host-Based Routing
```bash
# Check ingress rules
kubectl describe ingress -n argocd
kubectl describe ingress -n prod

# Test with curl and host headers
curl -v -H "Host: argocd.your-domain.com" http://your-load-balancer-ip
curl -v -H "Host: webapp.your-domain.com" http://your-load-balancer-ip
```

### Common Issues

1. **Both apps respond to same domain**: Check ingress host configurations
2. **ArgoCD redirects to HTTPS**: Ensure `server.insecure: true` in ArgoCD values
3. **502 Bad Gateway**: Check backend pod health and service endpoints
4. **Certificate issues**: Verify cert-manager and issuer configuration

## Summary

This setup provides:
- **Single Load Balancer**: Cost-effective solution using one AWS NLB
- **Host-Based Routing**: ingress-nginx routes traffic based on hostname
- **Namespace Isolation**: ArgoCD in `argocd` namespace, webapp in `prod` namespace  
- **SSL Termination**: Handled by ingress-nginx controller
- **GitOps Workflow**: ArgoCD manages application deployments

The key differentiator is the **hostname** in the HTTP Host header - the same load balancer handles both applications but routes them to different backend services based on the requested domain.