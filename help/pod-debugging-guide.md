# Pod Debugging Guide

This guide shows how to check which worker nodes your pods are running on and troubleshoot connectivity issues.

## Check Pod Locations

### Basic Pod Information
```bash
# List pods in a specific namespace with node information
kubectl get pods -n <namespace> -o wide

# List all pods across all namespaces
kubectl get pods --all-namespaces -o wide
```

### Your Application Pods

#### Check Webapp Pod Location
```bash
# Check your helm app pods in the prod namespace
kubectl get pods -n prod -o wide
```

Example output:
```
NAME                         READY   STATUS    RESTARTS   AGE   IP          NODE                                          
myhelmapp-66b96469d8-m89dg   1/1     Running   0          22m   10.0.3.10   ip-172-31-16-213.us-east-2.compute.internal
```

#### Check Ingress Controller Pods
```bash
# Check nginx ingress controller pods
kubectl get pods -n ingress-nginx -o wide
```

Example output:
```
NAME                                            READY   STATUS    RESTARTS   AGE   IP           NODE                                          
ingress-nginx-controller-77985bc9b6-dggl4       1/1     Running   0          13m   10.0.3.167   ip-172-31-16-213.us-east-2.compute.internal
ingress-nginx-controller-77985bc9b6-tbgn8       1/1     Running   0          13m   10.0.0.106   ip-172-31-24-32.us-east-2.compute.internal
ingress-nginx-defaultbackend-6564cdf456-82j4k   1/1     Running   0          13m   10.0.3.38    ip-172-31-16-213.us-east-2.compute.internal
```

## Node Information

### Get Node Details
```bash
# List all nodes with external IPs
kubectl get nodes -o wide
```

Example output:
```
NAME                                          STATUS   ROLES           AGE   VERSION       INTERNAL-IP     EXTERNAL-IP     
ip-xxx-xx-xx-xxx.<region>.compute.internal    Ready    <none>          19m   v1.26.2+k0s   172.31.x.x      <worker-ip-1>
ip-xxx-xx-xx-xxx.<region>.compute.internal    Ready    <none>          19m   v1.26.2+k0s   172.31.x.x      <worker-ip-2>
ip-xxx-xx-xx-xx.<region>.compute.internal     Ready    <none>          19m   v1.26.2+k0s   172.31.x.x      <worker-ip-3>
ip-xxx-xx-xx-xx.<region>.compute.internal     Ready    control-plane   19m   v1.26.2+k0s   172.31.x.x      <controller-ip>
```

### Filter Pods by Node
```bash
# See which pods are running on a specific node
kubectl get pods --all-namespaces -o wide --field-selector spec.nodeName=<node-name>
```

## Service and Connectivity Debugging

### Check Service Endpoints
```bash
# Check service endpoints (which pods are backing the service)
kubectl get endpoints -n prod
kubectl get endpoints -n ingress-nginx
```

### Check Service Details
```bash
# Get detailed service information
kubectl describe svc <service-name> -n <namespace>

# Examples:
kubectl describe svc myhelmapp -n prod
kubectl describe svc ingress-nginx-controller -n ingress-nginx
```

### Test NodePort Connectivity
```bash
# Test your app directly via NodePort (bypass LoadBalancer)
curl -I http://<node-external-ip>:<nodeport>

# Examples from your setup:
curl -I http://<node-external-ip>:30792  # Your webapp NodePort
curl -I http://<node-external-ip>:32417  # Ingress controller NodePort
```

### Check LoadBalancer Status
```bash
# Check LoadBalancer service details
kubectl get svc -n ingress-nginx ingress-nginx-controller

# Get LoadBalancer configuration
kubectl describe svc ingress-nginx-controller -n ingress-nginx
```

## Troubleshooting Tips

### Pod Distribution
- Pods can run on any available worker node
- Ingress controller pods don't need to be on the same nodes as your app pods
- Use `kubectl scale deployment <name> --replicas=<number>` to create multiple replicas across nodes

### Connection Flow
```
Internet → AWS LoadBalancer → NodePort (any node with ingress controller) → Service → Pod (specific node)
```

### Common Issues
1. **LoadBalancer not working but NodePort works**: AWS target group health checks may be failing
2. **Service has no endpoints**: Pod labels don't match service selector
3. **Connection refused**: Pod not ready or port configuration incorrect

### Health Check Debugging
```bash
# Check ingress controller health endpoint
curl http://<node-ip>:30694/healthz

# Check ingress controller logs
kubectl logs -n ingress-nginx -l app.kubernetes.io/name=ingress-nginx --tail=10
```

## Your Current Setup Summary

- **Webapp Pod**: Running on `ip-xxx-xx-xx-xxx.<region>.compute.internal` (<worker-ip-1>)
- **Ingress Controllers**: Running on nodes `ip-xxx-xx-xx-xxx.<region>.compute.internal` and `ip-xxx-xx-xx-xx.<region>.compute.internal`
- **LoadBalancer**: `<your-nlb-dns>.elb.<region>.amazonaws.com`
- **Working NodePorts**: 30792 (webapp), 32417 (ingress HTTP), 32193 (ingress HTTPS)