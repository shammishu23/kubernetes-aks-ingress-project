
<img width="481" height="1061" alt="Untitled Diagram drawio" src="https://github.com/user-attachments/assets/a902e2e5-c6f3-441b-801e-cd19265407c3" />

# Azure AKS Kubernetes Deployment Project

Description:
This project demonstrates deploying a containerized application into Azure Kubernetes Service (AKS) using Docker, Kubernetes, Vagrant, and Azure CLI.

Tools Used:
## Tools & Technologies

- Azure Kubernetes Service (AKS)
- Kubernetes
- Docker
- Docker Compose
- Azure CLI
- Vagrant
- VirtualBox
- Ubuntu VM
- NGINX Demo Application

Project Workflow:
## Workflow

1. Created Ubuntu VM using Vagrant and VirtualBox
2. Installed Docker, kubectl, Docker Compose, and Azure CLI
3. Connected VM to Azure AKS Cluster
4. Created dedicated Kubernetes namespace
5. Deployed application using Deployment YAML
6. Exposed application using Service
7. Configured Ingress with Azure App Routing
8. Verified application deployment

Kubernetes Resources:
## Kubernetes Resources

- Deployment
- Service
- Ingress
- Namespace

Future Improvements:
## Future Improvements

- Add GitHub Actions CI/CD
- Deploy custom Docker image
- Add monitoring with Prometheus and Grafana
- Implement Helm charts
- Configure HTTPS with TLS certificates

## Run Installation Scripts

```bash
chmod +x scripts/*.sh

./scripts/install-docker.sh
./scripts/install-kubectl.sh
./scripts/install-azure-cli.sh
```
