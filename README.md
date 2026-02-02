# AWS DevOps Capstone

Production-grade AWS EKS microservices deployment with Terraform IaC, GitOps CI/CD, and comprehensive observability stack.

## Project Overview

Modernizing a monolithic e-commerce application to a cloud-native microservices architecture on AWS, demonstrating:

- **Infrastructure as Code** - Terraform modules for VPC, EKS, and AWS data services
- **Container Orchestration** - Kubernetes on EKS with Helm package management
- **GitOps CI/CD** - GitHub Actions + ArgoCD for automated deployments
- **Cost Optimization** - Karpenter with Spot instances (70% cost reduction)
- **Observability** - OpenTelemetry, AWS X-Ray, CloudWatch, Prometheus, Grafana

## Architecture

*Coming soon: Architecture diagram*

## Tech Stack

| Category | Technologies |
|----------|-------------|
| Cloud | AWS (EKS, RDS, ElastiCache, DynamoDB, SQS, Route53) |
| IaC | Terraform |
| Containers | Docker, ECR |
| Orchestration | Kubernetes, Helm |
| CI/CD | GitHub Actions, ArgoCD |
| Observability | OpenTelemetry, X-Ray, CloudWatch, Prometheus, Grafana |
| Languages | Java Spring Boot, Node.js, Go |

## Progress

- [ ] Docker fundamentals
- [ ] Terraform VPC and EKS
- [ ] Kubernetes core concepts
- [ ] Secrets management
- [ ] Persistent storage
- [ ] Ingress and load balancing
- [ ] Helm deployments
- [ ] Microservices with AWS data plane
- [ ] Autoscaling (Karpenter + HPA)
- [ ] Observability stack
- [ ] CI/CD pipeline

## Documentation

Detailed notes and learnings in [`/docs`](./docs) *(coming soon)*

## License

MIT
