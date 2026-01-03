# AWS DevOps Platform

This project demonstrates a production-style DevOps workflow for deploying and operating a containerized application on AWS using Infrastructure as Code and CI/CD automation.

The goal of this project is to showcase how modern DevOps engineers design, build, deploy, monitor, and maintain cloud-native applications in a reliable and repeatable way.

---

## Architecture Overview

The platform covers the full DevOps lifecycle:

- Source control using Git and GitHub
- Infrastructure provisioning on AWS using Terraform
- Containerization using Docker
- Continuous Integration and Deployment using GitHub Actions
- Application deployment on AWS compute services
- Logging and monitoring for observability
- Operational troubleshooting and documentation

---

## Application

A lightweight Python API is used to simulate a real backend service.

### Endpoints
- `GET /health` – Application health check
- `GET /metrics` – Basic runtime metrics (CPU, memory, uptime)

The application is designed following 12-factor app principles:
- Configuration via environment variables
- Logs written to stdout
- Stateless execution

---

## Technology Stack

- **Cloud**: AWS (EC2, IAM, VPC)
- **Infrastructure as Code**: Terraform
- **Containers**: Docker
- **CI/CD**: GitHub Actions
- **Runtime**: Linux
- **Application**: Python

---

## Project Structure

```text
aws-devops-platform/
├── app/                 # Application source code
├── terraform/           # Infrastructure as Code
├── .github/workflows/   # CI/CD pipelines
├── docs/                # Architecture and operational docs
└── README.md