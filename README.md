Things I need to add
- ~~test argoCD so I can test more easily (if a commit is made it automatically gets changed in application)~~
- ~~use the working argoCD to test certificates~~
- ~~get a working DNS working~~ FIXED - HTTPS certificates now working properly
- reflect changes in intern project
- doing manual right now for testing but will automate as many steps with a pipeline in the future (pipeline automates some steps right now)
- ~~clean up README.md to accurately reflect these changes (make sure it's easy to digest by someone new)~~

**If you encounter certificate issues, see [debug_certificate.md](./debug_certificate.md) for a comprehensive debugging guide**

## Terraform Details
This Terraform configuration does the following:
- Creates an **AWS Key Pair** for SSH access.
- Generates a **TLS private key** for authentication.
- Provisions **EC2 instances** for controllers and workers.
- Configures **AWS Security Groups** to allow necessary traffic.
- Deploys **k0s** with external cloud provider integration.
- Preinstalls **AWS Cloud Controller Manager, and EBS CSI Driver** via Helm through terraform locals.

## Main Components
- AWS CCM 
- EBS CSI
- Nginx Ingress Controller
  - DNS rerouting from the ingress controller (domain = ingress-test.click on Route53)
  - A simple web application accessible through the DNS name "ingress-test.click/webapp2", deployed via helm /webapp2 (can either deploy with option A or B, described below)
  - ArgoCD accessible through the DNS name "ingress-test.click/argocd", deployed via helm "argocd_values.yaml" (explained further in option B of application deployment)
  - Loki, Prometheus, and Grafana for visualized metrics (IN-PROGRESS, currently using synthetic data but it works)
- Secure wesbites (webapp2 & argocd) with certificates and Cert-Manager
- Pipeline automating all the steps (works but doesn't add some of the new changes such as argocd and certificates, it deploys a insecure webapp2 currently)


## Finished Components
- AWS CCM 
- EBS CSI
- Nginx Ingress Controller
  - DNS rerouting from the NLB created by the ingress controller step (domain = ingress-test.click on Route53)
  - A simple web application accessible through the DNS name "ingress-test.click/webapp2", deployed via helm /webapp2 (can either deploy with option A or B, described below)
  - ArgoCD accessible through the DNS name "ingress-test.click/argocd", deployed via helm "argocd_values.yaml" (explained further in option B of application deployment)
  - ~~Loki, Prometheus, and Grafana for visualized metrics (IN-PROGRESS, currently using synthetic data but it works)~~
- Secure wesbites (webapp2 & argocd) with certificates and Cert-Manager
- ~~Pipeline automating all the steps (works but doesn't add some of the new changes such as argocd and certificates, it deploys a insecure webapp2 currently)~~

Current steps are manual at the moment but can be automated with edits on the current pipeline. I referenced the current pipeline and recent successful run below
- current pipeline: [https://gitlab.core.sapns2.us/scs-sei-internal/repo-daniel-pipeline-test/-/blob/main/.gitlab-ci.yml?ref_type=heads]
- last successful run: [https://gitlab.core.sapns2.us/scs-sei-internal/repo-daniel-pipeline-test/-/pipelines/810746]
*this run doesn't account for the new certificates and argocd but it is a good starting point
---

## Deployment Stages

### Step 1: Infrastructure Provisioning

Deploy the AWS infrastructure using Terraform:

```bash
# Initialize Terraform
terraform init

# Review the deployment plan
terraform plan

# Deploy infrastructure
terraform apply -auto-approve
```

**What this creates:**
- VPC with public subnets
- Security groups with required ports
- EC2 instances (controller + workers)
- IAM roles and policies for AWS CCM
    - [IAM role for AWS access](https://cloud-provider-aws.sigs.k8s.io/prerequisites/)
    - [correct tag](https://cloud-provider-aws.sigs.k8s.io/getting_started/) 
    - [correct install flags](https://docs.k0sproject.io/v1.33.3+k0s.0/cloud-providers/)
- SSH key pair for cluster access


### Step 2: Cluster Configuration
```bash
terraform output -raw k0s_cluster > k0sctl.yaml

# Deploy the k0s cluster (controller+worker + dedicated workers)
k0sctl apply --config k0sctl.yaml # may need to rerun if it fails, due to configuring before the instances are done initializing
k0sctl reset --config k0sctl.yaml --force (if you need to reset config)

# Generate kubeconfig and set environment variable
k0sctl kubeconfig --config k0sctl.yaml > kubeconfig
export KUBECONFIG=./kubeconfig

# IMPORTANT: Run this export command in every new terminal session
# All kubectl commands in this guide assume KUBECONFIG is set
```

#### Verification
After installation, verify the components:
```sh
kubectl get nodes --kubeconfig kubeconfig
kubectl get pods -n kube-system --kubeconfig kubeconfig
```

#### SKIP TO STEP 5 FOR LOGGING ONLY (Should work but only uses syntehtic data so only used for reference right now)

### Step 3: Install ingress-nginx Controller

```bash
# Add ingress-nginx Helm repository
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update


helm upgrade --install ingress-nginx ingress-nginx/ingress-nginx \
  --namespace ingress-nginx \
  --create-namespace \
  --set controller.service.type=LoadBalancer \
  --set controller.service.annotations."service\.beta\.kubernetes\.io/aws-load-balancer-type"="nlb" \
  --set controller.service.annotations."service\.beta\.kubernetes\.io/aws-load-balancer-nlb-target-type"="instance"

helm upgrade --install ingress-nginx ingress-nginx/ingress-nginx \
  --namespace ingress-nginx \
  --create-namespace \
  --set controller.service.type=LoadBalancer \
  --set controller.service.annotations."service\.beta\.kubernetes\.io/aws-load-balancer-type"="nlb" \
  --set controller.service.annotations."service\.beta\.kubernetes\.io/aws-load-balancer-nlb-target-type"="ip"

# WAIT FOR LOAD BALANCER TO BE ACTIVE BEFORE MOVING ON, just in case. Check under us-east-2 EC2 --> "load balancers" 

# helm uninstall ingress-nginx -n ingress-nginx (if an uninstall is needed)

*tbh idk why I need to helm install twice. It doesn't set the targets on the nlb if I dont. But it works

```

### Step 4: Manually assign DNS to load balancer created from "ingress-nginx controller" (this can be automated, working example is shown through .gitlab-ci.yml)
1. go on Route53 page
2. click hosted zones
3. click ingress-test.click
4. click create create record
5. record type "A" --> enable alias --> endpoint = Network Load Balancer --> region = us-east-2 --> pick load balancer created after step 3
6. click create records
*now when you use ingress-test.click it reroutes traffic to your load balancer

### Step 5: Secure Applications (Cert Manager)
- REFERENCE: [https://www.youtube.com/watch?v=N7W_nsEA-Ao]

**Common Bugs (Already Fixed in Files)**:
1. **Wrong namespace**: Fixed - `certificate.yaml` now uses `namespace: prod2` (matches webapp2 deployment)
2. **Staging vs Production**: Fixed - `issuer.yaml` now defaults to PRODUCTION server (trusted certificates)
3. **DNS timeout after terraform apply**: CANNOT FIX - CoreDNS must be restarted after fresh cluster (Step 1: COREDNS checks for this)

**What are Staging vs Production servers?**:
- **Staging**: `acme-staging-v02.api.letsencrypt.org` - Issues UNTRUSTED test certificates
- **Production**: `acme-v02.api.letsencrypt.org` - Issues TRUSTED real certificates
- Your setup uses PRODUCTION (trusted certs work in browsers)

**Prerequisites**:
- DNS points to ingress LoadBalancer IP

---

#### Copy-Paste Commands (Run in Order)

```bash
# ====================
# CRITICAL: Fix RBAC permissions for certificate support
# ====================
# The ingress-nginx controller needs 'get' permission to read certificate secrets
# Without this, it will serve a fake self-signed certificate instead of your real Let's Encrypt certs
kubectl patch clusterrole ingress-nginx --type='json' \
  -p='[{"op": "replace", "path": "/rules/0/verbs", "value": ["get", "list", "watch"]}]'

# Restart the ingress controller to apply the new permissions
kubectl rollout restart deployment -n ingress-nginx -l app.kubernetes.io/component=controller

# Wait for controller to be ready (this takes about 30 seconds)
kubectl wait --for=condition=ready pod -l app.kubernetes.io/component=controller -n ingress-nginx --timeout=120s

# Verify the permissions were updated correctly
echo "Verifying RBAC permissions..."
kubectl get clusterrole ingress-nginx -o yaml | grep -A10 secrets
# Should see: get, list, watch in the verbs list


# ====================
# STEP 1: Fix CoreDNS (if you just ran terraform apply)
# ====================
# WHY: After fresh terraform apply, CoreDNS may have DNS resolution issues
# SYMPTOM: cert-manager shows "i/o timeout" when contacting Let's Encrypt

# Test if DNS is working
echo "Testing DNS resolution..."
if kubectl run dns-test --image=busybox:1.28 --rm --restart=Never --timeout=10s -- nslookup acme-v02.api.letsencrypt.org 2>&1 | grep -q "server can't find"; then
  echo "DNS resolution failed - restarting CoreDNS..."
  kubectl rollout restart deployment/coredns -n kube-system
  kubectl wait --for=condition=ready pod -l k8s-app=kube-dns -n kube-system --timeout=60s
  echo "CoreDNS restarted"
else
  echo "DNS resolution working - skipping CoreDNS restart"
fi

# ====================
# STEP 2: Install cert-manager
# ====================
kubectl apply -f cert-manager/cert-manager.yaml
kubectl wait --for=condition=ready pod -l app.kubernetes.io/instance=cert-manager -n cert-manager --timeout=300s

# ====================
# STEP 3: Create ClusterIssuer (defines HOW to get certificates)
# ====================
# Delete old ACME account if switching from staging to production
kubectl delete secret letsencrypt-issuer-key -n cert-manager --ignore-not-found

kubectl apply -f cert-manager/issuer.yaml

# Wait for issuer to be ready (may take 30-60 seconds)
sleep 30
kubectl get clusterissuer letsencrypt-issuer
# Should show: READY = True

# If READY = False, check why:
kubectl describe clusterissuer letsencrypt-issuer | grep -A 5 "Conditions:"

# ====================
# STEP 4: Request Certificate
# ====================
# Clean up any old certificate resources
kubectl delete certificate webapp-cert -n prod2 --ignore-not-found
kubectl delete certificaterequest --all -n prod2 --ignore-not-found
kubectl delete order --all -n prod2 --ignore-not-found
kubectl delete challenges --all -n prod2 --ignore-not-found

# Create the certificate (this triggers Let's Encrypt HTTP01 challenge)

kubectl create namespace prod2
kubectl apply -f cert-manager/certificate.yaml

# Monitor certificate issuance (takes 30-90 seconds)
sleep 30
kubectl get certificate -n prod2
# Should show: READY = True (wait if still False)

# If still False after 2 minutes, debug:
kubectl describe certificate webapp-cert -n prod2
kubectl get challenges -n prod2
kubectl logs -n cert-manager -l app=cert-manager --tail=30

# ====================
# STEP 5: Verify HTTPS Works
# ====================
# Check certificate details
kubectl get secret webapp-tls -n prod2

# Verify trusted certificate is being served
echo | openssl s_client -servername ingress-test.click -connect ingress-test.click:443 2>/dev/null | openssl x509 -noout -issuer -dates
# Should show: issuer=C=US, O=Let's Encrypt, CN=R13


```

---

**If You Still Get Errors (Troubleshooting)**:

| Error | Why | Status |
|-------|-----|--------|
| `ERR_CERT_AUTHORITY_INVALID` | Staging server (untrusted certs) | FIXED - issuer.yaml uses production now |
| `dial tcp: lookup acme-v02.api.letsencrypt.org: i/o timeout` | CoreDNS after terraform apply | Step 1 handles this automatically |
| `Account ID doesn't match` | Old staging account secret exists | Step 3 deletes old secrets automatically |
| Certificate stuck `False` > 2 min | cert-manager issue | Run: `kubectl logs -n cert-manager -l app=cert-manager --tail=50` |
| `secret "webapp-tls" not found` | Wrong namespace | FIXED - certificate.yaml uses prod2 now |

### Step 5: Deploy Applications


#### Option A: Manual Helm Deployment (Simpler, no GitOps)
```bash
# Deploy webapp2 directly with Helm
helm upgrade --install webapp2 ./webapp2 \
  --namespace prod2 \
  --create-namespace \
  --values ./webapp2/values-prod2.yaml

# Verify deployment
kubectl get pods -n prod2
kubectl get ingress -n prod2

# Access at: https://ingress-test.click/webapp2

# To uninstall
helm uninstall webapp2 -n prod2
```

#### Option B: Deploy with ArgoCD (GitOps)

**Prerequisites**:
- cert-manager installed and certificate issued (Step 4.5 completed)
- Certificate secret exists in prod2 namespace

```bash
# ====================
# 1. Install ArgoCD
# ====================
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update

helm upgrade --install argocd argo/argo-cd \
  --namespace argocd \
  --create-namespace \
  --values argocd_values.yaml

# Wait for ArgoCD to be ready
kubectl wait --for=condition=ready pod -l app.kubernetes.io/name=argocd-server -n argocd --timeout=300s

# ====================
# 2. Copy Certificate to ArgoCD Namespace
# ====================
# ArgoCD ingress needs the certificate in its namespace (argocd)
# The certificate was created in prod2 namespace, so we copy it
kubectl get secret webapp-tls -n prod2 -o yaml | \
  sed 's/namespace: prod2/namespace: argocd/' | \
  sed 's/name: webapp-tls/name: wildcard-tls/' | \
  kubectl apply -f -

# Verify certificate was copied
kubectl get secret wildcard-tls -n argocd

# ====================
# 3. Access ArgoCD UI
# ====================

# Access ArgoCD at: https://ingress-test.click/argocd
# Username: admin
# Password: (use password from above command)

# Login via CLI (for managing apps via terminal)
# Note: --grpc-web-root-path is required because ArgoCD is at /argocd subpath
ARGOCD_PASSWORD=$(kubectl get secret argocd-initial-admin-secret -n argocd -o jsonpath="{.data.password}" | base64 -d)
argocd login ingress-test.click:443 \
  --username admin \
  --password "$ARGOCD_PASSWORD" \
  --grpc-web-root-path /argocd

# ====================
# 4. Add Git Repository to ArgoCD
# ====================
# can use any repo for CD but decided to just point to the same repo and use helm chart /webapp2. Lmk if you need token
argocd repo add https://gitlab.core.sapns2.us/scs-sei-internal/repo-daniel-pipeline-test.git \ 
  --username <your-username> \
  --password <your-PAT-token>

# Verify repo was added
argocd repo list

# ====================
# 5. Deploy webapp2 through ArgoCD (Example)
# ====================

# Create ArgoCD application for webapp2
argocd app create webapp2 \
  --repo https://gitlab.core.sapns2.us/scs-sei-internal/repo-daniel-pipeline-test.git \
  --path webapp2 \
  --dest-server https://kubernetes.default.svc \
  --dest-namespace prod2 \
  --values values-prod2.yaml \
  --sync-policy automated \
  --auto-prune \
  --self-heal

# Monitor deployment
argocd app get webapp2
argocd app sync webapp2

# Verify webapp2 is running
kubectl get pods -n prod2
kubectl get ingress -n prod2

# Access webapp2 at: https://ingress-test.click/webapp2
# Access argoCD at : https://ingress-test.click/argocd

username = admin
password = kubectl get secret argocd-initial-admin-secret -n argocd -o jsonpath="{.data.password}" | base64 -d && echo
```

**Troubleshooting ArgoCD**:
- If ArgoCD UI shows certificate error: Verify `wildcard-tls` secret exists in argocd namespace
- If CLI login fails with 404: Add `--grpc-web-root-path /argocd` flag (ArgoCD is at subpath)
- If apps won't sync: Check repo credentials with `argocd repo list`


#### Helpful commands
helm uninstall ingress-nginx -n ingress-nginx
kubectl delete namespace ingress-nginx       
kubectl delete cert-manager
helm uninstall webapp -n prod
helm uninstall webapp2 -n prod2

- argocd app list
- argocd app sync argocd/<name of n>
- kubectl create namespace prod

- argocd app diff argocd/<name of app>
- argocd app history argocd/<name of app>
- argocd app rollback argocd/<name of app> <rollback id number>

- argocd app get argocd/<name of app>
- argocd app logs argocd/<name of app>

- argocd app set argocd/<name of app>

### CLEANUP (manual at the moment but can be automated with edits on the current pipeline. This was referenced at the start)

1. delete load balancer under "us-east-2"
2. delete A record under route53. This is because a new A record must be made after every cleanup. Make sure to not delete other records
3. terraform destroy -auto-approve

*STOP here if you only looking to do the fully completed components referenced at the start*

### Step 6: install Grafana, Loki, and Prometheus
- REFERENCE: [https://www.youtube.com/watch?v=0POI5E7Uzjo]
- [https://github.com/rslim087a/loki-prometheus-grafana-kubernetes-logging-monitoring]

#### Deploying EBS storageclass to store logs on Loki

```bash
kubectl -n kube-system create secret generic aws-secret \
  --from-literal=key_id=<insert here>  \
  --from-literal=access_key=<insert here> 

kubectl get secret aws-secret -n kube-system -o yaml

helm repo add aws-ebs-csi-driver https://kubernetes-sigs.github.io/aws-ebs-csi-driver
helm repo update
  helm upgrade --install b-aws-ebs-csi-driver \
  --namespace kube-system \
  --values ebs-csi-values.yaml \
  aws-ebs-csi-driver/aws-ebs-csi-driver

kubectl apply -f storageclass.yaml

kubectl delete -f storageclass.yaml (delete if necessary)
- the claim and synthetic logging data is created under test/fake-metrics-log.yaml

kubectl get pvc ebs-claim

```

#### Loki Installation

```bash

helm repo add grafana https://grafana.github.io/helm-charts
helm search repo grafana

kubectl create namespace monitoring

helm install loki grafana/loki --namespace monitoring --version 6.29.0 --values loki/loki-values.yaml

kubectl get pods -n monitoring (takes some time to get ready)

kubectl get svc -n monitoring
```
```bash
#if needed
helm uninstall loki --namespace monitoring
```

#### Prometheus Installation

```bash

helm repo add prometheus-community https://prometheus-community.github.io/helm-charts

# Copy certificate to monitoring namespace (required for HTTPS)
kubectl get secret webapp-tls -n prod2 -o yaml | \
  sed 's/namespace: prod2/namespace: monitoring/' | \
  kubectl apply -f -

helm install prometheus prometheus-community/kube-prometheus-stack --version 45.7.1 --namespace monitoring --values prometheus/prometheus-values.yaml
helm upgrade prometheus prometheus-community/kube-prometheus-stack --version 45.7.1 --namespace monitoring --values prometheus/prometheus-values.yaml (if you need to upgrade)

kubectl get pods -n monitoring

# accessing grafana
kubectl get secrets -n monitoring

kubectl get secret -n monitoring prometheus-grafana -o jsonpath="{.data.admin-password}" | base64 --decode (prom-operator)

kubectl get svc -n monitoring

# Access Grafana at: https://ingress-test.click/grafana
# Access Prometheus at: https://ingress-test.click/prometheus

kubectl port-forward -n monitoring svc/prometheus-grafana 3000:80


helm uninstall prometheus --namespace monitoring (if you need)
```

#### Application that consolidates all 3

``` bash

kubectl apply -f test/fake-metrics-logs.yaml
# going to take a while for the Prometheus operator to discover your service monitor, reload you configuration accordingly, and then scraping for these metrics

kubectl port-forward -n monitoring svc/prometheus-operated 9090:9090
# In order to make sure that Prometheus has actually discovered your metrics exporter thanks to the service monitor (got to status, target health (ensure that the metrics exporter is one of the Prometheus targets). If it is this means that Prometheus is already scraping the application because the target is up and there is a last scrape of 8 seconds ago

# PROMQL
sum by (code) (http_requests_total)

sum by (method) (http_requests_total)

sum by (method) (rate(http_requests_total[5m]))

sum by (code) (rate(http_requests_total{method="$method_filter}[5m]))

add a label filter expression on the Loki to reflect the changes with the Prometheus metrics

- can use testBox filters to check for a specific piece of code

sum by (method) (rate(http_requests_total{method="$method_filter"}[5m]))

# two formats (LogFmt or Json)

 kubectl delete -f test/fake-metrics-logs.yaml  
```

#### Helpful Commands

```bash
k0sctl kubeconfig --config k0sctl.yaml > kubeconfig
export KUBECONFIG=./kubeconfig

kubectl get pod loki-0 -n monitoring -o yaml

helm uninstall loki --namespace monitoring
- StatefulSets can't modify volume claims after creation. You need to delete and reinstall

helm search repo <repo name>

kubectl delete -f test/fake-metrics-logs.yaml

#CLEANUP

helm uninstall loki -n monitoring
helm uninstall prometheus -n monitoring
kubectl delete -f test/fake-metrics-logs.yaml
kubectl delete namespace monitoring
helm uninstall ingress-nginx -n ingress-nginx
kubectl delete namespace ingress-nginx
helm uninstall webapp -n prod

```

##### For Port Forwarding
``` bash
kubectl port-forward --namespace monitoring svc/loki-gateway 3100:80

# send test logs
curl -H "Content-Type: application/json" -H "X-Scope-OrgID: fake" -XPOST -s "http://localhost:3100/loki/api/v1/push" \
  --data-raw '{"streams": [{"stream": {"job": "test"}, "values": [["'$(date +%s)'000000000", "test log entry"]]}]}'

# query for the same logs
curl -H "X-Scope-OrgID: fake" "http://localhost:3100/loki/api/v1/query_range" --data-urlencode 'query={job="test"}'
```

##### For Ingress
```bash
# Push logs to Loki
curl -k -L \
     -H "Content-Type: application/json" \
     -H "X-Scope-OrgID: fake" \
     -X POST \
     -s "http://ingress-test.click/loki/api/v1/push" \
     --data-raw '{"streams": [{"stream": {"job": "test"}, "values": [["'$(date +%s)'000000000", "test log entry"]]}]}'

# Query for the same logs
curl -k -L \
     -H "X-Scope-OrgID: fake" \
     "http://ingress-test.click/loki/api/v1/query_range" \
     --data-urlencode 'query={job="test"}'