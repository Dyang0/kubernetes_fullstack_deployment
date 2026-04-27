
# Vault Deployment Steps

```bash

# apply terraform
terraform init
terraform apply -auto-approve

# deploy cluster
terraform output -raw k0s_cluster > k0sctl.yaml
k0sctl apply --config k0sctl.yaml
k0sctl kubeconfig --config k0sctl.yaml > kubeconfig
export KUBECONFIG=./kubeconfig

# deploy cert-manager
kubectl apply -f cert-manager/cert-manager.yaml
kubectl wait --for=condition=ready pod -l app.kubernetes.io/instance=cert-manager -n cert-manager --timeout=300s

# create namespace
kubectl create namespace vault

# deploy EBS
kubectl -n vault create secret generic aws-secret \
  --from-literal=key_id=<insert here>  \
  --from-literal=access_key=<insert here> 

helm repo add aws-ebs-csi-driver https://kubernetes-sigs.github.io/aws-ebs-csi-driver
helm repo update
  helm upgrade --install b-aws-ebs-csi-driver \
  --namespace vault \
  --values ebs-csi-values.yaml \
  aws-ebs-csi-driver/aws-ebs-csi-driver


# apply storageclass.yml
kubectl apply -f storageclass.yaml

# apply vault certificates
kubectl apply -f vault-certificates.yaml

# create secret for auto-unseal, described in values.yaml
kubectl -n vault create secret generic eks-creds \
  --from-literal=AWS_ACCESS_KEY_ID=<insert here>  \
  --from-literal=AWS_SECRET_ACCESS_KEY=<insert here> 

# apply helm charge with override values
helm install vault hashicorp/vault --namespace vault --create-namespace --values values.yml

# initialize one vault pod so all pods unseal
# how it works: once 1 vault pod is initialized the other pods follow and won't have to reinitialize again
kubectl exec -it vault-0 -n vault -- /bin/sh
export VAULT_ADDR="https://127.0.0.1:8200"
export VAULT_CACERT="/vault/userconfig/tls-ca/ca.crt" 

vault operator init -format=json # keep track of root_token, this will be used to login
exit

# connect via load balancer created automatically on aws console (in us-east-2)
kubectl get svc vault-ui -n vault
https://<EXTERNAL-IP-OR-HOSTNAME>:8200

# EXAMPLE
https://a691c77e9996f40f2a3d7b19687ac9c0-151190768.us-east-2.elb.amazonaws.com:8200/

```

## Helpful commands

```bash

# debugging
kubectl describe pod vault-0 -n vault   
kubectl logs vault-0 -n vault
kubectl get pvc -n vault

# delete vault pods (IF YOU NEED TO CLEANUP)
kubectl scale statefulset vault --replicas=0 -n vault
helm uninstall vault -n vault
kubectl get pvc -n vault
kubectl delete pvc -n vault --all
kubectl delete svc vault-ui -n vault  # takes a bit for some reason

# vault commands
vault status
vault secrets list
vault list cubbyhole
vault read cubbyhole/test

# vault login
export VAULT_ADDR='https://127.0.0.1:8200'
export VAULT_SKIP_VERIFY=true

vault login # Login first (you'll need your root token from initialization)

```

## File references
```bash
# ebs-csi-values.yaml

awsAccessSecret:
  name: aws-secret # Name of your secret
  keyId: key_id # Key in the secret for AWS Access Key ID
  accessKey: access_key # Key in the secret for AWS Secret Access Key
sidecars:
  nodeDriverRegistrar:
    env:
      - name: DRIVER_REG_SOCK_PATH
        value: /var/lib/k0s/kubelet/plugins/ebs.csi.aws.com/csi.sock

node:
  kubeletPath: /var/lib/k0s/kubelet

```

```bash
# storageclass.yaml

apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: ebs-sc
provisioner: ebs.csi.aws.com
volumeBindingMode: WaitForFirstConsumer


```

```bash
# vault-certificates.yaml

# Step 1: Create a self-signed issuer
apiVersion: cert-manager.io/v1
kind: Issuer
metadata:
  name: vault-selfsigned-issuer
  namespace: vault
spec:
  selfSigned: {}
---
# Step 2: Create CA certificate
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: vault-ca
  namespace: vault
spec:
  isCA: true
  commonName: vault-ca
  secretName: tls-ca          # This creates the tls-ca secret automatically!
  privateKey:
    algorithm: RSA
    size: 2048
  issuerRef:
    name: vault-selfsigned-issuer
    kind: Issuer
  duration: 87600h     # 10 years (CA should be long-lived)
  renewBefore: 8760h   # Renew 1 year before expiry
---
# Step 3: Create CA issuer using the CA cert
apiVersion: cert-manager.io/v1
kind: Issuer
metadata:
  name: vault-ca-issuer
  namespace: vault
spec:
  ca:
    secretName: tls-ca
---
# Step 4: Create server certificate
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: vault-server-cert
  namespace: vault
spec:
  secretName: tls-server      # This creates the tls-server secret automatically!
  issuerRef:
    name: vault-ca-issuer
    kind: Issuer
  commonName: vault.vault.svc.cluster.local
  dnsNames:
    - vault
    - vault.vault
    - vault.vault.svc
    - vault.vault.svc.cluster.local
    - vault-0.vault-internal
    - vault-1.vault-internal
    - vault-2.vault-internal
    - vault-0.vault-internal.vault.svc.cluster.local
    - vault-1.vault-internal.vault.svc.cluster.local
    - vault-2.vault-internal.vault.svc.cluster.local
    - "*.vault-internal"
    - "*.vault-internal.vault.svc.cluster.local"
  ipAddresses:
    - 127.0.0.1
  duration: 8760h     # 1 year
  renewBefore: 720h   # Renew 30 days before expiry
  privateKey:
    algorithm: RSA
    size: 2048

```


```bash
# values.yaml

server:
  # Switch to OSS (free) Vault
  image:
    repository: "hashicorp/vault"
    tag: "1.16.1"

  # Minimum resources for testing
  resources:
    requests:
      memory: 512Mi
      cpu: 500m
    limits:
      memory: 1Gi
      cpu: 1

  readinessProbe:
    enabled: true
    path: "/v1/sys/health?standbyok=true&sealedcode=204&uninitcode=204"
    port: 8100  # Use the health check listener port
  livenessProbe:
    enabled: true
    path: "/v1/sys/health?standbyok=true"
    initialDelaySeconds: 60
    port: 8100  # Use the health check listener port

  extraEnvironmentVars:
    VAULT_CACERT: /vault/userconfig/tls-ca/ca.crt

  # Load AWS credentials from Kubernetes secret for auto-unseal
  extraSecretEnvironmentVars:
    - envName: AWS_ACCESS_KEY_ID
      secretName: eks-creds
      secretKey: AWS_ACCESS_KEY_ID
    - envName: AWS_SECRET_ACCESS_KEY
      secretName: eks-creds
      secretKey: AWS_SECRET_ACCESS_KEY

  extraVolumes:
    - type: secret
      name: tls-server
    - type: secret
      name: tls-ca
    # - type: secret
    #   name: kms-creds  # you may not need this if AWS creds are in extraSecretEnvironmentVars

  dataStorage:
    enabled: true
    size: 1Gi
    mountPath: "/vault/data"
    storageClass: ebs-sc
    accessMode: ReadWriteOnce

  auditStorage:
    enabled: true
    size: 500Mi
    mountPath: "/vault/audit"
    storageClass: ebs-sc
    accessMode: ReadWriteOnce

  ha:
    enabled: true
    replicas: 3
    raft:
      enabled: true
      setNodeId: true
      config: |
        ui = true
        cluster_name = "vault-integrated-storage"
        listener "tcp" {
          address = "[::]:8200"
          cluster_address = "[::]:8201"
          tls_cert_file = "/vault/userconfig/tls-server/tls.crt"
          tls_key_file  = "/vault/userconfig/tls-server/tls.key"
        }
        
        # Health check listener - accessible from pod network
        listener "tcp" {
          address = "[::]:8100" 
          tls_disable = true
        }
        

        storage "raft" {
          path = "/vault/data"
          retry_join {
            leader_api_addr = "https://vault-0.vault-internal:8200"
            leader_ca_cert_file = "/vault/userconfig/tls-ca/ca.crt"
            leader_client_cert_file = "/vault/userconfig/tls-server/tls.crt"
            leader_client_key_file = "/vault/userconfig/tls-server/tls.key"
          }
          retry_join {
            leader_api_addr = "https://vault-1.vault-internal:8200"
            leader_ca_cert_file = "/vault/userconfig/tls-ca/ca.crt"
            leader_client_cert_file = "/vault/userconfig/tls-server/tls.crt"
            leader_client_key_file = "/vault/userconfig/tls-server/tls.key"
          }
          retry_join {
            leader_api_addr = "https://vault-2.vault-internal:8200"
            leader_ca_cert_file = "/vault/userconfig/tls-ca/ca.crt"
            leader_client_cert_file = "/vault/userconfig/tls-server/tls.crt"
            leader_client_key_file = "/vault/userconfig/tls-server/tls.key"
          }
        }

        seal "awskms" {
          region     = "us-east-2"        # e.g. us-east-1
          kms_key_id = "049b577c-65f4-4156-b2c7-33ab607d6ada"        # your AWS KMS Key ID, not sure if this is secure but should be fine for developing
        }

ui:
  enabled: true
  serviceType: "LoadBalancer"
  serviceNodePort: null
  externalPort: 8200


```