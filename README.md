# 🚀 AWS ECS Fargate CI/CD Pipeline with GitHub Actions

![AWS](https://img.shields.io/badge/AWS-ECS%20%7C%20ECR-orange)
![Docker](https://img.shields.io/badge/Docker-Containerization-blue)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-CI%2FCD-black)
![Trivy](https://img.shields.io/badge/Security-Trivy-red)
![Python](https://img.shields.io/badge/Python-Flask-blue)

## 📌 Project Overview

This project demonstrates the implementation of a CI/CD pipeline for deploying a Python Flask REST API using AWS ECS Fargate, Amazon ECR, Docker, GitHub Actions, and Trivy.

The pipeline automates application testing, Docker image building, security vulnerability scanning, and publishing container images to Amazon ECR.

AWS IAM OpenID Connect (OIDC) is used to establish secure authentication between GitHub Actions and AWS without storing long-lived AWS access keys.

The Flask application is deployed on Amazon ECS using AWS Fargate, a serverless container compute service.

## 🎯 Project Objectives

- Build a Flask REST API using Python.
- Containerize the application using Docker.
- Automate application testing with GitHub Actions.
- Configure secure AWS authentication using IAM OIDC.
- Scan Docker images for vulnerabilities using Trivy.
- Push Docker images to Amazon ECR.
- Deploy the containerized application on Amazon ECS Fargate.
- Monitor application logs using Amazon CloudWatch.

## 🏗️ Project Architecture

```text
              Developer
                  |
                  v
          GitHub Repository
                  |
                  v
          GitHub Actions
                  |
          +-------+-------+
          |               |
          v               v
      Run Tests       AWS OIDC
                          |
                          v
                  AWS IAM Role
                          |
                          v
                   Docker Build
                          |
                          v
                    Trivy Scan
                          |
                          v
                    Amazon ECR
                          |
                          v
                 Amazon ECS Fargate
                          |
                          v
                    Flask API
                          |
                          v
                  Amazon CloudWatch
```

## 🛠️ Technologies & AWS Services Used

| Technology | Purpose |
|---|---|
| Python | Application development |
| Flask | REST API framework |
| Docker | Containerization |
| GitHub | Source code management |
| GitHub Actions | CI/CD automation |
| AWS IAM | Access and permissions management |
| AWS IAM OIDC | Secure GitHub authentication |
| Amazon ECR | Docker image repository |
| Amazon ECS | Container orchestration |
| AWS Fargate | Serverless container hosting |
| Amazon CloudWatch | Application logging |
| Trivy | Container vulnerability scanning |

## 📂 Project Structure

```text
aws-ecs-ecr-cicd-pipeline/
│
├── .github/
│   └── workflows/
│       └── deploy.yml
│
├── app/
│   └── app.py
│
├── tests/
│   └── test_app.py
│
├── Dockerfile
├── .dockerignore
├── requirements.txt
└── README.md
```

## ⚙️ Application Details

The application is developed using Python Flask and provides two REST API endpoints.

### 1. Home Endpoint

**Endpoint:** `GET /`

Returns application information.

Example response:

```json
{
  "message": "Hello from AWS ECS Fargate!",
  "status": "success",
  "project": "GitHub Actions CI/CD Pipeline"
}
```

### 2. Health Check Endpoint

**Endpoint:** `GET /health`

Checks whether the application is healthy.

Example response:

```json
{
  "status": "healthy"
}
```

## 🐳 Docker Implementation

The Flask application is containerized using Docker.

The Dockerfile includes:

- Python 3.12 slim base image.
- Operating system security updates.
- Python dependency installation.
- Application code copying.
- Gunicorn as the production application server.
- Port 5000 for application access.

The container runs the Flask application using Gunicorn.

## 🔄 CI/CD Pipeline Implementation

GitHub Actions is configured to execute the following stages:

### 1. Source Code Checkout

GitHub Actions checks out the latest source code from the repository.

### 2. Python Environment Setup

Sets up Python 3.12 and installs application dependencies.

### 3. Application Testing

Runs automated tests using pytest to validate application functionality.

### 4. AWS Authentication Using OIDC

Configures secure authentication between GitHub Actions and AWS IAM.

No permanent AWS access keys are stored in GitHub repository secrets.

### 5. Amazon ECR Authentication

GitHub Actions authenticates with Amazon ECR to prepare for image publishing.

### 6. Docker Image Build

Builds the Flask application Docker image.

### 7. Trivy Security Scanning

Scans the Docker image for known vulnerabilities.

The pipeline is configured to fail when HIGH or CRITICAL vulnerabilities are detected.

### 8. Push Docker Image to ECR

After a successful security scan, the image is tagged and pushed to the private Amazon ECR repository.

Two tags are published:

- `latest`
- GitHub commit SHA

### 9. ECS Fargate Deployment

The container image was deployed to Amazon ECS Fargate using the registered ECS task definition and service.

The service deployment was verified through ECS deployment events and task status.

## ☁️ AWS Infrastructure Configuration

The following AWS resources were configured:

| AWS Resource | Configuration |
|---|---|
| AWS Region | us-east-1 |
| IAM OIDC Provider | token.actions.githubusercontent.com |
| GitHub Actions IAM Role | GitHubActions-ECS-Deploy-Role |
| ECS Task Execution Role | ecsTaskExecutionRole |
| ECR Repository | aws-ecs-ecr-cicd-pipeline |
| ECS Cluster | aws-ecs-cicd-cluster |
| ECS Task Definition | aws-ecs-cicd-task |
| ECS Service | aws-ecs-cicd-task-service |
| CloudWatch Log Group | /ecs/aws-ecs-cicd-task |
| Container Port | 5000 |

## 🔐 Security Implementation

Security was an important part of this project.

The following practices were implemented:

- AWS IAM OIDC authentication for GitHub Actions.
- Temporary AWS credentials instead of long-lived access keys.
- IAM permissions for AWS resource access.
- Amazon ECR private repository for container images.
- Trivy vulnerability scanning before image publishing.
- ECS security group configuration.
- CloudWatch logging for application monitoring.

## 📊 Deployment Verification

The ECS service successfully reached a steady state.

Deployment verification results:

| Verification | Result |
|---|---|
| GitHub Actions workflow | Successful |
| Python application tests | Successful |
| AWS OIDC authentication | Successful |
| Docker image build | Successful |
| Trivy security scan | Passed |
| ECR image publishing | Successful |
| ECS task startup | Successful |
| ECS running tasks | 1 |
| ECS pending tasks | 0 |
| ECS service deployment | Completed |
| Flask home endpoint | Successful |
| Flask health endpoint | Healthy |

## 🛠️ Challenges Faced & Troubleshooting

During this project, I encountered several real-world issues while building the CI/CD pipeline and deploying the Flask application.

Documenting and resolving these problems helped me understand AWS services and container troubleshooting more deeply.

### 1. GitHub Actions Trivy Version Error

**Problem:**

The initial GitHub Actions workflow failed because the Trivy action version could not be resolved.

**Error:**

`Unable to resolve action aquasecurity/trivy-action@0.28.0`

**Solution:**

Updated the action reference to a valid version:

`aquasecurity/trivy-action@v0.36.0`

After updating the version, the Trivy installation and scanning process executed successfully.

### 2. Trivy Detected HIGH Vulnerabilities

**Problem:**

The initial Docker image scan detected 9 HIGH-severity vulnerabilities in Debian operating system packages.

Affected packages included:

- libc-bin
- libc6
- OpenSSL
- libssl3t64
- libzstd1

**Cause:**

The base image contained operating system packages with known security vulnerabilities.

**Solution:**

Analyzed the Trivy vulnerability report, identified affected packages and their available fixed versions, and updated the Dockerfile to apply operating system package updates.

The subsequent Trivy scan passed successfully.

### 3. ECS Container Startup Failure

**Problem:**

The ECS task stopped with exit code 4.

**Error:**

`Failed to find attribute 'app' in 'app'.`

**Cause:**

Gunicorn could not locate the Flask application because the Python application file was inside the `app/` directory.

**Solution:**

Identified the incorrect application module reference and corrected the Gunicorn command.

Correct command:

`gunicorn --bind 0.0.0.0:5000 app.app:app`

Explanation:

- First `app`: Application directory.
- Second `app`: Python filename (`app.py`).
- Last `app`: Flask application variable.

### 4. ECS Service Deployment Failure

**Problem:**

The ECS service initially failed because its container tasks could not start successfully.

**Cause:**

The Flask application startup configuration was incorrect.

**Solution:**

- Investigated ECS deployment events.
- Checked stopped task details.
- Examined CloudWatch container logs.
- Identified the Gunicorn application loading issue.
- Corrected the application startup command.
- Registered and deployed the corrected application image.

The ECS service subsequently reached a steady state.

### 5. Container Networking Configuration

**Problem:**

The Flask application needed external access for API testing.

**Solution:**

Configured:

- ECS Fargate networking.
- Public subnet selection.
- Public IP assignment.
- Security group inbound rule for TCP port 5000.

Successfully accessed the Flask API using the task's public IP.

## 📚 Key Learnings

Through this hands-on project, I gained practical experience in:

- Building automated CI/CD pipelines using GitHub Actions.
- Configuring AWS IAM OIDC authentication.
- Writing Dockerfiles and containerizing Python applications.
- Building and publishing Docker images to Amazon ECR.
- Deploying containerized applications using ECS Fargate.
- Implementing container vulnerability scanning with Trivy.
- Understanding Gunicorn and Flask application startup.
- Troubleshooting ECS task failures.
- Analyzing CloudWatch container logs.
- Configuring AWS networking and security groups.
- Monitoring ECS service deployment events.

## 🚀 Future Improvements

Some improvements planned for this project:

- Automate ECS service deployments directly through GitHub Actions.
- Add Application Load Balancer for application access.
- Configure HTTPS using AWS Certificate Manager.
- Implement automated rollback strategies.
- Add CloudWatch alarms and deployment notifications.
- Restrict application access using more secure networking rules.

## 👩‍💻 Author

**Neha Nair**

Aspiring DevOps Engineer
