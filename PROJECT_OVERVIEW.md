# Data Engineer Interview Prep — Government Role

## Quick Reference: Cram Sheet (1.5 hours)

**Read order:** Architecture diagram first (5 min) → Requirements mapping (40 min) → Impact statements (30 min) → Nice-to-haves (10 min) → Review weak spots (5 min)

---

## Architecture Diagram

Use this to walk the interviewer through the system end-to-end.

```
                            ┌──────────────────────────────────────────────────────────┐
                            │                    AWS (us-east-2)                        │
                            │                                                          │
  User ──── HTTPS ────►     │   ┌────────────────────────────────────────────────┐     │
  (ingress-test.click)      │   │          k0s Kubernetes Cluster (v1.26.2)      │     │
                            │   │                                                │     │
                            │   │   ┌───────────────┐    ┌──────────────────┐   │     │
                            │   │   │ NGINX Ingress  │    │   cert-manager   │   │     │
                            │   │   │ Controller     │◄───│  (Let's Encrypt) │   │     │
                            │   │   │ (2-10 replicas │    └──────────────────┘   │     │
                            │   │   │  autoscaled)   │                           │     │
                            │   │   └───────┬────────┘                           │     │
                            │   │           │ path-based routing                 │     │
                            │   │     ┌─────┼──────┬──────────┬─────────┐       │     │
                            │   │     ▼     ▼      ▼          ▼         ▼       │     │
                            │   │  /webapp2  /argocd  /prometheus  /grafana      │     │
                            │   │  (Flask)  (GitOps) (Metrics)   (Dashboards)   │     │
                            │   │                                    │          │     │
                            │   │                              ┌─────┴─────┐    │     │
                            │   │                              │   Loki    │    │     │
                            │   │                              │  (Logs)   │    │     │
                            │   │                              └───────────┘    │     │
                            │   │                                               │     │
                            │   │   ┌───────────────────────────────────┐       │     │
                            │   │   │  HashiCorp Vault (HA: 3 replicas) │       │     │
                            │   │   │  Raft storage │ AWS KMS unseal    │       │     │
                            │   │   │  TLS via cert-manager             │       │     │
                            │   │   └───────────────────────────────────┘       │     │
                            │   │                                               │     │
                            │   └───────────────────────────────────────────────┘     │
                            │                                                          │
                            │   Nodes:                     Storage:                    │
                            │   ┌──────────┐ ┌──────────┐  ┌────────────────────┐     │
                            │   │Controller │ │ Worker×3 │  │ EBS CSI Driver     │     │
                            │   │ +Worker   │ │ (t3.small│  │ gp2 volumes        │     │
                            │   │ (t3.small)│ │  each)   │  │ 50Gb root per node │     │
                            │   └──────────┘ └──────────┘  └────────────────────┘     │
                            │                                                          │
                            │   Networking:                 State:                     │
                            │   ┌──────────────────┐       ┌────────────────────┐     │
                            │   │ NLB (Network LB)  │       │ S3 (Terraform      │     │
                            │   │ → Route53 A record│       │    state, encrypted)│     │
                            │   │ Cross-zone enabled│       │ KMS (Vault unseal) │     │
                            │   └──────────────────┘       └────────────────────┘     │
                            │                                                          │
                            └──────────────────────────────────────────────────────────┘

  CI/CD Pipeline (GitLab CI — triggered by [deployment] tag in commit message):

  ┌─────────────────┐    ┌──────────────────┐    ┌───────────────────┐
  │ Stage 1:        │    │ Stage 2:         │    │ Stage 3:          │
  │ Terraform       │───►│ k0sctl           │───►│ Helm deploy       │
  │ (infra provision│    │ (cluster config) │    │ (apps + ingress)  │
  └─────────────────┘    └──────────────────┘    └────────┬──────────┘
                                                          │
                              ┌──────────────────┐        │
                              │ Stage 5:         │    ┌───▼──────────────┐
                              │ Cleanup          │◄───│ Stage 4:         │
                              │ (manual trigger) │    │ Route53 DNS      │
                              └──────────────────┘    └──────────────────┘
```

---

## Requirements Mapping

### 1. Containers (Docker) and Orchestration (Kubernetes, EKS, GKE) — 2+ years

In this project I built and operate a full Kubernetes platform from the ground up using k0s (v1.26.2) on AWS EC2. The cluster runs a 4-node topology — one combined controller+worker and three dedicated workers — all provisioned via Terraform and configured via k0sctl. I deploy all workloads as containerized applications using Helm charts that I authored, including a Flask web app (`webapp2/`) with full deployment specs defining resource requests/limits (50m–100m CPU, 16Mi–128Mi memory), liveness/readiness probes, and ConfigMap-driven environment injection. The ingress layer uses NGINX Ingress Controller with path-based routing to multiplex six services (webapp, ArgoCD, Prometheus, Grafana, Loki, Vault) behind a single domain with TLS termination. I also deployed HashiCorp Vault as a 3-replica StatefulSet with Raft consensus storage, demonstrating advanced orchestration patterns like StatefulSets, PersistentVolumeClaims, pod anti-affinity, and horizontal pod autoscaling (NGINX scales 2–10 replicas based on CPU/memory thresholds). The EBS CSI Driver integration handles dynamic volume provisioning with `WaitForFirstConsumer` binding for zone-aware scheduling. This isn't a toy cluster — it has production patterns: cert-manager with Let's Encrypt for automated TLS, RBAC policies, health checks on every service, and a pod disruption budget ensuring minimum availability during rolling updates.

**Key talking points:**
- Helm chart authorship (not just `helm install` — wrote templates for deployment, service, ingress, configmap)
- k0s cluster bootstrap with etcd, kuberouter networking, podCIDR/serviceCIDR configuration
- StatefulSet patterns (Vault HA with Raft), not just Deployments
- Resource management: requests vs limits, autoscaling policies, PDB
- Storage: EBS CSI driver, StorageClasses, PVCs with zone-aware binding

---

### 2. Hands-on AWS Experience — 2+ years

The entire infrastructure runs on AWS and I manage every layer of it. Terraform provisions EC2 instances (t3.small) with custom AMI lookups (Ubuntu 20.04, owner `099720109477`), RSA 4096-bit key pairs for SSH access, security groups, and IAM instance profiles (`allowAWSccm`) that grant the Kubernetes cloud controller manager permission to manage AWS resources. The networking stack includes a Network Load Balancer with IP-target-type routing, cross-zone load balancing, and connection draining (60s timeout), fronted by Route53 DNS with alias A records pointing to the NLB. State management uses S3 with server-side encryption for Terraform state and KMS for Vault auto-unseal (key `049b577c`). The CI/CD pipeline uses the AWS CLI extensively — uploading kubeconfig to S3, querying Route53 hosted zones, describing ELBv2 load balancers to extract canonical zone IDs, and upserting DNS records programmatically. EBS provides persistent storage via gp2 volumes (50Gb root per node, plus dynamic PVCs for Vault and Loki). This is production-grade infrastructure-as-code: the S3 backend is encrypted, the Terraform state is locked, and every resource is tagged with `kubernetes.io/cluster/daniel-k0s=owned` for cloud provider integration.

**Key talking points:**
- EC2: instance types, AMI selection, user_data scripts, EBS-optimized, IAM profiles
- Networking: NLB, Route53 alias records, security groups, cross-zone LB
- Storage: S3 (state), EBS (compute), KMS (encryption)
- IAM: instance profiles for cloud controller manager integration
- Terraform: S3 backend with encryption, modular resource definitions

---

### 3. Database Engineering Experience — 2+ years

I manage multiple stateful data systems in this platform. HashiCorp Vault runs as a 3-node high-availability cluster using Raft consensus protocol — this is a distributed database pattern where I handle leader election, data replication across replicas (`vault-0`, `vault-1`, `vault-2`), retry-join configuration for automatic cluster formation, and storage allocation (1Gi data + 500Mi audit per node on EBS-backed PVCs). The cluster's core state lives in etcd, Kubernetes' distributed key-value store, which I configured through k0s with specific network topology (podCIDR `10.244.0.0/16`, serviceCIDR `10.96.0.0/12`). Loki provides log storage with a filesystem-backed persistence layer (10Gi on EBS), and Prometheus handles time-series metrics storage. I designed the storage strategy across the platform — choosing `WaitForFirstConsumer` volume binding to ensure pods and their storage land in the same availability zone, selecting gp2 SSD volumes for balanced IOPS/cost, and implementing StorageClasses that abstract the underlying EBS CSI driver. For Vault specifically, I wrote access control policies (`manager.hcl`, `reader.hcl`) that define CRUD operations on the secret engine paths — this is analogous to database role-based access control where different users get different permission levels (full CRUD vs read-only).

**Key talking points:**
- Raft consensus (Vault HA): leader election, replication, retry-join
- etcd: distributed KV store for cluster state
- Storage design: volume binding modes, StorageClass selection, capacity planning
- Access control: Vault policies (HCL) as database-style RBAC
- Time-series (Prometheus) and log storage (Loki) — different data models, different storage needs

---

### 4. Linux System Engineering — 2+ years

Every node in this cluster runs Ubuntu 20.04 and I manage them at the OS level through Terraform user_data scripts that configure hostnames via EC2 metadata (`/etc/hostname`, `/etc/hosts`). The k0sctl tool SSHes into each node to bootstrap the k0s runtime, configure kubelet, and set up container networking (kuberouter). I work directly with Linux primitives: file permissions (`chmod 600` for SSH keys and TLS certificates), systemd services (k0s runs as a systemd unit), network configuration (pod/service CIDRs, `source_dest_check: false` on worker nodes for cross-node pod routing), and filesystem management (ext4 on EBS volumes via the StorageClass `fsType` parameter). The NGINX ingress controller configuration includes Linux-level tuning — `worker_processes: auto` maps to CPU core count, `worker_connections: 16384` requires kernel `net.core.somaxconn` tuning, and the JSON-structured access logs feed into Loki for centralized analysis. The CI/CD pipeline runs on Alpine Linux containers and uses standard Linux tooling (`apk add`, `curl`, `chmod`, `jq`, `ssh`) to orchestrate infrastructure provisioning. Debugging certificate issues (documented in `debug_certificate.md` at 42KB) required deep Linux TLS knowledge — inspecting certificate chains, understanding trust stores, and troubleshooting TLS handshake failures.

**Key talking points:**
- Ubuntu 20.04 server administration, hostname/network configuration
- SSH key management, file permissions (600/400 patterns)
- Networking: disabling source/dest checks for pod routing, CIDR allocation
- Filesystem: ext4, EBS mount management, persistent storage
- Debugging: TLS certificates, network connectivity, systemd services

---

### 5. Scripting / Programming (Shell, Python, Golang) — 2+ years

The GitLab CI/CD pipeline (`.gitlab-ci.yml`, 17KB) is a substantial piece of shell programming. It contains five pipeline stages with complex orchestration logic: polling loops that wait for LoadBalancer provisioning (60 attempts × 10s intervals), retry logic for k0sctl cluster configuration failures (attempts reset and retry), conditional cleanup stages with different teardown sequences depending on which stage failed, and AWS CLI scripting for Route53 record management (parsing JSON responses with `jq` to extract hosted zone IDs and NLB canonical zone IDs). The Terraform codebase (`main.tf`, `controller.tf`, `worker.tf`) uses HCL with dynamic template generation — the k0s cluster configuration is built as a local using `templatefile()` with interpolated EC2 public IPs, making the infrastructure fully reproducible. Helm chart templates use Go templating (`.Values`, `{{ }}` syntax, `range`, `if` conditionals) for parameterized Kubernetes manifests. The Vault configuration (`values.yml`) includes embedded shell-like HCL blocks for listener configuration, storage backends, and seal configuration. Every cleanup job in the pipeline handles error cases gracefully — DNS record deletion, Helm release cleanup, namespace deletion with verification, and Terraform destroy — all scripted in bash with `allow_failure: true` for resilience.

**Key talking points:**
- Shell: CI/CD pipeline with polling, retry logic, error handling, AWS CLI automation
- HCL/Terraform: infrastructure-as-code, template generation, state management
- Go templating: Helm chart templates with conditionals, ranges, value injection
- jq: JSON parsing for AWS API responses in pipeline scripts
- Error handling: conditional cleanup stages, graceful degradation

---

### 6. AI Tools for Development and Automation

I actively use AI coding assistants (Claude Code, GitHub Copilot) to accelerate infrastructure development and troubleshooting. In this project specifically, I leveraged AI tools to debug complex TLS certificate chains — the `debug_certificate.md` (42KB) and `TLS_CERTIFICATE_ANALYSIS.md` (10KB) documents reflect an AI-assisted diagnostic workflow where I analyzed cert-manager configurations, identified misconfigured ClusterIssuers vs namespace-scoped Issuers, and resolved certificate propagation issues across namespaces. I use AI assistants to generate and validate Terraform configurations, write Helm chart templates, and draft Vault policies — then review and test the output before deploying. For operational tasks, I use AI tools to speed up root cause analysis when troubleshooting production issues: feeding in error logs, cluster state, and configuration files to get faster diagnosis. This is a practical, daily-use skill — not theoretical. I treat AI tools as a force multiplier for infrastructure work: they're especially valuable for writing boilerplate (YAML manifests, HCL blocks), catching configuration mistakes before deployment, and exploring unfamiliar APIs (like Route53 alias record syntax or ELBv2 describe-load-balancers response format).

**Key talking points:**
- Daily use of AI coding assistants for infrastructure code
- AI-assisted debugging: TLS certificates, Kubernetes networking, Terraform plans
- Code generation + human review workflow (not blind copy-paste)
- Accelerated learning curve on new AWS APIs and Kubernetes patterns

---

### 7. Log Management and Analytics (Splunk / ELK Stack)

I deployed a complete centralized logging and monitoring stack in this cluster using the Grafana/Loki/Prometheus ecosystem — the open-source equivalent of the ELK stack. Loki serves the same role as Elasticsearch (log storage and querying) with a label-based indexing approach instead of full-text indexing, configured as a single-binary deployment with 10Gi persistent storage on EBS. Grafana replaces Kibana as the visualization layer, configured with both Loki and Prometheus as data sources, accessible at `/grafana` behind NGINX ingress with TLS. Prometheus handles metrics collection with 30-second scrape intervals, exposed at `/prometheus`. The NGINX ingress controller is configured to emit structured JSON access logs with fields including `remote_addr`, `request_method`, `status`, `request_time`, `upstream_response_time`, `http_user_agent`, and `request_length` — these feed directly into Loki for analysis. The dashboard configuration (`grafana-dashboard.json`) includes visualizations for request rates and can be extended for error rate monitoring, latency percentiles, and pod resource utilization. This stack provides the same capabilities as Splunk or ELK: centralized log aggregation, structured querying, metrics correlation, and visual dashboards — all deployed and managed by me on Kubernetes.

**Key talking points:**
- Loki ≈ Elasticsearch (log storage), Grafana ≈ Kibana (visualization), Prometheus ≈ metrics pipeline
- Structured JSON logging from NGINX ingress controller
- Centralized log aggregation across all cluster services
- Dashboard creation for operational visibility
- Same concepts as ELK/Splunk: ingest → store → query → visualize

---

### 8. 24/7 On-Call Rotation

I designed this platform with on-call operability in mind. Every critical service has health checks: Vault exposes `/v1/sys/health` on a dedicated port (8100) separate from its TLS data port (8200) with specific HTTP status codes for different states (standby=200, sealed=204, uninitialized=204). The NGINX ingress controller has `/healthz` on port 10254 with 10-second polling intervals and 2-attempt healthy/unhealthy thresholds. The monitoring stack (Prometheus + Grafana + Loki) gives an on-call engineer centralized visibility into cluster health, application metrics, and logs without needing to SSH into nodes. The CI/CD pipeline includes five different cleanup jobs — each tailored to the specific failure mode (infrastructure failure, cluster config failure, deploy failure, DNS failure) — so an on-call responder can trigger the appropriate recovery action without understanding the entire pipeline. Vault's HA configuration (3 replicas with Raft) ensures that a single-node failure doesn't cause a secret management outage — the remaining nodes automatically elect a new leader. Pod disruption budgets on the NGINX controller guarantee minimum availability during node maintenance. These are the patterns of someone who builds for operability, not just functionality.

**Key talking points:**
- Health checks on every service with appropriate thresholds
- Monitoring stack for quick incident triage without SSH
- Failure-mode-specific recovery procedures (cleanup jobs)
- HA patterns: Vault Raft, NGINX autoscaling, PDB
- Designed for others to operate, not just the person who built it

---

## Impact Statements (Map to "Your Impact" Section)

### "Come up with innovative ideas to improve performance, scalability and resilience"
I designed the NGINX ingress controller with horizontal pod autoscaling (2–10 replicas, 70% CPU/memory threshold) and pod anti-affinity rules to spread replicas across availability zones. Vault runs as a 3-node Raft cluster for fault tolerance. The entire infrastructure is reproducible from code — Terraform + k0sctl + Helm means I can rebuild the full platform in under 30 minutes via a single CI/CD pipeline run.

### "Implement comprehensive functional and system-test"
The CI/CD pipeline includes verification at every stage: Terraform plan before apply, k0sctl health checks after cluster configuration, kubectl wait for pod readiness (300s timeout), and DNS polling (60 attempts) to confirm Route53 propagation. Vault health endpoints distinguish between sealed, standby, and active states with different HTTP codes.

### "Debug, conduct root cause analysis, diagnose defects"
I documented extensive debugging sessions for TLS certificate issues (42KB debug guide, 10KB analysis). This required tracing failures through multiple layers: cert-manager → ClusterIssuer → ACME challenge → ingress → secret propagation across namespaces. The resolution involved understanding Let's Encrypt HTTP01 challenge routing, namespace-scoped vs cluster-scoped issuers, and Kubernetes secret copying.

### "Database automation and feature enhancement on premise and in Public cloud"
Vault's Raft storage is a distributed database I automated end-to-end: Helm deploys 3 replicas, cert-manager provisions TLS certificates, AWS KMS handles auto-unseal, and retry-join handles automatic cluster formation. Access control policies (`manager.hcl`, `reader.hcl`) define role-based permissions. All of this deploys automatically through the pipeline.

### "Availability and reliability of all Production Databases"
Vault HA (3 replicas, Raft consensus) survives single-node failures with automatic leader election. etcd runs on the control plane for cluster state. Loki and Prometheus use EBS-backed persistent storage so data survives pod restarts. StorageClass uses `WaitForFirstConsumer` to prevent cross-AZ storage/compute mismatches that cause availability issues.

### "Working with other Engineering teams to triage issues"
The platform is documented extensively: 22KB README with step-by-step deployment, 42KB debug guide, 16KB ingress troubleshooting guide, 8.5KB Vault deployment guide, and 8KB ArgoCD setup guide. These documents enable other teams to understand, operate, and troubleshoot the platform independently.

### "System monitoring requirements/thresholds and corrective actions"
Prometheus (30s scrape intervals) + Grafana (dashboards with Loki and Prometheus data sources) + structured JSON NGINX logs provide full observability. Health check thresholds are tuned: 10s intervals, 2 healthy/unhealthy thresholds, 6s timeout. Autoscaling triggers corrective action automatically when load increases.

### "Incident Management / Escalation Management"
Five targeted cleanup jobs in the pipeline handle different failure scenarios: infrastructure failure (Terraform destroy only), cluster config failure (Terraform destroy), deploy failure (Helm uninstall + namespace cleanup + Terraform destroy), DNS failure (full stack cleanup). An on-call responder can trigger the correct recovery without understanding every component.

---

## Nice-to-Haves

### PostgreSQL Experience
While this project uses Vault Raft and etcd rather than PostgreSQL, the database patterns are directly transferable: ACID guarantees, replication, consensus protocols, backup strategies, access control policies. If asked, emphasize willingness to learn PostgreSQL specifics — the distributed database fundamentals (HA, replication, failover) are the hard part, and you already demonstrate those.

### Grafana / Prometheus Monitoring
Directly demonstrated in this project. Prometheus is deployed with 30-second scrape intervals at `ingress-test.click/prometheus`. Grafana is deployed with both Prometheus and Loki as data sources at `ingress-test.click/grafana`. Dashboard JSON is version-controlled (`grafana/grafana-dashboard.json`). This is hands-on experience, not theoretical.

---

## Quick Vocabulary Check

| Term | What It Means in Your Project |
|------|-------------------------------|
| **IaC** | Terraform provisions all AWS resources; k0sctl configures k0s; Helm deploys apps |
| **GitOps** | ArgoCD deployed for declarative, git-driven application delivery |
| **HA** | Vault 3-node Raft cluster, NGINX autoscaling 2-10 replicas |
| **HPA** | Horizontal Pod Autoscaler on NGINX: 70% CPU/memory threshold |
| **PDB** | Pod Disruption Budget: minimum 1 NGINX pod always available |
| **CSI** | Container Storage Interface — EBS CSI driver for dynamic volume provisioning |
| **NLB** | Network Load Balancer — Layer 4, IP-target-type, cross-zone enabled |
| **Raft** | Consensus protocol used by Vault for leader election and log replication |
| **ACME** | Automated Certificate Management — Let's Encrypt HTTP01 challenges |
| **RBAC** | Role-Based Access Control — Vault policies (manager vs reader) |

---

## If They Ask "What Would You Improve?"

1. **Security hardening:** The security group currently allows all traffic from `0.0.0.0/0` — I'd restrict to specific IP ranges and ports
2. **Multi-AZ:** Current nodes are likely in one AZ — I'd spread across 3 AZs for real HA
3. **Alerting:** Prometheus is collecting metrics but no AlertManager rules are configured — I'd add alerts for node pressure, pod crashes, certificate expiry
4. **Backup:** Vault and etcd snapshots should be automated to S3 on a cron schedule
5. **Secrets rotation:** KMS keys and TLS certificates should have automated rotation policies
6. **Cost optimization:** t3.small may be over/under-provisioned — I'd analyze CloudWatch metrics to right-size

These show self-awareness and growth mindset — interviewers love candidates who can critique their own work constructively.
