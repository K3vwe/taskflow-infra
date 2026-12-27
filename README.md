
# TaskFlow — Infrastructure

The infrastructure and deployment layer for the TaskFlow application, designed to provide consistent, reproducible, and maintainable environments across local development and cloud production.

This repository is responsible for container orchestration, networking, environment configuration, infrastructure provisioning, continuous delivery, security, and operational monitoring.

The project uses Docker Compose for local orchestration, with Amazon ECS and AWS Fargate as the target cloud deployment platform.

---

## 🧠 Architecture Overview

TaskFlow follows a multi-repository architecture that separates application development from infrastructure management.

| Repository | Responsibility |
|---|---|
| [taskflow-web](https://github.com/K3vwe/taskflow-web) | Frontend application built with Next.js |
| [taskflow-api](https://github.com/K3vwe/taskflow-api) | Backend API built with FastAPI |
| [taskflow-infra](https://github.com/K3vwe/taskflow-infra) | Infrastructure, orchestration, and deployment |

This structure supports:

- Separation of concerns.
- Independent application development and deployment.
- Reproducible infrastructure.
- Environment isolation.
- Independent application scaling.
- Centralized infrastructure management.

---

## 🛠️ Technology Stack

| Category | Technology |
|---|---|
| Containerization | Docker |
| Local Orchestration | Docker Compose |
| Cloud Provider | AWS |
| Cloud Orchestration | Amazon ECS, AWS Fargate |
| Container Registry | Amazon ECR |
| Managed Database | Amazon RDS for PostgreSQL |
| Networking | Amazon VPC |
| Load Balancing | Application Load Balancer |
| Infrastructure as Code | Terraform |
| CI/CD | GitHub Actions |
| Monitoring and Logging | Amazon CloudWatch |
| Secrets Management | AWS Secrets Manager |
| Access Management | AWS IAM |
| DNS | Amazon Route 53 |
| TLS Certificates | AWS Certificate Manager |

The AWS technologies represent the target production infrastructure and are implemented progressively throughout the project.

---

## 🐳 Local Infrastructure

The local application environment consists of three containerized services managed through Docker Compose.

                 Client (Web Browser)
                          │
              ┌───────────┴───────────┐
              ▼                       ▼
    Frontend (Next.js)       Backend (FastAPI)
         Port 3000                Port 8000
                                      │
                                      ▼
                             PostgreSQL Database
                                  Port 5432
                                      │
                                      ▼
                               Persistent Volume


Docker Compose manages:

- Application container builds.
- Service configuration.
- Internal networking.
- Container lifecycle.
- Persistent storage.
- Development bind mounts.
- Environment-specific configurations.

### Services

| Service | Internal Port | Local Access |
|---|---:|---|
| Frontend | 3000 | http://localhost:3000 |
| Backend | 8000 | http://localhost:8000 |
| PostgreSQL | 5432 | Internal Docker network |

---

## 📁 Repository Setup

All three repositories must exist within the same parent directory.

workspace/
├── frontend/       # taskflow-web
├── backend/        # taskflow-api
└── infra/          # taskflow-infra
    ├── docker/
    │   ├── docker-compose.dev.yml
    │   └── docker-compose.prod.yml
    ├── .env.example
    └── README.md

Docker Compose uses relative build contexts and volume paths to reference the frontend and backend repositories.

### Clone the Repositories

```bash
mkdir workspace
cd workspace

git clone https://github.com/K3vwe/taskflow-web.git frontend
git clone https://github.com/K3vwe/taskflow-api.git backend
git clone https://github.com/K3vwe/taskflow-infra.git infra

cd infra
```

---

## ⚙️ Environment Configuration

Create a local `.env` file using the provided example configuration.

```bash
cp .env.example .env
```

Example development configuration:

```env
POSTGRES_DB=todos
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres
POSTGRES_PORT=5432
POSTGRES_SERVER=db

DATABASE_URL=postgresql://postgres:postgres@db:5432/todos
SECRET_KEY=replace-with-a-secure-generated-key

NEXT_PUBLIC_API_URL=http://localhost:8000
BACKEND_CORS_ORIGINS=http://localhost:3000

NODE_ENV=development
ENVIRONMENT=development
```

### Configuration Requirements

- Required environment variables must be validated during application startup.
- Docker service names are used for internal service discovery.
- Public frontend environment variables must not contain secrets.
- Development credentials must not be reused in production.
- Environment files containing sensitive information must not be committed.
- Production credentials are intended to be managed through AWS Secrets Manager.

The environment configuration must remain consistent with the frontend and backend application requirements.

---

## 🚀 Getting Started

### Prerequisites

- Git
- Docker
- Docker Compose
- Available local ports 3000 and 8000

### Development Environment

From the `infra/` directory, build and start the application:

```bash
docker compose --env-file .env \
  -f docker/docker-compose.dev.yml up --build
```

The development environment supports hot reloading through source code bind mounts.

### Production-Like Environment

Build and start the optimized application containers:

```bash
docker compose --env-file .env \
  -f docker/docker-compose.prod.yml up --build -d
```

Production-like containers are intended to run optimized application builds without source code bind mounts.

Production-specific environment values must be configured before using this environment.

### Development vs Production

| Feature | Development | Production-Like |
|---|---|---|
| Source code bind mounts | Enabled | Disabled |
| Hot reloading | Enabled | Disabled |
| Application builds | Development | Optimized |
| Configuration | Development-specific | Production-specific |
| Persistent database storage | Enabled | Enabled |
| Application containers | Mutable development environment | Immutable build artifacts |

The local production-like environment is used to validate container behavior before deploying to AWS.

---

## 🔌 Networking

Docker Compose provides an internal network that allows services to communicate using service names.

### Internal Communication

| Source | Destination | Address |
|---|---|---|
| Frontend container | Backend container | `http://backend:8000` |
| Backend container | PostgreSQL | `db:5432` |

### External Communication

| Client | Address |
|---|---|
| Browser to frontend | `http://localhost:3000` |
| Browser to backend | `http://localhost:8000` |

Docker service names are resolved within the container network. Browser-side requests must use an externally accessible API address rather than internal container hostnames.

PostgreSQL should remain accessible only to authorized services within the application environment unless external access is explicitly required.

---

## 💾 Persistent Storage

Development uses bind mounts to support rapid application iteration and named volumes for persistent data.

### Development Storage

- Frontend source code bind mounts.
- Backend source code bind mounts.
- Isolated frontend dependency storage.
- Persistent PostgreSQL data volume.

### Production Storage

Production application containers do not rely on source code bind mounts.

Persistent application data is stored separately from application containers. PostgreSQL uses persistent storage in the local environment, while Amazon RDS provides managed database storage in the target AWS environment.

Database backups and recovery procedures form part of the production infrastructure strategy.

---

## ☁️ Target AWS Architecture

The cloud infrastructure is designed around containerized application services running on Amazon ECS with AWS Fargate.

Internet
    │
    ▼
Amazon Route 53
    │
    ▼
Application Load Balancer (HTTPS / ACM)
    │
    ├────────────────────────┐
    ▼                        ▼
ECS Fargate              ECS Fargate
Frontend Service         Backend Service
                              │
                              ▼
                         Amazon RDS
                         PostgreSQL

### Networking Architecture

The application infrastructure is intended to operate within an Amazon VPC across multiple availability zones.

- Public subnets for the internet-facing Application Load Balancer.
- Private application subnets for ECS services.
- Private database subnets for Amazon RDS.
- Security groups controlling communication between infrastructure components.
- Controlled outbound connectivity for required AWS services and external dependencies.

### Supporting Services

| AWS Service | Responsibility |
|---|---|
| Amazon ECR | Container image storage and versioning |
| AWS IAM | Service permissions and access control |
| AWS Secrets Manager | Application credentials and secrets |
| Amazon CloudWatch | Centralized logging, metrics, and alarms |
| Route 53 | DNS management |
| AWS Certificate Manager | TLS certificates |

The architecture emphasizes network isolation, independent scaling, controlled access, and reliable application deployment.

---

## 🧱 Infrastructure as Code

AWS infrastructure is intended to be provisioned and managed using Terraform.

The infrastructure scope includes:

- VPCs, subnets, and route tables.
- Network connectivity and security groups.
- Amazon ECR repositories.
- ECS clusters, task definitions, and services.
- Application Load Balancers and target groups.
- Amazon RDS databases.
- IAM roles and policies.
- Secrets management resources.
- CloudWatch log groups and alarms.
- DNS records and TLS certificates.

Infrastructure management follows version-controlled provisioning, reviewed infrastructure changes, and secure Terraform state management.

Manual infrastructure changes are avoided where practical to reduce configuration drift.

Persistent data is protected through appropriate backup and recovery strategies rather than relying solely on infrastructure recreation.

---

## 🚀 CI/CD Pipeline

GitHub Actions is the intended platform for continuous integration and continuous deployment.

### Continuous Integration

The pipeline is designed to:

1. Check out application source code.
2. Install application dependencies.
3. Run linting and automated tests.
4. Build frontend and backend Docker images.
5. Perform container and dependency security checks.
6. Publish versioned container images to Amazon ECR.

### Continuous Deployment

Application deployment includes:

1. Retrieving approved container images.
2. Updating ECS task definitions.
3. Executing controlled database migrations when required.
4. Deploying updated application services.
5. Verifying application and load balancer health.
6. Supporting rollback when application deployment failures occur.

### Infrastructure Automation

Terraform workflows are intended to validate infrastructure configurations, generate execution plans, and apply approved infrastructure changes.

GitHub Actions authentication to AWS should use short-lived credentials through OpenID Connect rather than long-lived AWS access keys.

### Environments

- **Development** — Active application development.
- **Staging** — Integration and pre-production validation.
- **Production** — Stable, user-facing environment.

---

## 🔐 Security Design

Infrastructure security follows a layered approach.

Security objectives include:

- Least-privilege IAM policies and service roles.
- Network isolation through VPCs and security groups.
- Restricted database access.
- HTTPS for external application communication.
- Secure management of application credentials.
- Container and dependency vulnerability scanning.
- Controlled infrastructure and application deployments.
- No hardcoded or committed secrets.
- Encryption of sensitive data and persistent storage.

Application-level authentication and authorization remain the responsibility of the backend service.

---

## 📊 Observability & Operations

Amazon CloudWatch is the intended centralized observability platform for the AWS deployment.

The monitoring strategy includes:

- Centralized application and container logs.
- ECS service and task health monitoring.
- Container CPU and memory utilization.
- Load balancer request counts and response latency.
- HTTP error rates.
- Unhealthy target detection.
- Database performance metrics.
- Alarms for service failures and degraded performance.

Operational visibility is designed to help identify what failed, when it failed, and which components were affected.

Health checks, structured logs, monitoring, and documented recovery procedures support effective troubleshooting.

---

## 📈 Scalability & Cost Awareness

The application infrastructure is designed to support controlled horizontal scaling without introducing unnecessary architectural complexity.

### Scalability Considerations

- Independent frontend and backend scaling.
- ECS service auto-scaling.
- Application load balancing.
- Container CPU and memory allocation.
- Database connection management.
- Database performance and capacity.
- Network throughput and service latency.

### Cost Management

- Right-sizing application containers.
- Monitoring AWS resource utilization.
- Configuring appropriate log retention.
- Managing container image retention.
- Setting up AWS Budgets and cost alerts.
- Removing unused development infrastructure.
- Evaluating networking and database operating costs.

Scaling and provisioning decisions are based on measured application requirements rather than speculative traffic estimates.

---

## 🧪 Reliability & Failure Scenarios

The infrastructure strategy considers common operational failures, including:

- Container startup and runtime failures.
- Unhealthy application instances.
- Database connectivity failures.
- Network and DNS resolution issues.
- Missing or invalid environment configuration.
- Failed deployments.
- Resource exhaustion.
- IAM permission errors.

The objective is to make failures observable, contained, and recoverable through health checks, monitoring, controlled deployment procedures, and infrastructure automation.

---

## 🔧 Common Docker Compose Commands

Run these commands from the `infra/` directory.

### View Running Services

```bash
docker compose --env-file .env \
  -f docker/docker-compose.dev.yml ps
```

### View Application Logs

```bash
docker compose --env-file .env \
  -f docker/docker-compose.dev.yml logs -f
```

### Rebuild Application Images

```bash
docker compose --env-file .env \
  -f docker/docker-compose.dev.yml up --build
```

### Force a Clean Image Build

```bash
docker compose --env-file .env \
  -f docker/docker-compose.dev.yml build --no-cache
```

### Stop and Remove Containers

```bash
docker compose --env-file .env \
  -f docker/docker-compose.dev.yml down
```

Named database volumes are preserved unless explicitly removed.

---

## 🧭 Design Philosophy

The infrastructure prioritizes:

- Reproducibility over undocumented configuration.
- Automation over repetitive manual operations.
- Security by design.
- Immutable application deployments.
- Environment isolation.
- Observable and recoverable systems.
- Measured scalability.
- Cost-conscious infrastructure provisioning.
- Simplicity over unnecessary complexity.

---

## 📋 Infrastructure Roadmap

- [ ] Validate local development and production-like configurations.
- [ ] Complete container health checks and resource optimization.
- [ ] Implement automated application testing and image builds.
- [ ] Configure Amazon ECR repositories.
- [ ] Provision AWS networking and application infrastructure using Terraform.
- [ ] Configure Amazon ECS and AWS Fargate.
- [ ] Provision Amazon RDS PostgreSQL.
- [ ] Implement automated deployment pipelines.
- [ ] Configure secrets management, DNS, and HTTPS.
- [ ] Implement CloudWatch monitoring and alarms.
- [ ] Validate backup, recovery, security, and rollback procedures.

---

## 📌 Project Purpose

TaskFlow Infrastructure provides a practical environment for understanding how containerized applications are integrated, provisioned, deployed, monitored, secured, and maintained in cloud environments.

Its primary objective is to develop practical experience in Cloud Engineering and DevOps through:

- Containerization and orchestration.
- Cloud networking.
- Infrastructure as Code.
- Continuous integration and deployment.
- Infrastructure security.
- Observability and troubleshooting.
- Reliability and operational management.
- Cloud resource and cost management.

The goal is to build a reliable, reproducible application infrastructure that reflects sound engineering practices without introducing unnecessary architectural complexity.
