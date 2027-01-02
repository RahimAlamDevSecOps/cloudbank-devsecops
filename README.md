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

## Troubleshooting and Resolutions

This section documents the setup issues encountered during the CloudBank DevSecOps project and the steps taken to resolve them.

### 1. Maven Installation Using Winget Failed

**Issue:**

While installing Apache Maven using Windows Package Manager, the following command was executed:

```bash
winget install --id Apache.Maven -e
```

**Error:**

```text
No package found matching input criteria.
```

**Root Cause:**

Winget could not locate a package matching the specified package ID.

**Resolution:**

Apache Maven was downloaded manually from the official Apache Maven website and extracted on the Windows machine.

Maven installation directory:

```text
C:\apache-maven-3.10.3-bin\apache-maven-3.10.3
```

The following environment variables were configured:

- `MAVEN_HOME`: `C:\apache-maven-3.10.3-bin\apache-maven-3.10.3`
- `Path`: `%MAVEN_HOME%\bin`

After restarting VS Code, Maven was verified successfully using:

```bash
mvn -version
```

**Result:** Maven 3.10.3 was successfully installed and configured with Java 21.

### 2. Maven Command Not Recognized

**Issue:**

Initially, executing the following command in PowerShell:

```powershell
mvn -version
```

returned:

```text
mvn : The term 'mvn' is not recognized as the name of a cmdlet.
```

**Root Cause:**

Maven was not installed or its `bin` directory was not available through the Windows PATH environment variable.

**Resolution:**

Installed Apache Maven and configured `MAVEN_HOME` and the system `Path` variable as described in Issue 1.

**Result:** The Maven command became available in the VS Code terminal and Git Bash.

### 3. Maven POM XML Parsing Error

**Issue:**

While validating the Maven project using:

```bash
mvn validate
```

Maven returned:

```text
Non-parseable POM
processing instruction can not have PITarget with reserved xml name
```

**Root Cause:**

An extra blank line was present before the XML declaration in `pom.xml`.

XML requires the XML declaration to appear at the beginning of the document.

**Resolution:**

Removed the extra blank line before:

```xml
<?xml version="1.0" encoding="UTF-8"?>
```

Saved the file and executed:

```bash
mvn validate
```

**Result:** Maven successfully validated the project and returned `BUILD SUCCESS`.

### 4. Java and Maven Environment Verification

The development environment was verified using the following commands:

```bash
java -version
javac -version
mvn -version
```

**Verified Environment:**

| Component | Version |
|---|---|
| Operating System | Windows 11 |
| Java JDK | 21.0.12.1 LTS |
| Java Compiler | 21.0.12.1 |
| Apache Maven | 3.10.3 |
| Build Tool | Maven |

### Troubleshooting Approach

For each issue encountered during implementation, the following troubleshooting approach is followed:

1. Identify and capture the error message.
2. Investigate the root cause.
3. Apply the appropriate corrective action.
4. Execute the relevant validation command.
5. Verify that the issue is resolved.
6. Document the error, root cause, resolution, and result.

*Note: This troubleshooting log will be updated as additional components of the CloudBank DevSecOps project are implemented.*