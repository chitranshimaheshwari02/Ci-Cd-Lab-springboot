# Cloud-Native CI/CD Pipeline for Spring Boot Application

A complete end-to-end CI/CD pipeline for automating the build, testing, containerization, publishing, and Kubernetes deployment of a Spring Boot application using **GitHub Actions**, **Docker**, **GitHub Container Registry (GHCR)**, and **Kubernetes**.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Objectives](#objectives)
- [Tech Stack](#tech-stack)
- [Project Architecture](#project-architecture)
- [CI/CD Pipeline Stages](#cicd-pipeline-stages)
- [Project Structure](#project-structure)
- [Application Endpoints](#application-endpoints)
- [Getting Started](#getting-started)
- [Kubernetes Features](#kubernetes-features)
- [Failure Handling and Rollback](#failure-handling-and-rollback)
- [Verification Commands](#verification-commands)
- [Learning Outcomes](#learning-outcomes)
- [Author](#author)
- [Repository](#repository)

---

## Project Overview

This project demonstrates the implementation of a cloud-native CI/CD pipeline that automates the software delivery lifecycle.

The pipeline performs automated unit testing, builds a Docker image, publishes the image to GitHub Container Registry, and deploys the application to a Kubernetes cluster.

It also demonstrates deployment verification, health monitoring, rolling updates, failure handling, and rollback mechanisms.

## Objectives

- Automate application compilation and unit testing.
- Containerize the Spring Boot application using Docker.
- Build and publish immutable Docker images to GHCR.
- Implement CI/CD automation using GitHub Actions.
- Deploy the application using Kubernetes.
- Configure application health checks and resource limits.
- Verify deployments through automated HTTP smoke tests.
- Understand failure handling and Kubernetes rollback.

## Tech Stack

| Technology | Purpose |
|---|---|
| Java | Application development |
| Spring Boot | REST API framework |
| Maven | Build and dependency management |
| JUnit 5 | Automated unit testing |
| MockMvc | REST API testing |
| Docker | Application containerization |
| GitHub Actions | CI/CD automation |
| GitHub Container Registry | Docker image storage |
| Kubernetes | Container orchestration |
| k3d | Lightweight Kubernetes cluster |
| kubectl | Kubernetes management |
| GitHub Codespaces | Cloud development environment |

## Project Architecture

The CI/CD workflow follows this sequence:

```text
Developer
    |
    v
GitHub Repository
    |
    v
GitHub Actions Workflow
    |
    v
Stage 1: Compile & Unit Testing
    |
    v
Stage 2: Docker Build & Publish
    |
    v
GitHub Container Registry
    |
    v
Stage 3: Kubernetes Deployment
    |
    v
Rolling Update & Health Checks
    |
    v
HTTP Smoke Test
    |
    v
Application Successfully Deployed
```

## CI/CD Pipeline Stages

### Stage 1: Compile & JUnit 5 Quality Gate

- Checks out the repository.
- Sets up the Java environment.
- Builds the Spring Boot application using Maven.
- Executes automated unit tests using JUnit 5.
- Prevents further pipeline execution if tests fail.

### Stage 2: Build & Publish Immutable Image

- Builds the application using a multi-stage Dockerfile.
- Generates a short Git commit SHA as the Docker image tag.
- Authenticates with GitHub Container Registry.
- Pushes the Docker image to GHCR.

### Stage 3: Rolling Deployment & Smoke Verification

- Provisions an ephemeral Kubernetes cluster using k3d.
- Applies the Kubernetes deployment manifest.
- Deploys two application replicas.
- Verifies the rollout status.
- Performs an HTTP smoke test to check application availability.

## Project Structure

```text
Ci-Cd-Lab-springboot/
│
├── .devcontainer/
│   └── devcontainer.json
│
├── .github/
│   └── workflows/
│       └── ci-cd.yml
│
├── k8s/
│   └── deployment.yaml
│
├── src/
│   ├── main/
│   │   └── java/
│   └── test/
│       └── java/
│
├── .dockerignore
├── Dockerfile
├── pom.xml
└── README.md
```

## Application Endpoints

| Endpoint | Description |
|---|---|
| `/api/v1/status` | Returns application service status |
| `/healthz` | Application health check endpoint |

Default application port: `8080`

Example API response:

```json
{
  "service": "order-service",
  "version": "1.0.0-local",
  "status": "OPERATIONAL"
}
```

## Getting Started

### Prerequisites

Ensure the following tools are installed or available in your development environment:

- Java
- Maven
- Docker
- Git
- kubectl
- k3d
- GitHub account

### 1. Clone the Repository

```bash
git clone https://github.com/chitranshimaheshwari02/Ci-Cd-Lab-springboot.git
cd Ci-Cd-Lab-springboot
```

### 2. Build and Test the Application

```bash
mvn clean test
```

### 3. Run the Application Locally

```bash
mvn spring-boot:run
```

Verify the API:

```bash
curl http://localhost:8080/api/v1/status
```

### 4. Build the Docker Image

```bash
docker build -t order-service:1.0.0-local .
```

### 5. Run the Docker Container

```bash
docker run -d -p 8080:8080 --name order-service order-service:1.0.0-local
```

Verify the container:

```bash
docker ps
```

### 6. Kubernetes Deployment

Create a local k3d cluster if one is not already available:

```bash
k3d cluster create mycluster -p "8081:30080@server:0"
```

Apply the Kubernetes configuration:

```bash
kubectl apply -f k8s/deployment.yaml
```

Check deployment status:

```bash
kubectl get deployments
kubectl get pods
kubectl get services
```

Verify the application through the mapped NodePort:

```bash
curl http://localhost:8081/api/v1/status
```

> **Note:** For a local deployment, ensure the application image is available to the k3d cluster. The local image may need to be imported using `k3d image import`.

## Kubernetes Features

The Kubernetes deployment configuration includes:

- **Replicas:** Two application instances.
- **Deployment Strategy:** RollingUpdate.
- **Max Unavailable:** Zero, to maintain availability during updates.
- **Readiness Probe:** Checks whether the application is ready to receive traffic.
- **Liveness Probe:** Checks whether the application is healthy.
- **Resource Requests and Limits:** Defines CPU and memory requirements.
- **Service Type:** NodePort.
- **NodePort:** 30080.

## Failure Handling and Rollback

The project demonstrates the importance of automated quality gates and deployment recovery.

If unit tests fail, the pipeline prevents subsequent stages from executing.

Kubernetes supports rollback to a previous deployment revision using:

```bash
kubectl rollout undo deployment/order-service
```

Check rollout history:

```bash
kubectl rollout history deployment/order-service
```

## Verification Commands

```bash
# Check workflow runs
gh run list

# View workflow logs
gh run view --log

# Check Docker images
docker images

# Check Kubernetes pods
kubectl get pods

# Check Kubernetes deployment
kubectl get deployments

# Check rollout status
kubectl rollout status deployment/order-service
```

## Learning Outcomes

Through this project, I gained practical experience in:

- Implementing an automated CI/CD pipeline.
- Writing and executing automated unit tests.
- Containerizing Java applications using Docker.
- Building and publishing images to GHCR.
- Automating workflows using GitHub Actions.
- Deploying applications using Kubernetes.
- Configuring readiness and liveness probes.
- Understanding rolling updates and rollback strategies.
- Monitoring pipeline execution and troubleshooting deployment failures.

## Author

**Chitranshi Maheshwari**

B.Tech – Computer Science Engineering

GitHub: [@chitranshimaheshwari02](https://github.com/chitranshimaheshwari02)

## Repository

[Ci-Cd-Lab-springboot](https://github.com/chitranshimaheshwari02/Ci-Cd-Lab-springboot)

---

*This project was developed as part of a Cloud Computing and Virtualization Technologies laboratory exercise to understand practical CI/CD automation and cloud-native application deployment.*
