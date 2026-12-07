# TaskFlow GitOps – Kubernetes Deployment with ArgoCD

![Kubernetes](https://img.shields.io/badge/Kubernetes-Orchestration-326CE5?logo=kubernetes)
![ArgoCD](https://img.shields.io/badge/ArgoCD-GitOps-EF7B4D?logo=argo)
![Docker](https://img.shields.io/badge/Docker-GHCR-2496ED?logo=docker)
![GitHub](https://img.shields.io/badge/GitHub-GitOps_Repository-181717?logo=github)

## Project Overview

This repository contains the Kubernetes deployment configuration for the TaskFlow Flask REST API.

The project implements GitOps principles using ArgoCD to automate application deployment and maintain the desired state of the Kubernetes cluster.

The application source code and CI/CD pipeline are maintained separately in the [TaskFlow API repository](https://github.com/masud427/taskflow-api).

GitHub Actions builds and publishes Docker images to GitHub Container Registry (GHCR), then automatically updates the image tag in this repository using the Git commit SHA.

ArgoCD monitors this repository and automatically synchronizes changes with the Kubernetes cluster.

## Architecture

```mermaid
flowchart TD
    A["TaskFlow API Repository"] --> B["GitHub Actions"]
    B --> C["Build Docker Image"]
    C --> D["GitHub Container Registry"]
    B --> E["Update deployment.yaml"]
    E --> F["TaskFlow GitOps Repository"]
    F --> G["ArgoCD"]
    D --> H["Kubernetes / Minikube"]
    G -->|"Automatic Sync"| H
    H --> I["TaskFlow Application"]
    I --> J["3 Running Replicas"]
```

## Repository Structure

```text
taskflow-gitops/
│
├── k8s/
│   ├── deployment.yaml
│   └── service.yaml
│
├── taskflow-application.yaml
│
└── README.md
```

### Files and Directories

| File | Description |
|---|---|
| `k8s/deployment.yaml` | Defines the TaskFlow application Deployment, container image and replicas |
| `k8s/service.yaml` | Exposes the application inside the Kubernetes cluster |
| `taskflow-application.yaml` | Defines the ArgoCD Application and connects it to this GitOps repository |
| `README.md` | Project documentation |

## Technologies Used

| Technology | Purpose |
|---|---|
| Kubernetes | Container orchestration |
| Minikube | Local Kubernetes cluster |
| ArgoCD | GitOps continuous delivery |
| Docker | Containerization |
| GHCR | Docker image registry |
| GitHub Actions | Automated image publishing and manifest updates |
| YAML | Kubernetes configuration |

## How GitOps Works in This Project

The deployment process follows these steps:

1. Developer pushes application code to the TaskFlow API repository.
2. GitHub Actions runs the CI/CD workflow.
3. A new Docker image is built and published to GHCR.
4. GitHub Actions updates the image tag in `k8s/deployment.yaml` using the Git commit SHA.
5. The updated manifest is pushed to this GitOps repository.
6. ArgoCD detects the change in Git.
7. ArgoCD automatically synchronizes the desired configuration with Kubernetes.
8. Kubernetes pulls the new image and updates the application.

## ArgoCD Configuration

The `taskflow-application.yaml` file defines the ArgoCD Application.

Important configuration:

```yaml
metadata:
  name: taskflow
  namespace: argocd

spec:
  source:
    repoURL: https://github.com/masud427/taskflow-gitops.git
    targetRevision: main
    path: k8s

  destination:
    server: https://kubernetes.default.svc
    namespace: taskflow

  syncPolicy:
    automated:
      selfHeal: true
```

### ArgoCD Features Used

- Automated synchronization
- Self-healing
- Git-based desired state management
- Kubernetes resource monitoring

## Kubernetes Deployment

The TaskFlow application is deployed in the `taskflow` namespace.

| Configuration | Value |
|---|---|
| Application | taskflow |
| Namespace | taskflow |
| Deployment | taskflow |
| Service | taskflow-service |
| Replicas | 3 |
| Container port | 5000 |
| Image registry | GHCR |
| Image tag | Git commit SHA |

The deployment uses a commit SHA as the image tag to identify a specific application version.

## Deployment and Verification

### 1. Start Minikube

```bash
minikube start
```

### 2. Verify Kubernetes

```bash
kubectl get nodes
```

### 3. Check ArgoCD Pods

```bash
kubectl get pods -n argocd
```

### 4. Apply the ArgoCD Application

```bash
kubectl apply -f taskflow-application.yaml
```

### 5. Check Application Status

```bash
kubectl get application taskflow -n argocd
```

Expected status:

- Sync Status: Synced
- Health Status: Healthy

### 6. Check Kubernetes Deployment

```bash
kubectl get deployment -n taskflow
```

### 7. Check Running Pods

```bash
kubectl get pods -n taskflow
```

Expected result: 3 running application replicas.

### 8. Check Kubernetes Service

```bash
kubectl get services -n taskflow
```

## Access the Application

Forward the Kubernetes Service port:

```bash
kubectl port-forward svc/taskflow-service 5000:5000 -n taskflow
```

Test the API:

```bash
curl http://localhost:5000/
```

Expected response:

```json
{
  "message": "Welcome to TaskFlow API - Version 2"
}
```

## GitOps Validation

The project was tested by changing the Flask application and pushing a new commit.

The following results were verified:

- GitHub Actions successfully completed the workflow.
- GHCR received the new Docker image.
- The GitOps Deployment manifest was updated with the new commit SHA.
- ArgoCD detected the Git change.
- ArgoCD synchronized the new configuration.
- Kubernetes deployed the new application image.
- Three application replicas were available.
- The updated API returned the Version 2 welcome message.

## Troubleshooting

| Problem | Solution |
|---|---|
| Kubernetes connection refused | Start Minikube |
| ArgoCD application not syncing | Check ArgoCD application status |
| Image pull failure | Verify GHCR image visibility and image tag |
| Service unavailable | Check Service and Pod status |
| Deployment not updated | Verify the image SHA in GitOps and Kubernetes |

## Future Improvements

- Prometheus and Grafana monitoring
- Kubernetes resource requests and limits
- Liveness and readiness probes
- Kubernetes Secrets and ConfigMaps
- Automated rollback testing
- Cloud Kubernetes deployment

## Related Repository

**TaskFlow Application and CI/CD:**

[https://github.com/masud427/taskflow-api](https://github.com/masud427/taskflow-api)

## Author

**Masud**

GitHub: [@masud427](https://github.com/masud427)


