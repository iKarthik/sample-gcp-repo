# Sample GCP Infrastructure

This is a sample GCP Terraform configuration for testing the Discovery Agent.

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        GCP Project                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                      VPC                             │   │
│  │  ┌─────────────┐                                    │   │
│  │  │   Subnet    │                                    │   │
│  │  │  10.0.0.0/24│                                    │   │
│  │  └─────────────┘                                    │   │
│  │                                                     │   │
│  │  ┌─────────────┐     ┌─────────────────────────┐   │   │
│  │  │    GKE      │     │      Cloud SQL          │   │   │
│  │  │  Cluster    │────▶│     (PostgreSQL)        │   │   │
│  │  │  3 nodes    │     │                         │   │   │
│  │  └─────────────┘     └─────────────────────────┘   │   │
│  │         │                                           │   │
│  │         ▼                                           │   │
│  │  ┌─────────────┐     ┌─────────────────────────┐   │   │
│  │  │  Pub/Sub    │     │    Cloud Storage        │   │   │
│  │  │  - orders   │     │    - assets bucket      │   │   │
│  │  │  - notifs   │     │    - backups bucket     │   │   │
│  │  └─────────────┘     └─────────────────────────┘   │   │
│  │                                                     │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

## Components

| Component | GCP Service | Description |
|-----------|-------------|-------------|
| Networking | VPC, Subnet, Firewall | Private network infrastructure |
| Compute | GKE | Kubernetes cluster for applications |
| Database | Cloud SQL | PostgreSQL 14 database |
| Messaging | Pub/Sub | Event-driven messaging |
| Storage | Cloud Storage | Object storage for assets and backups |

## Files

- `main.tf` - Main Terraform configuration
- `k8s/` - Kubernetes manifests
- `Dockerfile` - Application container build
- `cloudbuild.yaml` - CI/CD pipeline

## Usage

```bash
# Initialize Terraform
terraform init

# Plan changes
terraform plan -var="project_id=your-project"

# Apply changes
terraform apply -var="project_id=your-project"
```
