# Hi, I'm Brandon Mitchell

**Google Cloud Certified Professional Cloud Architect** | **Associate Cloud Engineer** | **Associate Workspace Administrator** | 

I design and build on Google Cloud. My focus is secure foundations, infrastructure as code, delivery pipelines, observability, data, networking, and security. Each project below was deployed and tested in a real environment and documented step by step, with screenshots, design decisions, a troubleshooting log of the problems I hit, and a teardown script. I also write architecture case studies to practice the design reasoning that architects use, such as requirements, assumptions, trade-offs, and migration planning.

## Certifications

| Certification | Status |
|---|---|
| [Google Cloud Professional Cloud Architect](https://www.credly.com/badges/1f32429b-4640-4104-be64-6938c6eaf013) | **Completed** |
| [Google Cloud Associate Cloud Engineer](https://www.credly.com/badges/ec56e34c-4be4-40b8-a043-6f3463136ab7) | **Completed** |
| [Associate Google Workspace Administrator](https://www.credly.com/badges/6a44df46-f560-40a5-a86b-d76997be8f17/public_url) | **Completed** |

## Hands-on projects

#### 🔒 Private Repositories

To protect my intellectual property, many of my projects are kept in private repositories. If you're a recruiter or hiring manager and would like to review additional work, please connect with me on [LinkedIn](https://www.linkedin.com/in/brandon-mitchell-a4704178/) and send a message. I'm happy to walk you through my projects and grant access where appropriate.

Every project was built and tested in a live environment. Each README includes screenshots, design decisions, and a troubleshooting log showing how I diagnosed and fixed real issues.

| Project | What it shows | Key services |
|---|---|---|
| [gcp-landing-zone-terraform](https://github.com/Zeusthe4/gcp-landing-zone-terraform) | A resource hierarchy, folder-level org policy guardrails, and remote state, all as code | Resource Manager, Org Policy, Terraform, Cloud Storage |
| [gcp-cicd-pipeline](https://github.com/Zeusthe4/gcp-cicd-pipeline) | A least-privilege build and deploy pipeline with no stored keys, plus rollback by traffic shift | Cloud Build, Artifact Registry, Cloud Run, IAM |
| [gcp-observability-sre](https://github.com/Zeusthe4/gcp-observability-sre) | An SLO with an error budget, burn-rate alerts, a dashboard, and a runbook, tested by causing real incidents | Cloud Monitoring, Cloud Logging, Cloud Run |
| [gcp-streaming-data-pipeline](https://github.com/Zeusthe4/gcp-streaming-data-pipeline) | Serverless streaming ingestion with partitioned tables, dead-lettering, and query cost controls | Pub/Sub, BigQuery |
| [gcp-shared-vpc-networking](https://github.com/Zeusthe4/gcp-shared-vpc-networking) | Shared VPC with tiered subnets, private egress, one-way segmentation, and firewall logging, each proven by a test | Shared VPC, Cloud NAT, IAP, VPC firewall |
| [gcp-security-and-compliance](https://github.com/Zeusthe4/gcp-security-compliance) | Customer-managed encryption keys, least-privilege secrets, audit logging, and a VPC Service Controls perimeter | Cloud KMS, Secret Manager, Org Policy, VPC Service Controls |

## Architecture case studies

Design documents with requirements, assumptions, migration plans, security and cost analysis, and a record of each decision and the alternatives I weighed. These are paper designs, not deployments.

| Case study | Scenario |
|---|---|
| [gcp-migration-case-study](https://github.com/<your-username>/gcp-migration-case-study) | Hybrid migration and generative AI design for Altostrat Media, one of the official exam case studies |
| [gcp-regulated-modernization-case-study](https://github.com/Zeusthe4/gcp-regulated-modernization-case-study) | A fictional regional credit union that modernizes around its core banking system, with real-time fraud scoring, AI governance, and an exit plan |

## Google Cloud Skills Boost labs 
#### Public Repositories!

Hands-on challenge labs completed on Google Cloud Skills Boost as part of **Cloud Architecture: Design, Implement, and Manage**.

| Lab | Skills practiced |
|---|---|
| [Deploy a Compute Instance with a Remote Startup Script: Challenge Lab](https://github.com/Zeusthe4/gcpl-compute-remote-startup-script) | Compute Engine, startup scripts, instance metadata, Cloud Storage |
| [Configure Secure RDP using a Windows Bastion Host: Challenge Lab](https://github.com/Zeusthe4/gcpl-secure-rdp-bastion-host) | Windows Server on Compute Engine, bastion host pattern, VPC firewall rules, private networking |
| [Build and Deploy a Docker Image to a Kubernetes Cluster: Challenge Lab](https://github.com/Zeusthe4/gcpl-build-deploy-docker-kubectl) | Docker, container images, GKE, kubectl deployments and services |
| [Scale Out and Update a Containerized Application on a Kubernetes Cluster: Challenge Lab](https://github.com/Zeusthe4/gcpl-scale-and-update-echo-app) | GKE, scaling deployments, rolling updates, kubectl |
| [Infrastructure as Code with Terraform](https://github.com/Zeusthe4/gcpl-terraform-iac) | Terraform configuration, infrastructure as code workflow |
| [Migrate Existing Prometheus Monitoring Workloads to Google Cloud](https://github.com/Zeusthe4/gcpl-prometheus-migration) | Managed Service for Prometheus, self-deployed metrics collection, GKE, Prometheus metrics, Grafana data sources and dashboards |

## How the projects fit together

```mermaid
flowchart LR
  LZ["Landing zone: hierarchy and guardrails"]
  CI["CI/CD pipeline"]
  OB["Observability and SRE"]
  DA["Streaming data pipeline"]
  NW["Shared VPC networking"]
  SE["Security and compliance"]
  CS["Architecture case studies"]

  LZ --> CI
  LZ --> OB
  LZ --> DA
  LZ --> NW
  LZ --> SE
  CI --> OB
  CS -.->|"design reasoning"| LZ
```

## How I approach architecture

- **Least privilege first.** Dedicated service accounts, narrowly scoped roles, and no stored keys.
- **Guardrails as code.** Policies and hierarchy defined in files that can be reviewed, not clicked together.
- **Prove it works.** Alerts are tested by causing incidents, segmentation by blocked connections, and encryption by disabling the key.
- **Design for cost.** Scale-to-zero services, partition expiration, required query filters, and a teardown for everything.
- **Write down the tradeoffs.** Each project explains why one service was chosen over its alternatives, and when I would revisit the decision.
- **Keep an honest record.** Each README lists the real errors I ran into and how I fixed them.

## Skills

**Google Cloud:** Resource Manager, IAM, Org Policy, Compute Engine, Google Kubernetes Engine, Shared VPC, Cloud NAT, Cloud Run, Cloud Build, Artifact Registry, Pub/Sub, BigQuery, Cloud Monitoring, Cloud Logging, Managed Service for Prometheus, Cloud KMS, Secret Manager, VPC Service Controls

**Infrastructure as code:** Terraform

**Containers and Kubernetes:** Docker, Kubernetes (kubectl, deployments, scaling, rolling updates)

**Monitoring and observability:** Cloud Monitoring, Prometheus, Grafana, SLOs and error budgets, alerting, runbooks

**Practices:** CI/CD, SRE, least-privilege IAM, network segmentation, secure remote access with bastion hosts, encryption key management, monitoring migration (managed vs self-managed collection), cost optimization

**Tools:** gcloud, bq, Docker, kubectl, Terraform, Git, Bash, SQL


## Connect

- LinkedIn: [www.linkedin.com/in/brandon-mitchell-a4704178/](https://www.linkedin.com/in/brandon-mitchell-a4704178/)


*Last updated December 2026*
