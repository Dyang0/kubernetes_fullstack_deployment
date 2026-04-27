- (EBS CSI Repo)[https://github.com/kubernetes-sigs/aws-ebs-csi-driver/tree/master]
- Demo : (Static Provisioning)[https://github.com/kubernetes-sigs/aws-ebs-csi-driver/tree/master/examples/kubernetes/static-provisioning]

### aws-ebs-csi-driver installation
- this uses a secret + helm. refer to the official repo for other methods

1. terraform init
2. terraform apply

terraform output -raw k0s_cluster > k0sctl.yaml

kubectl get pods -n kube-system
NAME                                 READY   STATUS    RESTARTS      AGE
aws-cloud-controller-manager-pmnml   0/1     Error     3 (62s ago)   2m52s
coredns-7bf57bcbd8-6hrm2             0/1     Pending   0             3m36s
coredns-7bf57bcbd8-k86lp             0/1     Pending   0             3m23s
konnectivity-agent-bt5zb             1/1     Running   0             3m32s
konnectivity-agent-fmwgt             1/1     Running   3 (8s ago)    3m31s
konnectivity-agent-qsxz9             1/1     Runnin g   3 (16s ago)   3m32s
konnectivity-agent-ttf66             1/1     Running   3 (16s ago)   3m32s
kube-proxy-5sjld                     1/1     Running   0             3m35s
kube-proxy-h6m8n                     1/1     Running   0             3m32s
kube-proxy-k4w8c                     1/1     Running   0             3m32s
kube-proxy-w4b7z                     1/1     Running   0             3m32s
kube-router-6w4lq                    1/1     Running   0             3m35s
kube-router-b7bcs                    1/1     Running   0             3m32s
kube-router-vhckx                    1/1     Running   0             3m32s
kube-router-vnqsh                    1/1     Running   0             3m32s
metrics-server-7446cc488c-g6fjh      0/1     Pending   0             3m31s

```bash
k0sctl apply --config k0sctl.yaml
k0sctl kubeconfig --config k0sctl.yaml > kubeconfig
export KUBECONFIG=$PWD/kubeconfig
kubectl get nodes

kubectl -n kube-system create secret generic aws-secret \
  --from-literal=key_id=<insert here> \
  --from-literal=access_key=<insert here>

kubectl delete secret aws-secret -n kube-system

kubectl get secret aws-secret -n kube-system -o yaml


helm repo add aws-ebs-csi-driver https://kubernetes-sigs.github.io/aws-ebs-csi-driver
helm repo update
  helm upgrade --install b-aws-ebs-csi-driver \
  --namespace kube-system \
  --values ebs-csi-values.yaml \
  aws-ebs-csi-driver/aws-ebs-csi-driver

kubectl apply -f manifests-dp
kubectl get pvc ebs-claim

kubectl delete -f manifests
```
- refer to the static provisioning demo for further steps

#### Helpful commands

- adding "-o yaml" or "-n <namespace>" helps with debugging

 1. Check if StorageClass exists:
  kubectl get storageclass

  2. Get detailed StorageClass info:
  kubectl describe storageclass ebs-sc

  3. Check EBS CSI driver pods:
  kubectl get pods -n kube-system | grep ebs-csi

  4. Test the StorageClass with a PVC:
  kubectl apply -f - <<EOF
  apiVersion: v1
  kind: PersistentVolumeClaim
  metadata:
    name: test-ebs-claim
  spec:
    accessModes:
      - ReadWriteOnce
    storageClassName: ebs-sc
    resources:
      requests:
        storage: 4Gi
  EOF

  5. Check PVC status:
  kubectl get pvc test-ebs-claim
  kubectl describe pvc test-ebs-claim

  The PVC should show Pending status until a Pod uses it (due to WaitForFirstConsumer), then it should become Bound
   when you create a Pod that uses it.

  6. Clean up test:
  kubectl delete pvc test-ebs-claim

```bash
kubectl get pvc <specific pvc> -o yaml
kubectl get pc <specific pv> -o yaml

kubectl get pods -o yaml
kubectl get pods -n kube-system | grep ebs 
kubectl describe pod <specific pod> -n <specific namespace>

kubectl get nodes --show-labels
kubectl get csinode <worker node> -o yaml

kubectl top pods
kubectl get events
```

#### For reference 
- No need for these commands after fixing with new Helm values (make sure you are not manually editing values to make it work)

``` bash
  kubectl label node ip-172-31-24-11 topology.kubernetes.io/zone=us-east-1
  
  kubectl -n kube-system edit daemonset ebs-csi-node (make sure you are not manually editing values to make it work)
```

- Helm values that were added to fix configuration issue with k0s + EBS CSI
()[https://github.com/k0sproject/k0s/issues/1842#issuecomment-1157291957]

##### A Typical Flow
1. If you're using Terraform + k0sctl, your flow is:

2. Terraform provisions EC2, security groups, keys.

3. Terraform outputs a k0sctl.yaml config based on instance IPs.

4. You run k0sctl apply to create the actual Kubernetes control plane and nodes.

4. Once the cluster is up, you configure kubectl access.

5. Then you use Helm to install applications into the cluster.

