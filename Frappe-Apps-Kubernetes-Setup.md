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
        E[MariaDB Database Server]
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
    Auditor[Auditor/Admin] -- "SSH Access" --> D
    Auditor -- "SSH Access" --> E
    Auditor -- "kubectl" --> Kubernetes-Cluster
```