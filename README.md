# Continuous Delivery Pipeline for Kubernetes Engine using Cloud Build

## Overview

This project implements a **Continuous Integration and Continuous Delivery (CI/CD)** pipeline on **Google Cloud Platform (GCP)** using **Cloud Build**, **Artifact Registry**, **GitHub**, and **Google Kubernetes Engine (GKE)**.

The pipeline automatically builds, tests, and deploys a containerized **Go web application** to both **development** and **production** environments whenever new commits are pushed to the respective Git branches.  
All infrastructure and processes are built entirely with Google Cloud native services.

---

### Infrastructure Setup
- Enabled required Google Cloud APIs:
  - `container.googleapis.com`
  - `cloudbuild.googleapis.com`
  - `artifactregistry.googleapis.com`
  - `cloudresourcemanager.googleapis.com`
  - `iam.googleapis.com`
- Created an **Artifact Registry** repository to store Docker images.
- Provisioned a **GKE Standard Cluster** (`hello-cluster`) with:
  - 2 nodes (autoscaling enabled)
  - Regular release channel
  ![GKE Standard Cluster ](6.png)
- Created two Kubernetes namespaces:
  - `dev` for development deployments  
  - `prod` for production deployments

---

### Application & Repository
- Built a simple **Go web application** serving different colored squares for testing UI updates:
  - `/blue` → v1.0  
  - `/red` → v2.0
- Initialized a GitHub repository with two branches:
  - `dev` → continuous delivery to dev environment  
  - `master` → continuous delivery to production environment

---

### CI/CD Pipeline Configuration
Configured **Cloud Build** to automate the full workflow:

![Config](1.png)

Two triggers were created to deploy to different environments based on the Git branch:

| Trigger                  | Git Branch  | Build Config          | Deployment Target |
|--------------------------|-------------|-----------------------|-------------------|
| `sample-app-dev-deploy`  | `dev`       | `cloudbuild-dev.yaml` | `dev` namespace   |
| `sample-app-prod-deploy` | `master`    | `cloudbuild.yaml`     | `prod` namespace  |

Each build:
1. Builds a Docker image from the Go source code  
2. Pushes the image to **Artifact Registry**  
3. Deploys the new image to the corresponding **GKE namespace** using Kubernetes manifests
   
The Cloud Build dashboard shows the history of successful, automated builds for both triggers.
![alt text](2.png)

---

### Dev Trigger Build Details
Below are the details of a successful build and deployment to the dev environment, triggered by a push to the dev branch.
![Detail](3.png)

The execution details confirm the trigger source and provide timing for each step.
![Detail](4.png)

### Prod Trigger Build Details

Similarly, here are the details of a successful build and deployment to the prod environment, triggered by a push to the master branch.
![Detail](5.png)

---

### Deployment Process
- **Version 1.0:** Deployed and exposed the app using a LoadBalancer service.  
  Verified access via:
  - `http://<dev-ip>:8080/blue`
  - `http://<prod-ip>:8080/blue`
- **Version 2.0:** Updated the app to include a new `/red` endpoint and redeployed.  
  Verified via:
  - `http://<dev-ip>:8080/red`
  - `http://<prod-ip>:8080/red`
    
---

## Key Learnings
- Designed a **multi-environment CI/CD pipeline** using **Cloud Build**  
- Automated Docker image builds and deployments to **GKE**  
- Implemented **Git-based branching for environment separation**  
- Gained hands-on experience with **Cloud-native DevOps workflows**

---

## Tech Stack

| Tool / Service                     | Purpose                                |
|------------------------------------|----------------------------------------|
| **Google Cloud Build**             | CI/CD automation                       |
| **Artifact Registry**              | Docker image storage                   |
| **Google Kubernetes Engine (GKE)** | Container orchestration                |
| **GitHub**                         | Source control and trigger integration |
| **Go (Golang)**                    | Application backend                    |

---

## 🏁 Outcome

A fully automated and version-controlled CI/CD pipeline that builds, tests and deploys a Go application to GKE clusters with environment-specific automation using Cloud Build triggers.  
This setup demonstrates a **complete cloud-native delivery workflow** using only **Google Cloud Platform services**.
