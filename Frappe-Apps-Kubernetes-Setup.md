# ERPNext Kubernetes Cluster Documentation

## 1. Executive Summary
This document provides a comprehensive overview of the ERPNext application's deployment architecture on a Kubernetes cluster. The setup is designed for high availability, scalability, and security, with a strong emphasis on controlled access, data integrity, and automated disaster recovery.

The core services, including the **NFS Server** and **Database Server**, are isolated within a private network and are not directly exposed to the internet. Access is strictly managed via a VPN/SSH and private keys. The Kubernetes cluster leverages a cloud-provider-managed **LoadBalancer** for secure, public-facing access, while internal services are secured using **TLS certificates** managed by `cert-manager`.

All application configuration is managed via a **GitOps workflow**, providing a full audit trail of all changes. Backups are performed daily using a dedicated cron job and are pushed to secure, off-site **S3-compatible object storage** using Restic.

## 2. Architecture Diagram
The following diagram illustrates the key components and their interactions within the ERPNext Kubernetes deployment.

```mermaid
graph TD
    subgraph External
        A[External Client]
    end

    subgraph VPC / Private Network
        subgraph Kubernetes Cluster
            direction LR
            I[Ingress Controller Traefik]
            B[ERPNext Frappe Bench]
            C[Custom Worker Deployment]
            K[Kube-Prometheus-Stack]
            N[NFS-Subdir Provisioner]
        end

        D[NFS Server]
        E[Database Server]
    end

    F[S3-Compatible Object Storage]

    subgraph GitOps
        G[GitOps Repository]
        H[ArgoCD]
    end

    A -- "Public access via HTTP/S" --> L(LoadBalancer)
    L -- "Routes to Ingress Controller" --> I
    I -- "TLS Termination" --> B
    B -- "Reads/Writes" --> N
    N -- "RWX Storage" --> D
    B -- "Database Connections" --> E
    C -- "Database Connections" --> E
    B -- "Connects to " --> C
    B -- "Backup CronJob (Restic)" --> F
    H -- "Syncs YAML manifests" --> Kubernetes-Cluster
    G -- "Push changes" --> H
    Auditor[Admin/DevOps] -- "SSH Access" --> D
    Auditor -- "SSH Access" --> E
    Auditor -- "kubectl" --> Kubernetes-Cluster
```

## 3. Core Component Breakdown

### 3.1. Infrastructure and Network
* **NFS & Database Servers:** These mission-critical services are hosted in a secure, private network segment. They are accessible only from within the Kubernetes cluster nodes or via SSH from specific authorized management IPs. This air-gapped approach ensures data-sensitive systems are never exposed to the public internet.
* **Managed Kubernetes Cluster:** The environment utilizes a managed control plane (such as EKS, GKE, or AKS) to ensure high availability of the orchestration layer.
    * **LoadBalancer:** A cloud-native LoadBalancer serves as the single, hardened entry point for all external traffic.
    * **Ingress Controller (Traefik):** Acts as the internal traffic cop, handling routing rules and providing TLS termination.

### 3.2. Application and Data Management
* **Helm Charts:** Deployment is standardized using Helm, allowing for environment-specific configuration (staging vs. production) while maintaining a consistent base template.
* **Custom Worker Deployment:** ERPNext background jobs (Long Jobs, Short Jobs, and Scheduled Jobs) are decoupled into dedicated worker pods. This allows for independent scaling based on queue depth without impacting web-server performance.
* **CI/CD and Container Registry:**
    * **Build Pipeline:** Automated CI/CD pipelines trigger on every push to the build repository, generating production-ready images.
    * **Private Container Registry:** All custom-built images (e.g., `erpnext-worker`, `erpnext-nginx`) are pushed to a secure, private container registry (such as Harbor, GitHub Packages, or AWS ECR).
    * **Image Pull Secrets:** The Kubernetes cluster is configured with `imagePullSecrets` to securely authenticate with the registry, ensuring that only authorized nodes can pull the application images.
    * *Template Repository:* `https://github.com/your-org/erpnext-builds`
* **NFS-Subdir-External-Provisioner:** Crucial for ERPNext’s multi-tenant architecture, this provisioner allows for **ReadWriteMany (RWX)** storage. This ensures that site-specific assets, such as user-uploaded files and generated PDFs, are accessible across all running pods in the cluster.
* **Cert-Manager:** Automatically manages the issuance and renewal of SSL/TLS certificates. By using the `dns01` challenge with providers like Cloudflare or AWS Route53, it can secure the cluster without exposing internal validation endpoints.

## 4. Security and Access Controls
* **Server-Level Access:**
    * **Authentication:** Password-based SSH is strictly disabled; only authorized SSH keys are permitted.
    * **Network Security:** Infrastructure is protected by Security Groups/Firewalls that implement a "deny-all" default policy.
* **Kubernetes RBAC:** Access to the cluster is controlled via Role-Based Access Control (RBAC), ensuring that only authorized CI/CD runners or senior DevOps engineers can modify production workloads.
* **GitOps Security:**
    * *Repository:* `https://github.com/your-org/erpnext-gitops`
    * **Secret Management:** To avoid "leaked credentials" in Git history, sensitive values (API keys, DB passwords, Registry credentials) are encrypted using tools like **Sealed Secrets**, **SOPS**, or integrated with an **External Secrets Operator**.

## 5. Backup and Disaster Recovery
* **Automated Scheduling:** A Kubernetes `CronJob` executes daily backups using the native Frappe backup utility to ensure database consistency.
* **Off-Site Data Protection:**
    * **Tooling:** **Restic** is integrated to handle the transport of backup files.
    * **Security:** All backups are encrypted client-side before being pushed to an S3-compatible bucket.
    * **Efficiency:** Restic’s deduplication ensures that only changed data blocks are uploaded, significantly reducing storage costs and backup windows.

## 6. Monitoring and Observability
* **Kube-Prometheus-Stack:** A full-stack monitoring solution is deployed to provide real-time insights.
    * **Prometheus:** Collects time-series metrics from the nodes, pods, and the MariaDB server.
    * **Grafana:** Visualizes cluster health, identifying bottlenecks in CPU/Memory or spikes in request latency.
    * **Alertmanager:** Configured to notify the operations team via Slack or PagerDuty if critical services (like the database or ingress) become unreachable.