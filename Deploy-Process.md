# Deployment Documentation

## Virtual Machine Configuration on GCP

A virtual machine was provisioned on Google Cloud Platform to serve as the host infrastructure for all microservices. The default VPC network configuration was modified to allow incoming traffic through ports 8000-8007/tcp by creating appropriate firewall rules. Docker was installed on the VM to enable containerized deployments.

<p align="center">
<img width="573" height="716" alt="imagen" src="https://github.com/user-attachments/assets/ec62cd73-db4c-4b0f-b985-8c9ecf7638c0" style="margin:auto;"/>
</p>

## Code Preparation for Deployment

CORS (Cross-Origin Resource Sharing) policies were configured across all microservices to ensure proper endpoint accessibility. This configuration is critical when serving static files, as improper CORS settings can prevent API consumption from client applications.

## Containerization Strategy

Dockerfiles were created in the `deploy` directory for each microservice following a standardized approach:

- Installation of the Microsoft SQL Server ODBC driver to enable database connectivity
- Installation of Python dependencies specified in each service's `requirements.txt` file
- Proper base image selection and multi-stage builds where applicable

This standardization ensures consistency across services and simplifies maintenance.

## Orchestration with Docker Compose

A `docker-compose.yml` file was implemented to orchestrate the deployment of all microservices with their respective configurations. This approach provides several advantages:

- **Simplified deployment**: Single-command deployment and teardown
- **Service discovery**: Automatic networking between containers
- **Scalability**: Foundation for future horizontal scaling using Docker Swarm if needed
- **Environment management**: Centralized configuration through environment variables

## Deployment Process

The deployment workflow consists of the following steps:

```bash
# Navigate to the deployment directory
cd PrevMora/deploy

# Build and start all services in detached mode
docker compose up -d --build
```

After executing these commands, configure the `.env` file in the `deploy` directory with the appropriate environment variables (database credentials, API keys, etc.). Once configured, all services should be operational and accessible through their designated ports.

## Architecture Benefits

This containerized architecture provides:
- **Isolation**: Each service runs in its own container with dedicated resources
- **Portability**: Easy migration between environments (development, staging, production)
- **Reproducibility**: Consistent deployments across different machines
- **Maintainability**: Simplified updates and rollbacks

<img width="1455" height="230" alt="imagen" src="https://github.com/user-attachments/assets/1c804a93-ce9e-4fea-83d4-4e2fabd7a8cb" />
