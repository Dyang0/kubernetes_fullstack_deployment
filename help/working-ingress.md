# Working Ingress Configuration Guide

This document explains how to properly configure ingress-nginx controller with AWS Network Load Balancer (NLB) and deploy a webapp to work correctly.

## Issue Encountered

The initial configuration failed because the AWS Load Balancer target type was set to `ip`, which targets pod IPs directly. This caused connectivity issues as the NLB couldn't reliably reach the ingress controller pods.

## Solution Applied

Changed the NLB target type from `ip` to `instance`, which targets the EC2 worker nodes instead of individual pod IPs.

### Key Configuration Change

**File Modified**: Service annotations via Helm upgrade (not a physical file change)

**Before (Not Working):**
```yaml
annotations:
  service.beta.kubernetes.io/aws-load-balancer-type: nlb
  service.beta.kubernetes.io/aws-load-balancer-nlb-target-type: ip  # ❌ Targets pod IPs
```

**After (Working):**
```yaml
annotations:
  service.beta.kubernetes.io/aws-load-balancer-type: nlb
  service.beta.kubernetes.io/aws-load-balancer-nlb-target-type: instance  # ✅ Targets EC2 instances
```

## Step-by-Step Implementation

### Step 1: Install ingress-nginx Controller

```bash
# Add ingress-nginx Helm repository
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update

# Install ingress-nginx with correct NLB configuration
helm upgrade --install ingress-nginx ingress-nginx/ingress-nginx \
  --namespace ingress-nginx \
  --create-namespace \
  --set controller.service.type=LoadBalancer \
  --set controller.service.annotations."service\.beta\.kubernetes\.io/aws-load-balancer-type"="nlb" \
  --set controller.service.annotations."service\.beta\.kubernetes\.io/aws-load-balancer-nlb-target-type"="instance"
```

**What this creates:**
- Network Load Balancer (NLB) in AWS
- Two target groups:
  - TCP:80 for HTTP traffic
  - TCP:443 for HTTPS traffic
- LoadBalancer service that exposes ingress controller

### Step 2: Configure Webapp Helm Chart

**File**: `webapp/values-prod.yaml`
```yaml
appName: myhelmapp
namespace: prod
replicas: 1

configmap:
  name: helmappconfigmapv1.0
  data:
    CUSTOM_HEADER: 'This app was deployed with helm'

image:
  name: devopsjourney1/mywebapp
  tag: latest

# Ingress configuration
ingress:
  enabled: true
  host: webapp.example.com
  annotations:
    kubernetes.io/ingress.class: "nginx"
    nginx.ingress.kubernetes.io/ssl-redirect: "false"
  tls:
    enabled: false
    secretName: webapp-tls

# Service configuration - IMPORTANT: ClusterIP, not NodePort
service:
  type: ClusterIP  # ✅ Changed from NodePort to ClusterIP
  port: 80
  targetPort: 80   # ✅ Changed from 5000 to 80 (matches Flask app port)
```

**Key fixes made:**
1. **Service type**: Changed from `NodePort` to `ClusterIP` (ingress handles external access)
2. **Target port**: Changed from `5000` to `80` (Flask app runs on port 80)

### Step 3: Fix Webapp Templates

**File**: `webapp/templates/deployment.yaml`
```yaml
# Fixed container port to use values
ports:
  - containerPort: {{ .Values.service.targetPort }}  # Now uses 80
```

**File**: `webapp/templates/service.yaml`
```yaml
spec:
  ports:
    - port: {{ .Values.service.port }}        # 80
      targetPort: {{ .Values.service.targetPort }}  # 80
      protocol: TCP
      name: flask
  selector:
    app: {{ .Values.appName }}
    tier: frontend
  type: {{ .Values.service.type }}  # ClusterIP
```

**File**: `webapp/templates/ingress.yaml`
```yaml
spec:
  ingressClassName: nginx
  rules:
  - # Remove host restriction to accept any hostname
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: {{ .Values.appName }}
            port:
              number: 80
```

### Step 4: Deploy Webapp

```bash
# Deploy webapp with corrected configuration
helm upgrade --install webapp ./webapp \
  --namespace prod \
  --create-namespace \
  --values ./webapp/values-prod.yaml
```

## Port Configuration Explanation

### Port 80 (HTTP) Flow
```
Internet (HTTP:80) 
  ↓
AWS NLB (a9383605c3bd94c0f947dcd0ef7d1d44-a975e4987f8ef039.elb.us-east-2.amazonaws.com:80)
  ↓
Target Group: k8s-ingressn-ingressn-05d50873b3 (TCP:80)
  ↓
Worker Node Instances (3.17.37.45, 18.222.238.105, 13.59.232.164)
  ↓
NodePort: 32475
  ↓
ingress-nginx-controller Pod (10.0.2.89:80)
  ↓
Ingress Rules Processing
  ↓
myhelmapp Service (ClusterIP: 10.106.71.10:80)
  ↓
myhelmapp Pod (10.0.0.65:80)
  ↓
Flask Application
```

### Port 443 (HTTPS) Flow
```
Internet (HTTPS:443)
  ↓
AWS NLB (a9383605c3bd94c0f947dcd0ef7d1d44-a975e4987f8ef039.elb.us-east-2.amazonaws.com:443)
  ↓
Target Group: k8s-ingressn-ingressn-c8b504f23d (TCP:443)
  ↓
Worker Node Instances
  ↓
NodePort: 30286
  ↓
ingress-nginx-controller Pod (10.0.2.89:443)
  ↓
SSL Termination → HTTP
  ↓
Same as HTTP flow above
```

## AWS Target Groups Explained

### Target Group 1: `k8s-ingressn-ingressn-05d50873b3`
- **Protocol**: TCP:80
- **Purpose**: HTTP traffic
- **Targets**: EC2 instances (worker nodes)
- **Health Check**: Checks NodePort 32475 availability
- **Target Type**: `instance` (EC2 instances, not pod IPs)

### Target Group 2: `k8s-ingressn-ingressn-c8b504f23d`
- **Protocol**: TCP:443
- **Purpose**: HTTPS traffic
- **Targets**: EC2 instances (worker nodes)
- **Health Check**: Checks NodePort 30286 availability
- **Target Type**: `instance` (EC2 instances, not pod IPs)

## Troubleshooting Commands

### Check LoadBalancer Service
```bash
kubectl get svc -n ingress-nginx ingress-nginx-controller
kubectl describe svc -n ingress-nginx ingress-nginx-controller
```

### Check Ingress Resource
```bash
kubectl get ingress -n prod
kubectl describe ingress myhelmapp-ingress -n prod
```

### Check Webapp Status
```bash
kubectl get pods -n prod -o wide
kubectl get svc -n prod
kubectl get endpoints -n prod
```

### Test Connectivity
```bash
# Test LoadBalancer
curl -I http://a9383605c3bd94c0f947dcd0ef7d1d44-a975e4987f8ef039.elb.us-east-2.amazonaws.com

# Test NodePort directly
curl -I http://3.17.37.45:32475

# Test pod directly
kubectl exec -it myhelmapp-c79c745d9-lkclc -n prod -- curl -I localhost:80
```

## Final Working Configuration

### LoadBalancer URL
```
http://a9383605c3bd94c0f947dcd0ef7d1d44-a975e4987f8ef039.elb.us-east-2.amazonaws.com
```

### Service Details
```bash
$ kubectl get svc -n ingress-nginx ingress-nginx-controller
NAME                       TYPE           CLUSTER-IP      EXTERNAL-IP                                                                     PORT(S)                      AGE
ingress-nginx-controller   LoadBalancer   10.101.83.222   a9383605c3bd94c0f947dcd0ef7d1d44-a975e4987f8ef039.elb.us-east-2.amazonaws.com   80:32475/TCP,443:30286/TCP   26m
```

### Node Information
```bash
$ kubectl get nodes -o wide
NAME                                          EXTERNAL-IP      
ip-172-31-34-41.us-east-2.compute.internal    3.17.37.45       
ip-172-31-39-95.us-east-2.compute.internal    18.222.238.105   
ip-172-31-44-177.us-east-2.compute.internal   13.59.232.164    
```

---

## Visual Connection Flow Diagram

### Complete Traffic Flow from Internet to Application

```
┌─────────────────────────────────────────────────────────────────┐
│                           INTERNET                              │
│                     (HTTP Request)                             │
└─────────────────────┬───────────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────────┐
│                    AWS Network Load Balancer                   │
│    a9383605c3bd94c0f947dcd0ef7d1d44-a975e4987f8ef039...       │
│                                                                 │
│  Port 80 (HTTP)                    Port 443 (HTTPS)           │
│       │                                   │                    │
│       ▼                                   ▼                    │
│  Target Group                        Target Group              │
│  TCP:80                             TCP:443                   │
│  05d50873b3                         c8b504f23d                │
└─────┬───────────────────────────────────┬───────────────────────┘
      │                                   │
      ▼                                   ▼
┌─────────────────────────────────────────────────────────────────┐
│                    EC2 Worker Nodes                            │
│                   (Target Type: instance)                      │
│                                                                 │
│  Node 1: 3.17.37.45        Node 2: 18.222.238.105            │
│  Node 3: 13.59.232.164     Control: 18.191.191.155           │
│                                                                 │
│  NodePort 32475 (HTTP)     NodePort 30286 (HTTPS)            │
└─────┬───────────────────────────────────┬───────────────────────┘
      │                                   │
      ▼                                   ▼
┌─────────────────────────────────────────────────────────────────┐
│                 ingress-nginx-controller Pod                   │
│                    (Running on Node 1)                         │
│                     IP: 10.0.2.89                             │
│                                                                 │
│  Port 80 (HTTP)                   Port 443 (HTTPS)            │
│       │                                 │                      │
│       │                                 ▼                      │
│       │                         [SSL Termination]             │
│       │                                 │                      │
│       ▼─────────────────────────────────┘                      │
│                    HTTP Processing                              │
│                   (Ingress Rules)                              │
└─────┬───────────────────────────────────────────────────────────┘
      │
      ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Kubernetes Service                        │
│                 myhelmapp (ClusterIP)                          │
│                   IP: 10.106.71.10:80                         │
│                                                                 │
│  Selector: app=myhelmapp, tier=frontend                       │
└─────┬───────────────────────────────────────────────────────────┘
      │
      ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Application Pod                           │
│                myhelmapp-c79c745d9-lkclc                       │
│                     IP: 10.0.0.65:80                          │
│                (Running on Node 2)                             │
│                                                                 │
│                   Flask Application                            │
│              devopsjourney1/mywebapp:latest                    │
└─────────────────────────────────────────────────────────────────┘
```

### Key Points in the Flow

1. **AWS NLB**: Distributes traffic across healthy EC2 instances
2. **Target Groups**: Separate handling for HTTP (80) and HTTPS (443)
3. **NodePorts**: Kubernetes exposes services on all nodes via high ports
4. **ingress-nginx**: Routes traffic based on ingress rules to backend services
5. **ClusterIP Service**: Internal load balancing to application pods
6. **Application Pod**: Runs the actual Flask application

### Why `instance` Target Type Works Better

- **Reliability**: Targets stable EC2 instances instead of changing pod IPs
- **Simplicity**: Uses standard NodePort mechanism that Kubernetes manages
- **Health Checks**: AWS can easily verify instance health via NodePort
- **Load Balancing**: NLB distributes across all worker nodes automatically

This configuration ensures high availability and proper load distribution while maintaining simplicity in troubleshooting and management.

---

## Target Type Comparison: `instance` vs `ip`

### Traffic Flow Comparison

#### `target-type=instance` (Traditional)
```
Internet → NLB → EC2 Instance:NodePort → Pod
```
1. NLB targets **EC2 instances** 
2. Traffic hits **any worker node** on NodePort (e.g., 32088)
3. **kube-proxy** routes to actual pod (wherever it runs)
4. Extra network hop if pod is on different node

#### `target-type=ip` (Direct)
```
Internet → NLB → Pod IP directly
```
1. NLB targets **pod IPs** directly
2. Traffic goes **straight to the pod**
3. No NodePort or kube-proxy routing needed
4. One less network hop

### Detailed Comparison

| Aspect | `target-type=instance` | `target-type=ip` |
|--------|------------------------|------------------|
| **Setup Complexity** | ❌ Complex (needs EC2 tags) | ✅ Simple (no tags needed) |
| **Network Hops** | ❌ More (NLB→Instance→Pod) | ✅ Fewer (NLB→Pod) |
| **Performance** | ❌ Slightly slower | ✅ Slightly faster |
| **Pod Restarts** | ✅ No impact (targets don't change) | ⚠️ Brief interruption (30s) |
| **Node Failures** | ✅ Automatic failover | ✅ Automatic failover |
| **Debugging** | ❌ More complex (NodePort layer) | ✅ Simpler (direct connection) |
| **High Availability** | ✅ Works across all nodes | ✅ Works with pod placement |
| **AWS Costs** | Same | Same |

### Which is Better?

**For Most Use Cases: `target-type=ip` is better**

**Reasons:**
1. **Simpler Setup** - No complex EC2 tagging requirements
2. **Better Performance** - Direct routing, fewer network hops
3. **Easier Troubleshooting** - Direct NLB→Pod connection
4. **Works Out of the Box** - No dependency on instance discovery

**When to Use `target-type=instance`:**
- **Multiple ingress replicas** with frequent rolling updates
- **Strict uptime requirements** where even 30-second interruptions matter
- **Complex networking** where you need NodePort-level control

### Real-World Impact

**Pod Restart Scenario:**
- **instance**: No interruption (traffic still flows through NodePort)
- **ip**: 10-30 second interruption while AWS updates target groups

**Performance:**
- **instance**: ~1-2ms extra latency from NodePort routing
- **ip**: Direct connection, minimal latency

### Recommendation

**Use `target-type=ip`** for most setups because:
1. **One ingress-nginx pod** (pod restarts are rare)
2. **Simplicity** is more valuable than handling rare pod restart scenarios  
3. **Better performance** with direct routing
4. **No complex setup** required

If you need zero-downtime during pod restarts, add multiple replicas:
```bash
--set controller.replicaCount=2
```

This gives you the best of both worlds: simple `ip` targeting + high availability.