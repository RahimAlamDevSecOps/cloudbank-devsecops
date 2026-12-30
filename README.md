# CloudBank – End-to-End DevSecOps Project

## Project Overview

CloudBank is an educational cloud-native banking application designed to demonstrate an end-to-end DevSecOps implementation. The project integrates source control, continuous integration, security scanning, automated builds, containerization, infrastructure provisioning, Kubernetes deployment, and monitoring.

The goal is to build and document a complete DevSecOps workflow using industry-relevant tools and AWS cloud services.

## Project Objectives

- Implement source code management using Git and GitHub.
- Automate CI workflows using GitHub Actions.
- Configure Jenkins for build and release orchestration.
- Perform code quality analysis using SonarQube.
- Store build artifacts using JFrog Artifactory.
- Build and publish Docker images to Docker Hub.
- Provision AWS infrastructure using Terraform.
- Automate configuration and deployment tasks using Ansible.
- Deploy the application to Kubernetes using Helm.
- Implement monitoring and alerting using Prometheus, Grafana, AWS CloudWatch, and SNS.

## Technology Stack

| Category | Tools |
|---|---|
| Source Control | Git, GitHub |
| CI | GitHub Actions |
| Build Automation | Jenkins, Maven |
| Testing | JUnit |
| Code Quality | SonarQube |
| Artifact Management | JFrog Artifactory |
| Containerization | Docker, Docker Hub |
| Infrastructure as Code | Terraform |
| Configuration Management | Ansible |
| Cloud Platform | AWS |
| Container Orchestration | Kubernetes, Amazon EKS, Helm |
| Monitoring | Prometheus, Grafana, CloudWatch |
| Alerting | AWS SNS |
| Scripting | Shell, Python |

## Project Architecture

The intended workflow is:

1. Developers maintain application source code in GitHub.
2. GitHub Actions runs initial CI checks and security scans.
3. Jenkins orchestrates the main build and release pipeline.
4. Maven compiles the Java application and executes JUnit tests.
5. SonarQube analyzes code quality.
6. JFrog Artifactory stores build artifacts.
7. Docker packages the application into a container image.
8. Docker Hub stores the container image.
9. Terraform provisions the required AWS infrastructure.
10. Ansible automates configuration and deployment tasks.
11. Helm deploys the application to Kubernetes on Amazon EKS.
12. Prometheus, Grafana, and AWS CloudWatch support monitoring and alerting.

## Repository Structure

```text
cloudbank-devsecops/
├── application/       # Banking application source code
├── ansible/           # Ansible playbooks and configuration
├── docs/              # Step-by-step project documentation
├── helm/              # Helm charts
├── kubernetes/        # Kubernetes manifests
├── screenshots/       # Implementation evidence
├── scripts/           # Automation scripts
├── terraform/         # AWS infrastructure code
├── .gitignore
└── README.md
```

## Project Status

**Status:** Initial repository setup completed.

Implementation, testing, deployment, and documentation will be added progressively as each component is completed.

## Disclaimer

This is an educational portfolio project. It is not intended for processing real banking transactions or storing real financial information.