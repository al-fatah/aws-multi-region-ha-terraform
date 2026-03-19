# Multi-Region Highly Available Cloud Architecture (AWS + Terraform)

## Overview

This project demonstrates a **multi-region highly available cloud architecture on AWS**, built using **Terraform (Infrastructure as Code)**.

The goal is to simulate a **production-grade disaster recovery (DR) and high availability (HA) setup**, where:

- A **primary region** serves live traffic  
- A **failover region** takes over during outages  
- **Route 53 health checks** automatically redirect traffic  

---

## Current Progress

### ✅ Phase 1 — Foundation (Completed)

- Terraform project structure initialized  
- Modular Infrastructure as Code design  
- Primary region networking deployed:
  - VPC
  - Public subnets
  - Private subnets
  - Internet Gateway
  - NAT Gateway
  - Route tables

 Next: Application tier (ALB + Auto Scaling)

---

## Architecture (Target Design)
```
Users  
↓  
Route 53 (Failover Routing)  
↓  
Primary Region (Active)  
├── Application Load Balancer  
├── Auto Scaling Group (EC2)  
└── RDS (Primary)  

Failover Region (Standby)  
├── Application Load Balancer  
├── Standby App Instances  
└── Replicated Database  
```
---

## Tech Stack

- Terraform — Infrastructure as Code  
- AWS VPC — Networking  
- AWS EC2 — Compute (upcoming)  
- AWS ALB — Load balancing (Phase 2)  
- AWS Route 53 — DNS failover (Phase 4)  
- AWS RDS — Database (Phase 4)  

---

## Project Structure
```
.
├── app/
│   └── user-data.sh
├── architecture-diagram/
├── docs/
│   ├── decisions.md
│   └── deployment-guide.md
└── terraform/
    ├── environments/
    │   └── primary/
    │       ├── main.tf
    │       ├── providers.tf
    │       ├── variables.tf
    │       ├── outputs.tf
    │       └── terraform.tfvars.example
    └── modules/
        └── vpc/
            ├── main.tf
            ├── variables.tf
            └── outputs.tf
```
---

## Deployment (Phase 1)

### Prerequisites

- AWS CLI configured
- Terraform ≥ 1.5
- IAM permissions for VPC resources

---

### Deploy Primary Region Networking

cd terraform/environments/primary

terraform init  
terraform fmt -recursive  
terraform validate  
terraform plan  
terraform apply  

---

## Resources Created (Phase 1)

- 1 VPC  
- 2 Public Subnets  
- 2 Private Subnets  
- Internet Gateway  
- NAT Gateway  
- Route Tables & Associations  

---

## Key Design Decisions

### Why modular Terraform?
To enable reuse across:
- primary region
- failover region

### Why public + private subnets?
- Public: ALB, NAT Gateway  
- Private: application servers, database  

### Why NAT Gateway?
Allows private instances to:
- install packages
- access updates without exposing them to the internet

---

## Learning Objectives

This project demonstrates:

- Infrastructure as Code (IaC)
- Modular Terraform design
- Cloud networking fundamentals
- High availability architecture design
- Disaster recovery strategy planning

---

## Roadmap

### Phase 1 — Networking Foundation ✅  
### Phase 2 — Application Tier   
### Phase 3 — Failover Region  
### Phase 4 — Route 53 Failover  
### Phase 5 — Database Layer  
### Phase 6 — Enhancements  

---

## Future Enhancements

- Cross-region database replication  
- Terraform remote backend (S3 + DynamoDB)  
- GitHub Actions CI/CD pipeline  
- CloudWatch dashboards & alerts  
- Chaos engineering  

---

## Author

Alfatah Jalalludin  
