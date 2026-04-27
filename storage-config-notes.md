# Storage Configuration Notes

## EmptyDir vs PVC Changes

### Original PVC Configuration
```yaml
---
# 1. Shared volume for logs
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: logs-volume
  namespace: monitoring
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi

# In each deployment:
      volumes:
      - name: log-storage
        persistentVolumeClaim:
          claimName: logs-volume
```

### EmptyDir Configuration (Current)
```yaml
# Removed PVC - using emptyDir instead

# In each deployment:
      volumes:
      - name: log-storage
        emptyDir: {}

# Added node affinity to ensure pods run on same node:
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
            - matchExpressions:
              - key: kubernetes.io/hostname
                operator: Exists
```

## To Revert to PVC:

1. **Add back the PVC definition** at the top of the file
2. **Replace all `emptyDir: {}` with:**
   ```yaml
   persistentVolumeClaim:
     claimName: logs-volume
   ```
3. **Remove node affinity** (not needed with PVC)
4. **Ensure your cluster has:**
   - StorageClass for dynamic provisioning, OR
   - Manually created PersistentVolume

## Key Differences:

- **EmptyDir**: Ephemeral, shared on same node, data lost on pod restart
- **PVC**: Persistent, can survive pod restarts, requires storage provisioning