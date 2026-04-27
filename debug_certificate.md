# HTTPS Certificate Debugging Guide

> **Note**: If you're following the README.md setup guide, the RBAC permissions fix (Problem #1) is now **automatically applied in Step 3** during ingress-nginx installation. You only need this debugging guide if you encounter issues or are troubleshooting an existing setup.

## Table of Contents
- [Problem Summary](#problem-summary)
- [System Architecture](#system-architecture)
- [The Three Root Causes](#the-three-root-causes)
- [Debugging Process Step-by-Step](#debugging-process-step-by-step)
- [How the Fix Works](#how-the-fix-works)
- [Prevention Checklist](#prevention-checklist)

---

## Problem Summary

### Symptoms
```bash
# Certificate shows as Ready in Kubernetes
kubectl get certificate -n prod2
NAME          READY   SECRET       AGE
webapp-cert   True    webapp-tls   7m46s

# But HTTPS connection fails with SSL error
curl -i https://ingress-test.click/webapp2
curl: (60) SSL certificate problem: unable to get local issuer certificate
```

### What Was Expected vs What Happened

| Expected | Actual |
|----------|--------|
| Let's Encrypt valid certificate served | Fake self-signed certificate served |
| HTTPS works without errors | SSL verification errors |
| Certificate issued by "Let's Encrypt" | Certificate issued by "Acme Co, Kubernetes Ingress Controller Fake Certificate" |

---

## System Architecture

### How HTTPS Certificate Flow Works in Kubernetes

```
┌─────────────────────────────────────────────────────────────────────┐
│                        Certificate Issuance Flow                     │
└─────────────────────────────────────────────────────────────────────┘

1. Certificate Creation Request
   ┌──────────────────┐
   │ certificate.yaml │  ──── Requests cert for ingress-test.click
   └──────────────────┘
            │
            ▼
   ┌──────────────────┐
   │  cert-manager    │  ──── Reads ClusterIssuer config
   │   Controller     │       Contacts Let's Encrypt
   └──────────────────┘       Completes HTTP01 challenge
            │
            ▼
   ┌──────────────────┐
   │  Secret Created  │  ──── webapp-tls secret in prod2 namespace
   │  "webapp-tls"    │       Contains: tls.crt + tls.key
   └──────────────────┘


2. Certificate Usage by Ingress
   ┌────────────────────────────────────────────────────────────┐
   │                     Traffic Flow                            │
   └────────────────────────────────────────────────────────────┘

   Internet Request (HTTPS)
         │
         ▼
   ┌──────────────────┐
   │   AWS NLB        │  ──── Load Balancer (Layer 4, just forwards)
   └──────────────────┘
         │
         ▼
   ┌──────────────────┐
   │ ingress-nginx    │  ──── THIS IS WHERE TLS TERMINATION HAPPENS
   │   Controller     │       Must READ the certificate secret
   │                  │       Uses RBAC permissions to access secrets
   └──────────────────┘
         │
         │ (decrypted HTTP traffic)
         ▼
   ┌──────────────────┐
   │   Ingress        │  ──── References: secretName: webapp-tls
   │   Resource       │       Tells controller which cert to use
   └──────────────────┘
         │
         ▼
   ┌──────────────────┐
   │   Service        │  ──── Routes to application pods
   └──────────────────┘
         │
         ▼
   ┌──────────────────┐
   │   Pod            │  ──── Your application
   └──────────────────┘
```

### Key Understanding Points

1. **cert-manager** creates the certificate and stores it in a Kubernetes Secret
2. **ingress-nginx controller** reads that Secret to serve HTTPS traffic
3. The controller needs RBAC permissions to read Secrets across namespaces
4. If multiple Ingresses use the same hostname, ALL must have valid certificates

---

## The Three Root Causes

### Problem 1: Missing RBAC Permissions ⚠️

**What It Means:**
The ingress-nginx controller didn't have permission to READ certificate secrets.

**Visual Representation:**
```
┌────────────────────────────┐
│  ingress-nginx controller  │
│                            │
│  Trying to read secret...  │
└────────────────────────────┘
             │
             │ RBAC Check
             ▼
┌────────────────────────────┐
│  ClusterRole Permissions   │
│                            │
│  ✗ get    (MISSING!)       │
│  ✓ list   (had this)       │
│  ✓ watch  (had this)       │
└────────────────────────────┘
             │
             │ Permission Denied!
             ▼
┌────────────────────────────┐
│   Falls back to            │
│   FAKE CERTIFICATE         │
└────────────────────────────┘
```

**Why This Matters:**
- `list`: Can see that secrets exist
- `watch`: Can get notified when secrets change
- `get`: **Can actually READ the secret data** ← THIS WAS MISSING!

Without `get`, the controller knew the secret existed but couldn't read the certificate data.

---

### Problem 2: Conflicting Ingress Without Certificate ⚠️

**What It Means:**
Two Ingresses were configured for the same hostname (`ingress-test.click`), but one was missing its certificate.

**Visual Representation:**
```
Request to: https://ingress-test.click
                    │
                    ▼
┌───────────────────────────────────────────────────────────┐
│          ingress-nginx Controller                         │
│                                                           │
│  "Which certificate should I use for ingress-test.click?" │
│                                                           │
│  Option 1: argocd-server ingress                         │
│            └── wants: argocd/wildcard-tls                │
│                       └── ✗ SECRET DOESN'T EXIST         │
│                                                           │
│  Option 2: myhelmapp2-ingress                            │
│            └── wants: prod2/webapp-tls                   │
│                       └── ✓ Secret exists                │
│                                                           │
│  Decision: Since ONE ingress has a missing cert,         │
│            fall back to FAKE CERTIFICATE for ALL          │
└───────────────────────────────────────────────────────────┘
```

**The Problem:**
When multiple Ingresses share the same hostname, if ANY one of them has a missing/invalid certificate, the ingress controller gets confused and falls back to the default fake certificate for ALL requests to that hostname.

**Current State:**
```bash
# Two ingresses using same hostname
kubectl get ingress --all-namespaces

NAMESPACE   NAME                 HOSTS                PORTS
argocd      argocd-server        ingress-test.click   80, 443   ← secretName: wildcard-tls (didn't exist!)
prod2       myhelmapp2-ingress   ingress-test.click   80, 443   ← secretName: webapp-tls (exists)
```

---

### Problem 3: Controller Needed Restart ⚠️

**What It Means:**
After fixing RBAC permissions, the controller pods needed to restart to load the new permissions.

**Visual Representation:**
```
Before Restart:
┌────────────────────────────┐
│  ingress-nginx controller  │
│                            │
│  Loaded permissions:       │
│  - list ✓                  │
│  - watch ✓                 │
│  - get ✗ (not loaded yet)  │
└────────────────────────────┘

     kubectl rollout restart
              │
              ▼

After Restart:
┌────────────────────────────┐
│  ingress-nginx controller  │
│                            │
│  Reloaded permissions:     │
│  - list ✓                  │
│  - watch ✓                 │
│  - get ✓ (NOW AVAILABLE!)  │
└────────────────────────────┘
```

---

## Debugging Process Step-by-Step

### Step 1: Verify Certificate Was Actually Issued

**Command:**
```bash
kubectl get certificate -n prod2
kubectl describe certificate webapp-cert -n prod2
```

**What to Look For:**
```yaml
Status:
  Conditions:
    Status: True          ← Should be "True"
    Type: Ready          ← Should be "Ready"
  Not After: 2026-01-26  ← Future date
```

**Result:** ✅ Certificate was successfully issued by Let's Encrypt

---

### Step 2: Check What Certificate the Server Is Actually Serving

**Command:**
```bash
echo | openssl s_client -servername ingress-test.click -connect ingress-test.click:443 2>/dev/null | openssl x509 -noout -issuer -subject
```

**Expected Output:**
```
issuer=C=US, O=Let's Encrypt, CN=R13
subject=CN=ingress-test.click
```

**Actual Output:**
```
issuer=O=Acme Co, CN=Kubernetes Ingress Controller Fake Certificate
subject=O=Acme Co, CN=Kubernetes Ingress Controller Fake Certificate
```

**Result:** ❌ Server serving FAKE certificate, not the Let's Encrypt one

**What This Tells Us:**
The ingress controller is NOT using our certificate. Something is preventing it from reading or using the `webapp-tls` secret.

---

### Step 3: Check Certificate Chain in Secret

**Command:**
```bash
kubectl get secret webapp-tls -n prod2 -o jsonpath='{.data.tls\.crt}' | base64 -d | grep -c "BEGIN CERTIFICATE"
```

**Expected:** At least 2 certificates (leaf + intermediate)

**Actual:** 2 certificates found

**Result:** ✅ Certificate secret has proper chain

---

### Step 4: Check RBAC Permissions

**Command:**
```bash
kubectl get clusterrole ingress-nginx -o yaml | grep -B3 -A6 "secrets"
```

**What We Found:**
```yaml
resources:
  - secrets
verbs:
  - list    ← Can list secrets
  - watch   ← Can watch for changes
  # MISSING: get ← Cannot READ secret data!
```

**Result:** ❌ Missing `get` permission

**Why This Is Critical:**
```
┌──────────────────────────────────────────────────────┐
│  RBAC Verb Meanings                                  │
├──────────────────────────────────────────────────────┤
│  list   = "Show me all secrets that exist"          │
│  watch  = "Notify me when secrets change"           │
│  get    = "Let me READ the actual secret data"      │
└──────────────────────────────────────────────────────┘
```

Without `get`, the controller could see the secret existed but couldn't read the certificate inside!

---

### Step 5: Fix RBAC and Restart Controller

**Command to Fix RBAC:**
```bash
kubectl patch clusterrole ingress-nginx --type='json' \
  -p='[{"op": "replace", "path": "/rules/0/verbs", "value": ["get", "list", "watch"]}]'
```

**Before:**
```yaml
verbs:
  - list
  - watch
```

**After:**
```yaml
verbs:
  - get     ← ADDED!
  - list
  - watch
```

**Restart Controller:**
```bash
kubectl rollout restart deployment -n ingress-nginx -l app.kubernetes.io/component=controller
```

**Why Restart Is Needed:**
When a pod starts, it loads RBAC permissions into memory. Changing the ClusterRole doesn't affect running pods until they restart and re-read permissions.

---

### Step 6: Check Controller Logs

**Command:**
```bash
kubectl logs -n ingress-nginx -l app.kubernetes.io/component=controller --tail=30
```

**What We Found:**
```
I1028 17:33:33.661965 8 backend_ssl.go:67] "Adding secret to local store" name="prod2/webapp-tls"
W1028 17:33:33.760361 8 controller.go:1455] Error getting SSL certificate "argocd/wildcard-tls":
  local SSL certificate argocd/wildcard-tls was not found. Using default certificate
```

**Analysis:**
- ✅ Controller successfully loaded `prod2/webapp-tls`
- ❌ Controller looking for `argocd/wildcard-tls` (doesn't exist)
- ❌ Falls back to default (fake) certificate

**Result:** Found the second problem - missing ArgoCD certificate!

---

### Step 7: Identify All Ingresses Using Same Hostname

**Command:**
```bash
kubectl get ingress --all-namespaces -o wide
```

**What We Found:**
```
NAMESPACE   NAME                 HOSTS                PORTS     TLS SECRET
argocd      argocd-server        ingress-test.click   80, 443   wildcard-tls (missing!)
prod2       myhelmapp2-ingress   ingress-test.click   80, 443   webapp-tls (exists)
```

**The Problem Visualized:**
```
Request: https://ingress-test.click/webapp2
                    │
                    ▼
        ┌──────────────────────┐
        │ ingress-nginx checks │
        │ ALL ingresses for    │
        │ ingress-test.click   │
        └──────────────────────┘
                    │
        ┌───────────┴───────────┐
        │                       │
        ▼                       ▼
┌──────────────┐      ┌──────────────────┐
│ argocd-server│      │ myhelmapp2-ingress│
│              │      │                  │
│ needs:       │      │ needs:           │
│ wildcard-tls │      │ webapp-tls       │
│ ✗ NOT FOUND  │      │ ✓ EXISTS         │
└──────────────┘      └──────────────────┘
        │                       │
        └───────────┬───────────┘
                    ▼
        ┌──────────────────────┐
        │ One cert missing!    │
        │ Use FAKE cert for    │
        │ ALL requests         │
        └──────────────────────┘
```

---

### Step 8: Copy Certificate to ArgoCD Namespace

**Command:**
```bash
kubectl get secret webapp-tls -n prod2 -o yaml | \
  sed 's/namespace: prod2/namespace: argocd/' | \
  sed 's/name: webapp-tls/name: wildcard-tls/' | \
  kubectl apply -f -
```

**What This Does:**
1. Get the working certificate from `prod2` namespace
2. Change the namespace to `argocd`
3. Change the name to `wildcard-tls` (what ArgoCD ingress expects)
4. Create the secret in ArgoCD namespace

**Visual:**
```
┌─────────────────────────┐
│   prod2 namespace       │
│                         │
│  ┌──────────────────┐  │
│  │  webapp-tls      │  │──────┐
│  │  (certificate)   │  │      │
│  └──────────────────┘  │      │ Copy
│                         │      │
└─────────────────────────┘      │
                                 │
                                 ▼
┌─────────────────────────┐
│   argocd namespace      │
│                         │
│  ┌──────────────────┐  │
│  │  wildcard-tls    │  │
│  │  (same cert)     │  │
│  └──────────────────┘  │
│                         │
└─────────────────────────┘
```

**Why This Works:**
Both ingresses now have valid certificates for `ingress-test.click`, so the controller can serve the real certificate instead of falling back to the fake one.

---

### Step 9: Verify the Fix

**Command:**
```bash
echo | openssl s_client -servername ingress-test.click -connect ingress-test.click:443 2>/dev/null | \
  openssl x509 -noout -issuer -subject -dates
```

**Output:**
```
issuer=C=US, O=Let's Encrypt, CN=R13           ← Let's Encrypt! ✅
subject=CN=ingress-test.click                   ← Correct domain ✅
notBefore=Oct 28 16:24:14 2025 GMT
notAfter=Jan 26 16:24:13 2026 GMT               ← Valid until Jan 2026 ✅
```

**Test HTTPS Connection:**
```bash
curl -I https://ingress-test.click/webapp2
```

**Output:**
```
HTTP/2 200                                       ← Success! ✅
date: Tue, 28 Oct 2025 17:36:29 GMT
```

**Result:** ✅✅✅ Everything working!

---

## How the Fix Works

### The Complete Before/After Flow

#### BEFORE (Broken State)

```
1. Request arrives: https://ingress-test.click/webapp2

2. Ingress Controller checks RBAC:
   ┌────────────────────────────┐
   │  ClusterRole Permissions   │
   │  - list:  ✓               │
   │  - watch: ✓               │
   │  - get:   ✗ (MISSING)     │
   └────────────────────────────┘

   Result: Cannot read certificates!

3. Controller checks Ingresses:
   - argocd-server: needs argocd/wildcard-tls → ✗ NOT FOUND
   - myhelmapp2: needs prod2/webapp-tls → ? (can't read due to RBAC)

4. Decision: Use FAKE CERTIFICATE

5. User sees: "SSL certificate problem: unable to get local issuer certificate"
```

#### AFTER (Fixed State)

```
1. Request arrives: https://ingress-test.click/webapp2

2. Ingress Controller checks RBAC:
   ┌────────────────────────────┐
   │  ClusterRole Permissions   │
   │  - get:   ✓ (FIXED!)      │
   │  - list:  ✓               │
   │  - watch: ✓               │
   └────────────────────────────┘

   Result: Can read certificates!

3. Controller checks Ingresses:
   - argocd-server: needs argocd/wildcard-tls → ✓ EXISTS (we copied it)
   - myhelmapp2: needs prod2/webapp-tls → ✓ EXISTS (original)

4. Controller reads certificate from prod2/webapp-tls:
   - Certificate for: ingress-test.click ✓
   - Issued by: Let's Encrypt ✓
   - Valid until: Jan 26, 2026 ✓

5. Decision: Use REAL LET'S ENCRYPT CERTIFICATE

6. User sees: HTTP/2 200 with valid HTTPS
```

---

## Prevention Checklist

### ✅ Before Deploying cert-manager Certificates

- [ ] Ensure ingress-nginx ClusterRole has `get`, `list`, and `watch` permissions for secrets
  - ✅ **Automatically done if you followed Step 3 in README.md**
  - To verify: `kubectl get clusterrole ingress-nginx -o yaml | grep -A10 secrets`
- [ ] List all ingresses that will use the same hostname
- [ ] Ensure each ingress has a corresponding certificate secret in its namespace
- [ ] If multiple namespaces use the same domain, plan to copy certificates to all namespaces

### ✅ After Creating Certificates

- [ ] Verify certificate status: `kubectl get certificate -A`
- [ ] Check secrets were created: `kubectl get secret <secret-name> -n <namespace>`
- [ ] Verify ingress controller loaded the cert: check logs for "Adding secret to local store"
- [ ] Test actual certificate being served: `openssl s_client`
- [ ] Test HTTPS connection: `curl -I https://your-domain`

### ✅ Common Pitfalls to Avoid

1. **Don't assume certificate is working just because cert-manager says "Ready"**
   - Always test what certificate is actually being served

2. **Check ALL ingresses for the same hostname**
   - One missing certificate affects ALL ingresses on that domain

3. **Remember RBAC permissions**
   - `get` permission is required, not just `list` and `watch`

4. **Restart controllers after RBAC changes**
   - Permissions are loaded at pod startup

5. **Certificate and Ingress must be in the same namespace**
   - Or copy certificate secrets to all namespaces that need them

---

## Quick Debugging Commands Reference

```bash
# 1. Check certificate status
kubectl get certificate -n <namespace>
kubectl describe certificate <cert-name> -n <namespace>

# 2. Check what cert is actually served
echo | openssl s_client -servername <domain> -connect <domain>:443 2>/dev/null | \
  openssl x509 -noout -issuer -subject -dates

# 3. Check certificate secret exists
kubectl get secret <secret-name> -n <namespace>

# 4. Check certificate chain
kubectl get secret <secret-name> -n <namespace> -o jsonpath='{.data.tls\.crt}' | \
  base64 -d | grep -c "BEGIN CERTIFICATE"

# 5. Check ingress configuration
kubectl get ingress -A
kubectl describe ingress <ingress-name> -n <namespace>

# 6. Check RBAC permissions
kubectl get clusterrole ingress-nginx -o yaml | grep -A10 secrets

# 7. Check ingress controller logs
kubectl logs -n ingress-nginx -l app.kubernetes.io/component=controller --tail=50

# 8. Test HTTPS
curl -I https://<domain>
curl -v https://<domain> 2>&1 | grep -i "certificate"
```

---

## Summary

### The Three Problems
1. **RBAC Issue**: ingress-nginx didn't have `get` permission to read secrets
2. **Missing Certificate**: ArgoCD ingress referenced a non-existent certificate
3. **Stale State**: Controller needed restart to load new permissions

### The Three Fixes
1. Added `get` verb to ingress-nginx ClusterRole (**now automated in Step 3 of README.md**)
2. Copied certificate to argocd namespace as `wildcard-tls` (**now documented in Step 3.5 of README.md**)
3. Restarted ingress-nginx controller pods (**now automated in Step 3 of README.md**)

### Key Lesson
When debugging certificate issues in Kubernetes:
1. Don't trust status alone - verify what's actually being served
2. Check RBAC permissions for the ingress controller
3. Look for conflicts (multiple ingresses with same hostname)
4. Always check controller logs for clues
5. Remember to restart after configuration changes

---

## Adding HTTPS Certificates to Future Deployments

This section explains how to secure additional applications (like ArgoCD, new webapps, APIs, etc.) with HTTPS certificates.

### Understanding Kubernetes Certificate Namespaces

**Critical Concept**: Certificates in Kubernetes are **namespace-scoped**. An Ingress can only reference a certificate Secret that exists in the **same namespace**.

```
┌─────────────────────────────────────────────────────────────┐
│                    Namespace Scoping                         │
└─────────────────────────────────────────────────────────────┘

✅ WORKS:
┌──────────────────────┐
│  Namespace: prod2    │
│                      │
│  ┌────────────────┐ │
│  │ Ingress        │ │──┐
│  │ secretName:    │ │  │ References
│  │ webapp-tls     │ │  │
│  └────────────────┘ │  │
│                      │  │
│  ┌────────────────┐ │  │
│  │ Secret         │ │◄─┘ Same namespace
│  │ webapp-tls     │ │
│  └────────────────┘ │
└──────────────────────┘

❌ DOESN'T WORK:
┌──────────────────────┐     ┌──────────────────────┐
│  Namespace: argocd   │     │  Namespace: prod2    │
│                      │     │                      │
│  ┌────────────────┐ │     │  ┌────────────────┐ │
│  │ Ingress        │ │─ X ─│─▶│ Secret         │ │
│  │ secretName:    │ │     │  │ webapp-tls     │ │
│  │ webapp-tls     │ │     │  └────────────────┘ │
│  └────────────────┘ │     └──────────────────────┘
└──────────────────────┘
   Cannot reference across namespaces!
```

---

### Scenario 1: Multiple Apps on Same Domain (Different Paths)

**Example**: You have `webapp2` on prod2 namespace and `argocd` on argocd namespace, both using `ingress-test.click`

```
https://ingress-test.click/webapp2  → prod2/myhelmapp2
https://ingress-test.click/argocd   → argocd/argocd-server
```

#### Architecture:
```
         Same Domain: ingress-test.click
                    │
        ┌───────────┴────────────┐
        │                        │
        ▼                        ▼
┌──────────────────┐    ┌──────────────────┐
│ Namespace: prod2 │    │ Namespace: argocd│
│                  │    │                  │
│ Ingress:         │    │ Ingress:         │
│   /webapp2       │    │   /argocd        │
│   secretName:    │    │   secretName:    │
│   webapp-tls     │    │   wildcard-tls   │
│                  │    │                  │
│ Secret:          │    │ Secret:          │
│   webapp-tls     │    │   wildcard-tls   │
│   (cert for      │    │   (COPY of same  │
│    ingress-test  │    │    cert)         │
│    .click)       │    │                  │
└──────────────────┘    └──────────────────┘
```

#### Solution: Copy the Certificate to Both Namespaces

**Step 1: Create the certificate once (in any namespace)**
```bash
# Certificate is created in prod2 namespace
kubectl apply -f cert-manager/certificate.yaml

# Wait for it to be ready
kubectl get certificate -n prod2
```

**Step 2: Copy the certificate to other namespaces**
```bash
# Copy to argocd namespace
kubectl get secret webapp-tls -n prod2 -o yaml | \
  sed 's/namespace: prod2/namespace: argocd/' | \
  sed 's/name: webapp-tls/name: wildcard-tls/' | \
  kubectl apply -f -

# Verify it was copied
kubectl get secret wildcard-tls -n argocd
```

**Step 3: Update ingress configurations**

**prod2 namespace (webapp2/templates/ingress.yaml):**
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: myhelmapp2-ingress
  namespace: prod2
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - ingress-test.click
    secretName: webapp-tls  # References secret in prod2 namespace
  rules:
  - host: ingress-test.click
    http:
      paths:
      - path: /webapp2(/|$)(.*)
        pathType: ImplementationSpecific
        backend:
          service:
            name: myhelmapp2
            port:
              number: 80
```

**argocd namespace:**
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: argocd-server
  namespace: argocd
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - ingress-test.click
    secretName: wildcard-tls  # References secret in argocd namespace
  rules:
  - host: ingress-test.click
    http:
      paths:
      - path: /argocd
        pathType: Prefix
        backend:
          service:
            name: argocd-server
            port:
              number: 80
```

**Step 4: Deploy your applications**
```bash
# Deploy webapp2
helm upgrade --install webapp2 ./webapp2 \
  --namespace prod2 \
  --create-namespace \
  --values ./webapp2/values-prod2.yaml

# Deploy ArgoCD (or any other app)
helm upgrade --install argocd argo/argo-cd \
  --namespace argocd \
  --create-namespace \
  --values argocd_values.yaml
```

**Step 5: Verify both are working**
```bash
# Check both ingresses
kubectl get ingress --all-namespaces

# Test both URLs
curl -I https://ingress-test.click/webapp2
curl -I https://ingress-test.click/argocd

# Verify certificate is served correctly
echo | openssl s_client -servername ingress-test.click -connect ingress-test.click:443 2>/dev/null | \
  openssl x509 -noout -issuer
# Should show: issuer=C=US, O=Let's Encrypt, CN=R13
```

---

### Scenario 2: New Webapp in Different Namespace (Same Domain)

**Question**: I want to deploy `webapp3` in namespace `prod3` using the same domain `ingress-test.click`. Do I need a new certificate?

**Answer**: No! You can reuse the same certificate.

#### Steps:

**1. Copy the existing certificate to the new namespace**
```bash
kubectl get secret webapp-tls -n prod2 -o yaml | \
  sed 's/namespace: prod2/namespace: prod3/' | \
  sed 's/name: webapp-tls/name: webapp3-tls/' | \
  kubectl apply -f -
```

**2. Configure your ingress (webapp3/templates/ingress.yaml)**
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: webapp3-ingress
  namespace: prod3  # Different namespace
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - ingress-test.click  # Same domain
    secretName: webapp3-tls  # References secret in prod3 namespace
  rules:
  - host: ingress-test.click
    http:
      paths:
      - path: /webapp3(/|$)(.*)  # Different path
        pathType: ImplementationSpecific
        backend:
          service:
            name: webapp3
            port:
              number: 80
```

**3. Deploy**
```bash
helm upgrade --install webapp3 ./webapp3 \
  --namespace prod3 \
  --create-namespace \
  --values ./webapp3/values-prod3.yaml
```

**Result**: All three apps share the same certificate but each has its own copy in its namespace:
```
https://ingress-test.click/webapp2 → prod2 (uses webapp-tls in prod2)
https://ingress-test.click/webapp3 → prod3 (uses webapp3-tls in prod3)
https://ingress-test.click/argocd  → argocd (uses wildcard-tls in argocd)
```

---

### Scenario 3: New App with Different Domain

**Example**: You want to deploy a new API at `api.example.com`

#### You NEED a new certificate for the new domain.

**Step 1: Create a new Certificate resource**

Create `cert-manager/api-certificate.yaml`:
```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: api-cert
  namespace: api-prod  # Your new namespace
spec:
  dnsNames:
  - api.example.com  # NEW DOMAIN
  secretName: api-tls
  issuerRef:
    name: letsencrypt-issuer
    kind: ClusterIssuer
```

**Step 2: Apply the certificate**
```bash
kubectl apply -f cert-manager/api-certificate.yaml

# Wait for issuance
kubectl get certificate -n api-prod
kubectl describe certificate api-cert -n api-prod
```

**Step 3: Configure your ingress**
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: api-ingress
  namespace: api-prod
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - api.example.com  # NEW DOMAIN
    secretName: api-tls  # References new certificate
  rules:
  - host: api.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: api-service
            port:
              number: 80
```

**Step 4: Update DNS**
```bash
# Point api.example.com to your ingress load balancer
kubectl get svc -n ingress-nginx ingress-nginx-controller

# Add DNS A record:
# api.example.com → <EXTERNAL-IP of load balancer>
```

**Step 5: Deploy and verify**
```bash
helm upgrade --install api ./api \
  --namespace api-prod \
  --create-namespace \
  --values ./api/values-prod.yaml

# Verify
curl -I https://api.example.com
```

---

### Scenario 4: Multiple Apps in Same Namespace

**Question**: I have `webapp2` and `webapp3` both in `prod2` namespace. Do they need separate certificates?

**Answer**: No! They can share the same certificate Secret.

```
┌──────────────────────────────────────────────┐
│         Namespace: prod2                     │
│                                              │
│  ┌──────────────────┐  ┌─────────────────┐ │
│  │ webapp2-ingress  │  │ webapp3-ingress │ │
│  │                  │  │                 │ │
│  │ secretName:      │  │ secretName:     │ │
│  │ webapp-tls       │  │ webapp-tls      │ │
│  └────────┬─────────┘  └────────┬────────┘ │
│           │                     │          │
│           └──────────┬──────────┘          │
│                      ▼                     │
│           ┌─────────────────────┐          │
│           │ Secret: webapp-tls  │          │
│           │ (shared by both)    │          │
│           └─────────────────────┘          │
└──────────────────────────────────────────────┘
```

**Configuration:**

**webapp2 ingress:**
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: webapp2-ingress
  namespace: prod2
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - ingress-test.click
    secretName: webapp-tls  # Shared secret
  rules:
  - host: ingress-test.click
    http:
      paths:
      - path: /webapp2
        pathType: Prefix
        backend:
          service:
            name: webapp2
            port:
              number: 80
```

**webapp3 ingress:**
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: webapp3-ingress
  namespace: prod2  # Same namespace
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - ingress-test.click
    secretName: webapp-tls  # Same secret!
  rules:
  - host: ingress-test.click
    http:
      paths:
      - path: /webapp3
        pathType: Prefix
        backend:
          service:
            name: webapp3
            port:
              number: 80
```

Both apps share the certificate because they're in the same namespace and use the same domain.

---

### Quick Decision Tree

```
                    Adding HTTPS to new app?
                              │
                              ▼
                 ┌────────────────────────┐
                 │ Same domain or new?    │
                 └────────────────────────┘
                    │              │
         Same domain│              │New domain
                    │              │
                    ▼              ▼
         ┌──────────────┐    ┌──────────────────┐
         │Same namespace│    │Create new cert    │
         │or different? │    │for new domain     │
         └──────────────┘    │                  │
            │         │      │kubectl apply -f  │
    Same ns │         │Diff  │new-cert.yaml     │
            │         │ns    └──────────────────┘
            ▼         ▼
    ┌────────────┐ ┌────────────────┐
    │Share same  │ │Copy cert to    │
    │secret in   │ │new namespace   │
    │ingress TLS │ │                │
    └────────────┘ │kubectl get     │
                   │secret -n old | │
                   │sed ... |       │
                   │kubectl apply   │
                   └────────────────┘
```

---

### Complete Workflow for Adding HTTPS to Any New Deployment

#### Checklist:

**Step 1: Determine Certificate Needs**
- [ ] Am I using an existing domain? (e.g., `ingress-test.click`)
  - ✅ Yes → Copy existing certificate
  - ❌ No → Create new certificate
- [ ] What namespace will my app be in?
- [ ] What is my ingress path? (must be unique on the same host)

**Step 2: Prepare Certificate**

**Option A: Copy existing certificate (same domain)**
```bash
kubectl get secret <source-secret> -n <source-namespace> -o yaml | \
  sed 's/namespace: <source-namespace>/namespace: <target-namespace>/' | \
  sed 's/name: <source-secret>/name: <target-secret>/' | \
  kubectl apply -f -

# Verify
kubectl get secret <target-secret> -n <target-namespace>
```

**Option B: Create new certificate (new domain)**
```bash
# Create certificate.yaml with new domain
kubectl apply -f cert-manager/new-certificate.yaml

# Wait for issuance
kubectl get certificate -n <namespace>
kubectl describe certificate <cert-name> -n <namespace>
```

**Step 3: Configure Ingress**

Create or update your app's ingress template:
```yaml
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - <your-domain>
    secretName: <secret-name-in-same-namespace>
  rules:
  - host: <your-domain>
    http:
      paths:
      - path: /<your-path>
        pathType: Prefix
        backend:
          service:
            name: <your-service>
            port:
              number: 80
```

**Step 4: Deploy Application**
```bash
helm upgrade --install <app-name> ./<app-chart> \
  --namespace <namespace> \
  --create-namespace \
  --values ./<app-chart>/values-<env>.yaml
```

**Step 5: Verify HTTPS Works**
```bash
# Check ingress was created
kubectl get ingress -n <namespace>

# Check what cert is being served
echo | openssl s_client -servername <your-domain> -connect <your-domain>:443 2>/dev/null | \
  openssl x509 -noout -issuer -subject

# Should see:
# issuer=C=US, O=Let's Encrypt, CN=R13
# subject=CN=<your-domain>

# Test connection
curl -I https://<your-domain>/<your-path>
# Should see: HTTP/2 200
```

**Step 6: Check Ingress Controller Logs (if issues)**
```bash
kubectl logs -n ingress-nginx -l app.kubernetes.io/component=controller --tail=50 | grep <namespace>
```

---

### Common Patterns Summary

| Scenario | Domain | Namespace | Certificate Action | Example |
|----------|--------|-----------|-------------------|---------|
| New app on same domain, same namespace | Same | Same | **Share** existing secret | webapp2 + webapp3 both in `prod2` |
| New app on same domain, different namespace | Same | Different | **Copy** certificate to new namespace | webapp2 in `prod2`, argocd in `argocd` |
| New app on different domain | Different | Any | **Create** new certificate | `ingress-test.click` vs `api.example.com` |
| Subdomain (wildcard cert) | `*.example.com` | Any | **Copy** wildcard cert or create new | `app1.example.com`, `app2.example.com` |

---

### Pro Tips

1. **Certificate Naming**: Use descriptive names that indicate the domain:
   - `webapp-tls` for `ingress-test.click`
   - `api-tls` for `api.example.com`
   - `wildcard-tls` for `*.example.com`

2. **Namespace Organization**: Group related apps in the same namespace to share certificates easily

3. **DNS First**: Always update DNS before creating certificates (Let's Encrypt needs to reach your domain)

4. **Rate Limits**: Let's Encrypt has [rate limits](https://letsencrypt.org/docs/rate-limits/). Use staging for testing:
   ```yaml
   spec:
     acme:
       server: https://acme-staging-v02.api.letsencrypt.org/directory
   ```

5. **Wildcard Certificates**: If you have many subdomains, consider a wildcard cert:
   ```yaml
   spec:
     dnsNames:
     - "*.example.com"
     - "example.com"
   ```
   (Requires DNS01 challenge instead of HTTP01)

6. **Certificate Expiry**: Let's Encrypt certs expire in 90 days. cert-manager auto-renews them ~30 days before expiry. Monitor with:
   ```bash
   kubectl get certificates -A
   ```

7. **Troubleshooting**: Always check:
   - Certificate is in same namespace as ingress
   - SecretName matches in both Certificate and Ingress
   - DNS points to load balancer
   - Ingress controller has RBAC `get` permission for secrets
