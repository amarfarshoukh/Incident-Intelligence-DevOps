# Incident Intelligence Platform — DevOps & Cloud Deployment

A containerized three-tier web application demonstrating
DevOps practices, cloud deployment, CI/CD automation,
and container security.

Developed as part of the Master 2 Artificial Intelligence
and Data Engineering program at Lebanese University.

## Application Architecture

| Component            | Technology             |
| -------------------- | ---------------------- |
| Frontend             | React.js, Nginx        |
| Backend              | Node.js, Express.js    |
| Database             | PostgreSQL             |
| Containerization     | Docker, Docker Compose |
| Cloud Infrastructure | AWS EC2                |
| Automation           | GitHub Actions         |

## DevOps Implementation

- Containerized frontend, backend and database services.
- Multi-stage Docker builds and optimized container images.
- Docker Compose orchestration and internal networking.
- Persistent database storage using Docker volumes.
- Container health checks and restart policies.
- Automated container image publishing.
- Linux deployment using VirtualBox.
- Cloud deployment on Amazon EC2.
- Environment-based configuration management.
- Container vulnerability scanning and remediation.

## Security Improvements

- Reduced detected container vulnerabilities from 142 to 5
  during the project security assessment.
- Removed unnecessary runtime dependencies.
- Applied security updates to container base images.
- Configured non-root backend execution.
- Excluded sensitive environment files from version control.
- Restricted database network exposure.

## Getting Started

### Prerequisites

- Docker
- Docker Compose
- Git

### Clone the Repository

```bash
git clone https://github.com/amarfarshoukh/Incident-Intelligence-DevOps.git
cd Incident-Intelligence-DevOps
```

Create a local `.env` file using `.env.example` as a template
and configure the required environment variables.

### Build and Start

```bash
docker compose up -d --build
```

### Verify Services

```bash
docker compose ps
```

Application: http://localhost:8080

API Health Check: http://localhost:8080/api/health

### Stop the Application

```bash
docker compose down
```

## Cloud Deployment

The application was successfully deployed and tested on
Amazon EC2. Cloud resources were decommissioned after
project completion to prevent unnecessary costs.

The application remains reproducible locally through Docker.

## Technologies

Docker · Docker Compose · Git · GitHub Actions · AWS EC2
· Docker Scout · Linux · VirtualBox · React.js · Node.js
· Express.js · PostgreSQL · Nginx

## Author

**Amar Masalkhi Farshoukh**

Telecommunications and Computer Engineer

Master 2 — Artificial Intelligence & Data Engineering

Lebanese University
