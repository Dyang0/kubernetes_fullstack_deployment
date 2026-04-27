# TLS Certificate Issue Analysis

**Date:** February 10, 2026  
**Issue:** "Kubernetes Ingress Controller Fake Certificate" being served instead of Let's Encrypt certificate  
**Domain:** ingress-test.click

---

## 🔴 The Problem

When accessing `https://ingress-test.click/grafana` or `https://ingress-test.click/prometheus`, browsers showed:
- **Common Name:** "Kubernetes Ingress Controller Fake Certificate"
- **Issuer:** "Acme Co" (fake)
- **Status:** Untrusted certificate warning

This happened **even though**:
- ✅ Let's Encrypt certificate was successfully issued
- ✅ Certificate secret `webapp-tls` existed in `prod2` namespace
- ✅ DNS was properly configured
- ✅ Port 80 and 443 were accessible

---

## 🔍 Root Cause Analysis

### Why the Fake Certificate Was Served

The nginx-ingress controller serves its built-in fake certificate as a **fallback** when it cannot find a valid TLS certificate for the requested hostname. This happens in two scenarios:

#### 1. **Missing TLS Configuration in Ingress**
The ingress resources for Prometheus and Grafana had **NO `tls:` section** defined:

```yaml
# ❌ WRONG - No TLS section
spec:
  ingressClassName: nginx
  rules:
  - host: ingress-test.click
    http:
      paths:
      - path: /grafana
        pathType: Prefix
        backend:
          service:
            name: prometheus-grafana
            port:
              number: 80
```

Without the `tls:` section, nginx-ingress doesn't know:
- Which certificate to use
- Which secret contains the certificate
- That HTTPS should even be configured

#### 2. **Certificate in Wrong Namespace**
Kubernetes secrets **cannot be shared across namespaces**. The certificate was in `prod2` namespace, but Prometheus/Grafana were in `monitoring` namespace.

| Resource | Namespace | Result |
|----------|-----------|--------|
| Certificate secret `webapp-tls` | `prod2` | ✅ Exists |
| Ingress `prometheus-grafana` | `monitoring` | ❌ Cannot access secret in prod2 |
| Ingress `prometheus-kube-prometheus-prometheus` | `monitoring` | ❌ Cannot access secret in prod2 |

---

## ✅ The Solution

### Step 1: Copy Certificate to Monitoring Namespace
```bash
kubectl get secret webapp-tls -n prod2 -o yaml | \
  sed 's/namespace: prod2/namespace: monitoring/' | \
  kubectl apply -f -
```

**Why this works:** Creates a copy of the certificate secret in the `monitoring` namespace where the ingress resources can access it.

### Step 2: Add TLS Configuration to Ingress
```yaml
# ✅ CORRECT - TLS section properly configured
spec:
  tls:
  - hosts:
    - ingress-test.click
    secretName: webapp-tls  # Must exist in same namespace
  ingressClassName: nginx
  rules:
  - host: ingress-test.click
    http:
      paths:
      - path: /grafana
        pathType: Prefix
        backend:
          service:
            name: prometheus-grafana
            port:
              number: 80
```

---

## 🎯 How Nginx-Ingress Handles TLS

### Certificate Selection Logic

```
1. Request arrives for https://ingress-test.click/grafana
2. Nginx checks for matching ingress with:
   - spec.rules[].host == "ingress-test.click"
   - spec.tls[].hosts[] contains "ingress-test.click"
3. If found:
   - Load certificate from spec.tls[].secretName
   - Serve that certificate
4. If NOT found:
   - ⚠️ Serve default fake certificate ("Kubernetes Ingress Controller Fake Certificate")
```

### Why the Fake Certificate Exists
- **Purpose:** Allows nginx-ingress to respond to HTTPS requests even without proper certificates
- **Use case:** Development/testing environments
- **Downside:** Can mask configuration issues (no error, just wrong cert)

---

## 📋 Prevention Checklist

To avoid this issue in the future, ensure:

### ✅ Certificate Requirements
- [ ] Certificate is successfully issued (`kubectl get certificate -n <namespace>` shows `READY=True`)
- [ ] Certificate secret exists in the **SAME namespace** as the ingress
- [ ] Secret name matches what's specified in `spec.tls[].secretName`

### ✅ Ingress Requirements
- [ ] Ingress has a `spec.tls[]` section
- [ ] `spec.tls[].hosts[]` includes your domain name
- [ ] `spec.tls[].secretName` points to the correct secret
- [ ] `spec.rules[].host` matches the domain in `spec.tls[].hosts[]`

### ✅ Namespace Management
For each namespace that needs HTTPS:
```bash
# Copy certificate to that namespace
kubectl get secret webapp-tls -n prod2 -o yaml | \
  sed 's/namespace: prod2/namespace: <target-namespace>/' | \
  kubectl apply -f -
```

### ✅ Verification Commands
```bash
# 1. Check certificate is ready
kubectl get certificate -n <namespace>

# 2. Check secret exists in correct namespace
kubectl get secret <secret-name> -n <namespace>

# 3. Check ingress has TLS configuration
kubectl get ingress <ingress-name> -n <namespace> -o yaml | grep -A5 "tls:"

# 4. Test actual certificate being served
echo | openssl s_client -servername <domain> -connect <domain>:443 2>/dev/null | \
  openssl x509 -noout -issuer -subject
```

---

## 📝 Configuration Best Practices

### 1. **Always Define TLS in Helm Values**

**Prometheus/Grafana (`prometheus-values.yaml`):**
```yaml
grafana:
  ingress:
    enabled: true
    hosts:
      - ingress-test.click
    tls:
      - secretName: webapp-tls
        hosts:
          - ingress-test.click

prometheus:
  ingress:
    enabled: true
    hosts:
      - ingress-test.click
    tls:
      - secretName: webapp-tls
        hosts:
          - ingress-test.click
```

**Webapp2 (`values-prod2.yaml`):**
```yaml
ingress:
  enabled: true
  host: ingress-test.click
  tls:
    enabled: true
    secretName: webapp-tls
```

**ArgoCD (`argocd_values.yaml`):**
```yaml
server:
  ingress:
    enabled: true
    hostname: ingress-test.click
    extraTls:
      - hosts:
        - ingress-test.click
        secretName: wildcard-tls
```

### 2. **Document Certificate Copying**

Always document which namespaces need certificates:

```bash
# Certificate Distribution Map
# prod2:     webapp-tls (original)
# monitoring: webapp-tls (copy for Prometheus/Grafana)
# argocd:    wildcard-tls (copy with different name for ArgoCD)
```

### 3. **Use Init Scripts for Automation**

Create a helper script `copy-certificates.sh`:
```bash
#!/bin/bash
NAMESPACES=("monitoring" "argocd" "prod")

for ns in "${NAMESPACES[@]}"; do
  kubectl create namespace $ns 2>/dev/null || true
  
  kubectl get secret webapp-tls -n prod2 -o yaml | \
    sed "s/namespace: prod2/namespace: $ns/" | \
    kubectl apply -f -
  
  echo "✅ Certificate copied to $ns"
done
```

### 4. **Monitor Certificate Expiration**

Cert-manager auto-renews, but verify regularly:
```bash
# Check certificate expiration
kubectl get certificates -A -o custom-columns=\
NAMESPACE:.metadata.namespace,\
NAME:.metadata.name,\
READY:.status.conditions[0].status,\
EXPIRES:.status.notAfter

# Get days until expiration
kubectl get secret webapp-tls -n prod2 -o jsonpath='{.data.tls\.crt}' | \
  base64 -d | openssl x509 -noout -enddate
```

---

## 🚨 Common Pitfalls

### Pitfall 1: Assuming TLS is Automatic
**Wrong assumption:** "If I have a certificate, all ingresses will use it automatically"  
**Reality:** Each ingress must explicitly reference the certificate in its `spec.tls` section

### Pitfall 2: Ignoring Namespaces
**Wrong assumption:** "Kubernetes secrets work across namespaces"  
**Reality:** Secrets are namespace-scoped and must be copied to each namespace that needs them

### Pitfall 3: Not Testing After Deployment
**Wrong assumption:** "Helm installed successfully, so HTTPS must be working"  
**Reality:** Always verify the actual certificate being served:
```bash
curl -vI https://your-domain.com 2>&1 | grep "subject:"
```

### Pitfall 4: Missing Force SSL Redirect
Even with TLS configured, you might serve both HTTP and HTTPS. Force redirect:
```yaml
annotations:
  nginx.ingress.kubernetes.io/force-ssl-redirect: "true"
```

---

## 🔧 Debugging Workflow

When you see the fake certificate:

```bash
# 1. Verify certificate exists and is ready
kubectl get certificate -A
# Look for: READY = True

# 2. Check which namespace needs the certificate
kubectl get ingress -A | grep <your-domain>
# Note the NAMESPACE column

# 3. Check if certificate secret exists in that namespace
kubectl get secret webapp-tls -n <namespace>
# If not found, copy it (see Step 1 in Solution)

# 4. Check if ingress has TLS configured
kubectl get ingress <name> -n <namespace> -o yaml | grep -A10 "tls:"
# Should see: secretName: webapp-tls

# 5. If tls section is missing, patch the ingress
kubectl patch ingress <name> -n <namespace> --type='json' \
  -p='[{"op":"add","path":"/spec/tls","value":[{"hosts":["ingress-test.click"],"secretName":"webapp-tls"}]}]'

# 6. Wait 10 seconds and test
sleep 10
curl -vI https://ingress-test.click 2>&1 | grep "issuer:"
# Should show: issuer=C=US, O=Let's Encrypt
```

---

## 📚 Key Takeaways

1. **TLS configuration is NOT automatic** - You must explicitly configure it in each ingress
2. **Secrets are namespace-scoped** - Copy certificates to every namespace that needs them
3. **The fake certificate is a fallback** - It means nginx-ingress can't find your real certificate
4. **Always verify** - Don't assume HTTPS works just because HTTP works
5. **Document your setup** - Keep track of which namespaces need which certificates

---

## 🔗 Related Files Modified

The following files were updated to prevent this issue in future deployments:

1. **`prometheus/prometheus-values.yaml`**
   - Added `tls:` section to Grafana ingress
   - Added `tls:` section to Prometheus ingress

2. **`webapp2/values-prod2.yaml`**
   - Enabled TLS: `tls.enabled: true`
   - Updated host to `ingress-test.click`
   - Changed annotation to `force-ssl-redirect: "true"`

3. **`README.md`**
   - Added certificate copying step to Prometheus installation
   - Added HTTPS access URLs for Grafana and Prometheus
   - Added challenge cleanup command to certificate request step

4. **`argocd_values.yaml`**
   - Already properly configured (no changes needed)

---

## 📞 Quick Reference

**Test if real certificate is being served:**
```bash
curl -vI https://ingress-test.click 2>&1 | grep -E "subject:|issuer:"
```

**Expected output (correct):**
```
subject: CN=ingress-test.click
issuer: C=US, O=Let's Encrypt, CN=R13
```

**Bad output (fake cert):**
```
subject: O=Acme Co, CN=Kubernetes Ingress Controller Fake Certificate
issuer: O=Acme Co, CN=Kubernetes Ingress Controller Fake Certificate
```

---

**Last Updated:** February 10, 2026  
**Status:** Issue resolved and documented for future reference
