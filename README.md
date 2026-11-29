# DevSecOps CI/CD Pipeline: 2048 on Amazon EKS

<div align="center">

<img src="./Architecture-diagram.png" alt="DevSecOps architecture diagram" width="900">

**A complete DevSecOps implementation that provisions AWS infrastructure, builds and scans a containerized application, publishes it to Docker Hub, and deploys it to Amazon Elastic Kubernetes Service (Amazon EKS).**

[![AWS](https://img.shields.io/badge/AWS-EKS-FF9900?style=for-the-badge&logo=amazonwebservices&logoColor=white)](https://aws.amazon.com/eks/)
[![Jenkins](https://img.shields.io/badge/Jenkins-CI%2FCD-D33833?style=for-the-badge&logo=jenkins&logoColor=white)](https://www.jenkins.io/)
[![Docker](https://img.shields.io/badge/Docker-Containers-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-EKS-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![Terraform](https://img.shields.io/badge/Terraform-IaC-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)](https://www.terraform.io/)
[![SonarQube](https://img.shields.io/badge/SonarQube-Code_Quality-4E9BCD?style=for-the-badge&logo=sonarqube&logoColor=white)](https://www.sonarsource.com/products/sonarqube/)
[![Trivy](https://img.shields.io/badge/Trivy-Security-1904DA?style=for-the-badge&logo=aquasecurity&logoColor=white)](https://trivy.dev/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](./LICENSE)

</div>

---

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Technology Stack](#technology-stack)
- [CI/CD Workflow](#cicd-workflow)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
- [Pipeline Configuration](#pipeline-configuration)
- [Security Scanning](#security-scanning)
- [Validation](#validation)
- [Screenshots](#screenshots)
- [Troubleshooting](#troubleshooting)
- [Cleanup](#cleanup)
- [Contributing](#contributing)
- [License](#license)
- [Author](#author)

---

## Overview

This project demonstrates an automated DevSecOps delivery workflow for the **2048 web game** on AWS.

It connects infrastructure provisioning, source code analysis, dependency installation, filesystem and image scanning, container delivery, and Kubernetes deployment into a repeatable CI/CD process.

The implementation combines:

- **Jenkins** for pipeline orchestration
- **SonarQube** for static analysis and quality gates
- **Trivy** for filesystem and container vulnerability scanning
- **Docker** and **Docker Hub** for image packaging and delivery
- **Terraform** for AWS and EKS infrastructure
- **Amazon EKS** and **kubectl** for workload orchestration
- **AWS CLI** for authentication and cluster access

> [!NOTE]
> This repository is a deployment guide and evidence archive. It does not contain the application source or Terraform module files. The application is checked out from the [devsecops-2048 repository](https://github.com/devkunaljadhav/devsecops-2048), while infrastructure modules are referenced through the Jenkins Terraform job described in the guide.

---

## Architecture

```mermaid
flowchart LR
    DEV[Developer] -->|Push / Pull Request| GH[GitHub]
    GH -->|Webhook| JK[Jenkins]

    subgraph CI["CI / Security"]
        JK --> SC[Source Checkout]
        SC --> SQ[SonarQube Analysis]
        SQ --> QG{Quality Gate}
        QG --> TF[Trivy Filesystem Scan]
        TF --> DB[Docker Build]
        DB --> IS[Container Image Scan]
    end

    IS --> DH[Docker Hub Registry]
    DH --> EKS[Amazon EKS Cluster]
    EKS --> SVC[Kubernetes LoadBalancer]
    SVC --> USER[End User]

    subgraph AWS["AWS Infrastructure"]
        TERRA[Terraform] --> VPC[VPC / EC2 / IAM]
        TERRA --> CLUSTER[EKS Control Plane]
    end
```

| Layer | Responsibility |
|---|---|
| Source | GitHub application repository |
| CI/CD | Jenkins automation and pipeline stages |
| Code Quality | SonarQube static analysis and quality gate |
| Security | Trivy filesystem and container image scans |
| Registry | Docker Hub image publishing |
| Infrastructure | Terraform-managed AWS resources |
| Runtime | Amazon EKS, Kubernetes, and LoadBalancer |

---

## Technology Stack

| Category | Tools |
|---|---|
| Cloud | AWS EC2, EKS, IAM, VPC, S3 |
| Infrastructure as Code | Terraform |
| CI/CD | Jenkins |
| Source Control | Git and GitHub |
| Code Quality | SonarQube |
| Security | Trivy |
| Containers | Docker and Docker Hub |
| Orchestration | Kubernetes and kubectl |
| Runtime | Ubuntu 24.04 LTS |
| Application | 2048 web game |

---

## CI/CD Workflow

### Infrastructure Pipeline

1. Checkout infrastructure source.
2. Run `terraform init`, `validate`, and `plan`.
3. Apply or destroy resources using a Jenkins `action` parameter.
4. Create the EKS cluster and supporting AWS resources.
5. Update kubeconfig for cluster access.

### Application Pipeline

1. Clean the Jenkins workspace.
2. Checkout the application source.
3. Run SonarQube analysis and wait for the quality gate.
4. Install npm dependencies.
5. Scan the project filesystem with Trivy.
6. Build and tag the Docker image.
7. Push the image to Docker Hub.
8. Scan the published container image.
9. Run the container for validation.
10. Deploy Kubernetes resources to Amazon EKS.

---

## Project Structure

| Path | Purpose |
|---|---|
| [`Architecture-diagram.png`](./Architecture-diagram.png) | DevSecOps architecture diagram |
| [`Deploying 2048 Game - new.txt`](./Deploying%202048%20Game%20-%20new.txt) | Full installation, configuration, pipeline, and deployment guide |
| [`errors.txt`](./errors.txt) | Troubleshooting notes and example Jenkins pipeline |
| [`screenshoots/`](./screenshoots/) | AWS, Jenkins, SonarQube, Docker, Kubernetes, and application evidence |
| [`.gitignore`](./.gitignore) | Excludes local credentials and configuration artifacts |
| [`LICENSE`](./LICENSE) | MIT license |

---

## Prerequisites

- AWS account with permissions for EC2, EKS, IAM, VPC, and S3
- Ubuntu 24.04 LTS EC2 instance
- Java 21 or another Jenkins-supported JDK
- Jenkins 2.x
- Docker Engine and Docker Compose
- Terraform
- AWS CLI
- kubectl
- Node.js and npm
- SonarQube
- Trivy
- Docker Hub account
- GitHub account

Recommended EC2 baseline:

| Resource | Recommended Value |
|---|---|
| Instance | `m7i-flex.large` or equivalent |
| Storage | 50 GB or more |
| Jenkins | Port `8080` restricted to a trusted source |
| SonarQube | Port `9000` restricted to a trusted source |
| SSH | Restricted to an administrator IP |

---

## Getting Started

### 1. Configure AWS CLI

```bash
aws configure
aws sts get-caller-identity
```

Use an IAM role or short-lived credentials whenever possible. Do not store AWS access keys in Jenkins jobs or repositories.

### 2. Update kubeconfig

After EKS is created:

```bash
aws eks update-kubeconfig \
  --name EKS_CLUSTER \
  --region ap-south-1

kubectl get nodes
kubectl get namespaces
```

### 3. Build and publish the application

```bash
docker build -t 2048 .
docker tag 2048 <dockerhub-user>/2048:latest
docker push <dockerhub-user>/2048:latest
```

Replace `<dockerhub-user>` with a Docker Hub username or organization.

### 4. Deploy to Kubernetes

```bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml

kubectl get pods
kubectl get deployments
kubectl get service
kubectl get endpoints
```

Open the external hostname or IP address printed by `kubectl get service`.

---

## Pipeline Configuration

### Required Jenkins Plugins

- Eclipse Temurin installer
- SonarQube Scanner
- NodeJS
- OWASP Dependency-Check
- Docker Pipeline
- Docker Commons
- Docker API
- Docker Build Step
- Kubernetes
- Kubernetes CLI
- Terraform

### Required Jenkins Credentials

| Credential ID | Type | Purpose |
|---|---|---|
| `sonar-token` | Secret text | SonarQube authentication |
| `docker` | Username and password | Docker Hub access token |
| `k8s` | Secret file | EKS kubeconfig |

> [!WARNING]
> Never commit credentials, kubeconfig files, AWS keys, private keys, or access tokens. Store sensitive values in Jenkins Credentials or AWS Secrets Manager.

Detailed setup commands and Jenkinsfile examples are available in [`Deploying 2048 Game - new.txt`](./Deploying%202048%20Game%20-%20new.txt).

---

## Security Scanning

Scan the project filesystem before building:

```bash
trivy fs . --severity HIGH,CRITICAL
```

Scan the container image:

```bash
trivy image --severity HIGH,CRITICAL \
  <dockerhub-user>/2048:latest
```

Recommended controls:

- Use Docker Hub access tokens instead of account passwords.
- Apply least-privilege AWS IAM policies.
- Restrict Jenkins and SonarQube security groups.
- Configure quality-gate and vulnerability thresholds.
- Update Jenkins, plugins, Docker, Kubernetes, and OS packages regularly.
- Rotate any credential that is exposed or committed.
- Remove local kubeconfig and credential files after use.
- Keep Jenkins, SonarQube, and registry endpoints private where possible.

> [!IMPORTANT]
> If sensitive data has been committed to Git history, it must be rotated and removed from repository history. Deleting the latest file is not sufficient.

---

## Validation

- Jenkins is reachable and authentication is enabled.
- SonarQube quality gate is configured.
- Docker Hub credentials are valid.
- Trivy reports are generated in the workspace.
- Docker image publishes successfully.
- EKS nodes report `Ready`.
- Kubernetes pods report `Running`.
- A LoadBalancer external address is assigned.
- The 2048 application opens successfully.

---

## Screenshots

<div align="center">

### Jenkins Application Pipeline

<img src="./screenshoots/Applicatation-Pipeline.png" alt="Jenkins application pipeline" width="900">

### EKS Kubernetes Pipeline

<img src="./screenshoots/k8s-cluster-pipeline.png" alt="EKS Kubernetes pipeline" width="900">

### Docker Hub Images

<img src="./screenshoots/docker-hub-images.png" alt="Docker Hub images" width="900">

### SonarQube Status

<img src="./screenshoots/sonarqube-status.png" alt="SonarQube status" width="900">

### Deployed Application

<img src="./screenshoots/final-applicatation.png" alt="Deployed 2048 application" width="900">

</div>

| EC2 Instances | S3 Buckets | IAM Role |
|---|---|---|
| ![EC2 Instances](./screenshoots/EC2-instances.png) | ![S3 Buckets](./screenshoots/s3-buckets.png) | ![IAM Role](./screenshoots/IAM-Role.png) |

---

## Troubleshooting

### Docker permission denied

```bash
sudo usermod -aG docker jenkins ubuntu
sudo systemctl restart docker
sudo systemctl restart jenkins
docker ps
```

### Jenkins cannot run Docker

```bash
sudo systemctl edit docker.service
```

If required by an older Jenkins plugin, add a Docker API compatibility override:

```ini
[Service]
Environment=DOCKER_MIN_API_VERSION=1.24
```

Then restart:

```bash
sudo systemctl daemon-reload
sudo systemctl restart docker
```

### Kubernetes authentication failure

```bash
aws eks update-kubeconfig \
  --name EKS_CLUSTER \
  --region ap-south-1

kubectl get nodes
kubectl get events --sort-by='.lastTimestamp'
```

### LoadBalancer is not reachable

```bash
kubectl describe service
kubectl describe pods
kubectl get endpoints
kubectl get events --sort-by='.lastTimestamp'
```

Check service type, public subnet tags, security groups, pod readiness, and AWS load balancer events.

---

## Cleanup

Remove Kubernetes resources:

```bash
kubectl delete -f deployment.yaml
kubectl delete -f service.yaml
```

Remove local Docker containers:

```bash
docker rm -f 2048
```

Destroy Terraform infrastructure:

```bash
terraform destroy
```

Finally, delete credentials and unused AWS resources that are no longer required.

---

## Contributing

Contributions are welcome:

1. Fork the repository.
2. Create a focused feature branch.
3. Document your setup or pipeline changes.
4. Commit with a clear message.
5. Open a pull request.

---

## License

This project is licensed under the **MIT License**. See [`LICENSE`](./LICENSE) for details.

---

## Author

<div align="center">

# 👨‍💻 Kunal Jadhav

[![Portfolio](https://img.shields.io/badge/Portfolio-kunalcloud.shop-181717?style=for-the-badge&logo=google-chrome&logoColor=white)](https://kunalcloud.shop/)
[![GitHub](https://img.shields.io/badge/GitHub-devkunaljadhav-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/devkunaljadhav)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Kunal_Jadhav-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/devkunaljadhav)
[![Email](https://img.shields.io/badge/Email-kunaljadhav1625@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:kunaljadhav1625@gmail.com)

</div>
