<div align="center">

# 🚀 DevOps Portfolio — End-to-End CI/CD Pipeline

**GitHub → Jenkins → SonarQube → Docker → Amazon ECR → Deploy**

A static portfolio site that is automatically scanned, built, tested, pushed to Amazon ECR and deployed on every commit — using a declarative Jenkins pipeline.

![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![SonarQube](https://img.shields.io/badge/SonarQube-4E9BCD?style=for-the-badge&logo=sonarqube&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/Amazon_ECR-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

</div>

---

## 📌 Overview

This project demonstrates a production-style CI/CD workflow for a containerised web app:

- **Code quality gate** with SonarQube static analysis
- **Containerisation** using a lightweight, **non-root** Nginx image
- **Automated testing** — Dockerfile linting (Hadolint) and a container smoke test
- **Image registry** — versioned images pushed to **Amazon ECR** (`ap-south-1`)
- **Automated deployment** with a post-deploy health check

## 🏗️ Architecture

```mermaid
flowchart LR
    A[👨‍💻 Developer] -->|git push| B[GitHub Repo]
    B -->|webhook / poll| C[Jenkins]
    C --> D[SonarQube Scan]
    D --> E[Docker Build]
    E --> F[Test<br/>Hadolint + Smoke Test]
    F --> G[Push to Amazon ECR]
    G --> H[Deploy Container<br/>port 80]
    H --> I[🌐 Live Site]
```

## 🔄 Pipeline Stages

| # | Stage | What it does |
|---|-------|--------------|
| 1 | **Checkout** | Pulls the latest code from GitHub |
| 2 | **Verify Files** | Lists workspace contents for traceability |
| 3 | **SonarQube Scan** | Runs `sonar-scanner` for code quality and security analysis |
| 4 | **Build Docker Image** | Builds `devops-portfolio:<BUILD_NUMBER>` |
| 5 | **Test** | Lints the Dockerfile with Hadolint and smoke-tests the running container |
| 6 | **ECR Login** | Authenticates Docker to Amazon ECR using stored Jenkins credentials |
| 7 | **Tag Image** | Tags the image with the ECR repository URI |
| 8 | **Push To ECR** | Pushes the versioned image to Amazon ECR |
| 9 | **Verify Image** | Confirms the image exists in ECR via `aws ecr describe-images` |
| 10 | **Deploy** | Replaces the running container, prunes old images and runs a health check |

## 📁 Project Structure

```
devops-portfolio/
├── Dockerfile                 # Non-root Nginx (alpine) image serving the site on port 8080
├── Jenkinsfile                # Declarative CI/CD pipeline
├── index.html                 # Portfolio web page (3D animated UI)
├── sonar-project.properties   # SonarQube project configuration
└── README.md
```

## 🛠️ Tech Stack

| Category | Tools |
|----------|-------|
| Source control | Git, GitHub |
| CI/CD | Jenkins (declarative pipeline) |
| Code quality | SonarQube, Hadolint |
| Containers | Docker, `nginxinc/nginx-unprivileged:1.27-alpine` |
| Cloud | AWS — Amazon ECR, EC2, IAM |
| Frontend | HTML5, CSS3 (3D transforms), JavaScript |

## ⚙️ Prerequisites

To run this pipeline on your own Jenkins server you need:

- Jenkins with the **Pipeline**, **Docker Pipeline**, **SonarQube Scanner** and **Credentials Binding** plugins
- Docker and the AWS CLI installed on the Jenkins agent
- A SonarQube server configured in Jenkins as `sonarqube`, and a scanner tool named `sonar-scanner`
- Jenkins credentials with ID `aws-creds` (username = AWS access key ID, password = secret access key)
- An Amazon ECR repository named `devops-portfolio`

## ▶️ Run Locally

```bash
git clone https://github.com/RushikeshR29/devops-portfolio.git
cd devops-portfolio

docker build -t devops-portfolio .
docker run -d -p 8080:8080 --name devops-portfolio devops-portfolio
```

Then open **http://localhost:8080** in your browser.

## ✨ Key Highlights

- 🔒 **Security-first container** — runs Nginx as a non-root user on port 8080
- 🏷️ **Immutable versioning** — every image is tagged with the Jenkins build number
- ✅ **Fail-fast testing** — the pipeline stops before pushing if linting or the smoke test fails
- ♻️ **Self-cleaning deploys** — old containers are replaced and dangling images pruned
- 🩺 **Health-checked releases** — deployment only passes once the app responds

## 🚧 Future Enhancements

- [ ] Deploy to Amazon EKS using Kubernetes manifests / Helm
- [ ] Provision infrastructure with Terraform
- [ ] Add Trivy image vulnerability scanning
- [ ] Enforce the SonarQube Quality Gate in the pipeline
- [ ] Slack / email notifications on build status

## 👤 Author

**Rushikesh Raut** — AWS DevOps Engineer · Pune, India

[![GitHub](https://img.shields.io/badge/GitHub-RushikeshR29-181717?style=flat&logo=github)](https://github.com/RushikeshR29)

<div align="center">

⭐ If you found this project useful, consider giving it a star!

</div>
