# ☁️ Cloud Platform Engineering Lab

Platform engineering portfolio covering Terraform infrastructure as code, landing zones, shared services, Kubernetes, governance and observability across AWS, Azure and Google Cloud. These are production-inspired labs; inspect each project for implementation, test and deployment scope.

**Explore related projects:** [AWS VPC Terraform lab](05-aws-vpc-terraform-lab/README.md) · [Multi-cloud DevOps projects](https://github.com/JamieChristian22/multi-cloud-devops-engineering-projects).

[Recruiter quick-start guide](https://github.com/JamieChristian22/JamieChristian22/blob/main/RECRUITER_START_HERE.md) · [Portfolio website](https://jamiechristian22.github.io/)


<div align="center">

# Enterprise Cloud Platform Engineering Portfolio

**Production-inspired Platform Engineering Projects built across AWS, Azure, Google Cloud, Kubernetes, Terraform, and Enterprise Automation**

![Terraform](https://img.shields.io/badge/Terraform-IaC-623CE4?style=for-the-badge\&logo=terraform)
![AWS](https://img.shields.io/badge/AWS-Cloud-FF9900?style=for-the-badge\&logo=amazonaws)
![Azure](https://img.shields.io/badge/Azure-Cloud-0078D4?style=for-the-badge\&logo=microsoftazure)
![Google Cloud](https://img.shields.io/badge/GCP-Cloud-4285F4?style=for-the-badge\&logo=googlecloud)
![Kubernetes](https://img.shields.io/badge/Kubernetes-Orchestration-326CE5?style=for-the-badge\&logo=kubernetes)
![Docker](https://img.shields.io/badge/Docker-Containers-2496ED?style=for-the-badge\&logo=docker)
![GitHub Actions](https://img.shields.io/badge/GitHub-Actions-2088FF?style=for-the-badge\&logo=githubactions)
![License](https://img.shields.io/badge/License-MIT-success?style=for-the-badge)

</div>

**💜 Support the work:** [Sponsor my public cloud-platform labs and documentation](https://github.com/sponsors/JamieChristian22). Support helps fund ongoing maintenance, examples, and clearer learning materials. The public MIT-licensed project remains accessible without sponsoring.

---

# 📖 Overview

This repository demonstrates the design, deployment, automation, governance, and operation of enterprise cloud platforms using modern Platform Engineering practices.

The projects simulate real-world enterprise environments and emphasize:

* Enterprise Landing Zones
* Multi-Account Governance
* Shared Platform Services
* Enterprise Observability
* Infrastructure as Code
* Kubernetes Platform Engineering
* Cloud Security
* Automation
* Governance
* Monitoring
* Cost Optimization
* Identity & Access Management
* Operational Excellence

The goal of this repository is to demonstrate foundational and developing cloud engineering skills relevant to Platform Engineers, Cloud Engineers, Infrastructure Engineers, and DevOps Engineers.

---

# 🚀 Technologies

## Cloud Providers

* AWS
* Microsoft Azure
* Google Cloud Platform

## Infrastructure as Code

* Terraform
* Kubernetes
* YAML

## Containers

* Docker
* Kubernetes

## CI/CD

* GitHub Actions

## Monitoring

* Prometheus
* Grafana
* CloudWatch
* Azure Monitor
* Google Cloud Monitoring

## Networking

* VPC
* VNets
* Firewall Rules
* Security Groups
* Private Networking
* Load Balancers

## Security

* IAM
* RBAC
* Network Policies
* Secrets Management
* Resource Quotas
* Least Privilege Access

---

# 📂 Repository Structure

```text
cloud-platform-engineering-lab/

├── 01-enterprise-landing-zone
├── 02-multi-account-governance-platform
├── 03-shared-services-platform
├── 04-enterprise-observability-platform
├── 05-aws-vpc-terraform-lab
├── docs
```

---

# 📦 Projects

## 01 — Enterprise Landing Zone

### Focus

* Enterprise Cloud Foundation
* Identity
* Networking
* Logging
* Security Baseline
* Terraform
* Kubernetes Foundation

Key Topics

* IAM
* VPC Architecture
* Logging
* Monitoring
* Cost Controls
* Security Controls
* Enterprise Networking

---

## 02 — Multi-Account Governance Platform

### Focus

* Organization Structure
* Landing Zones
* SCP Strategy
* IAM Governance
* Resource Policies
* Compliance
* Budget Controls

Key Topics

* Governance
* Compliance
* Organizational Units
* Least Privilege
* Guardrails

---

## 03 — Shared Services Platform

### Focus

* Shared Networking
* DNS
* Bastion Services
* CI/CD
* Secrets
* Artifact Storage
* Kubernetes Shared Services

Key Topics

* Shared Infrastructure
* Platform Services
* Networking
* Automation

---

## 04 — Enterprise Observability Platform

### Focus

* Monitoring
* Logging
* Metrics
* Alerting
* Dashboards
* Kubernetes Observability

Key Topics

* Prometheus
* Grafana
* Fluent Bit
* Alertmanager
* Dashboards
* Platform Monitoring

---

## 05 — AWS VPC Terraform Lab

Start with the [isolated AWS VPC lab](05-aws-vpc-terraform-lab/README.md) for a reviewable two-AZ network design, mocked Terraform tests, security policy checks and offline Flow Logs analysis. This lab does not provision compute or a Kubernetes cluster; local validation does not require AWS credentials.

---

# ☸ Kubernetes

The platform projects include Kubernetes examples demonstrating enterprise platform operations; coverage varies by project.

Examples include:

* Namespaces
* Deployments
* Services
* Ingress
* ConfigMaps
* Secrets Templates
* RBAC
* Network Policies
* Resource Quotas
* LimitRanges
* Horizontal Pod Autoscalers
* Pod Disruption Budgets
* Kustomize
* Helm

---

# 🏗 Architecture Principles

* High Availability
* Scalability
* Security by Default
* Infrastructure as Code
* Automation First
* Least Privilege
* Observability
* Standardization
* Cost Optimization

---

## Security and Evidence Integrity

This repository includes live-console lab documentation alongside simulation-oriented architecture and runbooks. **No screenshots should disclose real secrets, account identifiers, or session details.**

- [Public security review and screenshot guidance](PUBLIC_SECURITY_REVIEW.md)
- [Secrets-handling standard](03-shared-services-platform/security/secrets-handling.md)
- [Automated text-pattern and screenshot filename scan](.github/workflows/security-hygiene.yml)

The previously published Secrets Manager secret-value screenshot has been withdrawn from the current branch and replaced by a [privacy-safe illustration](03-shared-services-platform/screenshots/17-secret-value-redacted.svg). The illustration is not a live-console capture. Previous Git commits may still contain older artifacts, so this should **not** be considered full historical erasure. The security scan does not inspect image pixels or cloud account configuration.

---

# 📸 Evidence

Evidence varies by project: historical console captures, architecture diagrams, source-level checks and simulated exercises do not establish that the current revision has been deployed or validated in a live cloud. Check the project-specific evidence and the commit associated with each CI run before drawing conclusions.

Typical evidence includes:

* Terraform Apply
* Cloud Console
* Kubernetes Resources
* Dashboards
* Monitoring
* Security Validation
* Architecture Diagrams
* Network Configuration
* Logging
* Alerts

---

# 🧪 Validation

The source-level Terraform checks in GitHub Actions are **deployment-free**. See the [five-root legacy Terraform validation and Checkov security baseline](docs/legacy-terraform-root-validation.md) and the [isolated, more strictly tested AWS VPC Terraform lab](05-aws-vpc-terraform-lab/README.md).

Each Terraform root is validated independently. For example, inside a chosen root:

```bash
terraform fmt -check -diff
terraform init -backend=false -input=false
terraform validate
```

The legacy roots use a five-root CI matrix and an advisory Checkov report. An advisory security scan can finish successfully even when misconfigurations remain; consult the report before any AWS deployment. The project 05 lab has separate mocked Terraform tests and stricter security gates.

**Never run `terraform apply` or `terraform destroy` from these examples without separate, explicit cost, IAM, scope and cleanup approval.** No AWS infrastructure was deployed as part of these validation upgrades.

```bash
kubectl get pods

kubectl get svc

kubectl get ingress

kubectl get networkpolicy
```

---

# 🎯 Skills Demonstrated

* Platform Engineering
* Cloud Engineering
* Infrastructure as Code
* Kubernetes
* Enterprise Networking
* Identity & Access Management
* Monitoring
* Logging
* Automation
* DevOps
* Cloud Governance
* Enterprise Architecture
* Security Engineering
* Cloud Operations

---

# 📚 Learning Objectives

This repository demonstrates practical experience with:

* Enterprise Platform Design
* Landing Zones
* Multi-Cloud Architecture
* Kubernetes Operations
* Infrastructure Automation
* Governance
* Compliance
* Observability
* Operational Excellence
* Production Documentation

---

# 🤝 Contributing

Contributions, suggestions, and improvements are welcome.

Please review:

* CONTRIBUTING.md
* CODE_OF_CONDUCT.md
* SECURITY.md

---

# 📄 License

This project is licensed under the MIT License.

---

<div align="center">

**Built to demonstrate enterprise-level Platform Engineering, Cloud Infrastructure, Kubernetes, and Infrastructure as Code expertise.**

⭐ If you find this repository useful, consider giving it a star.

</div>

## License and third-party materials

See [LICENSE](LICENSE) for the repository license. Third-party code, datasets, images, and other assets retain their respective terms.

## Reviewer guide and asset provenance

Use [REVIEWER_GUIDE.md](REVIEWER_GUIDE.md) to navigate tracked evidence and review sample dataset/media source and reuse rights. Listings are not proof of ownership or license clearance.
