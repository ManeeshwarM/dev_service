# Developer Self-Service Platform

Internal developer portal enabling self-service infrastructure provisioning, reducing repeat failures by 38%, MTTR by 35%, and saving 8+ engineering hours/week.

## Key Metrics
- **Repeat Failures**: ↓38%
- **MTTR Improvement**: ↓35%
- **Eng Hours Saved/Wk**: 8+

## Tech Stack
GitHub Actions · ArgoCD · Helm · Confluence · Jira

## Features
- **Service Catalog**: Provision new microservices with one command
- **Environment Cloning**: Spin up ephemeral preview environments per PR
- **Secret Rotation**: Self-service secret rotation without SRE involvement
- **Runbook Automation**: Common ops tasks automated via GitHub Actions
- **Jira Integration**: Deployment records auto-created in Jira

## Getting Started

```bash
# Install CLI
pip install devportal-cli

# Create a new service
devportal create-service \
  --name my-service \
  --template node-api \
  --team platform

# Provision preview environment
devportal create-preview --pr 123 --base-branch main

# Rotate a secret
devportal rotate-secret --name db-password --service my-service
```

## Service Templates
| Template | Language | Includes |
|----------|----------|----------|
| `node-api` | Node.js | Express, Prometheus, health endpoints |
| `python-api` | Python | FastAPI, Prometheus, health endpoints |
| `go-service` | Go | Chi router, structured logging, tracing |
| `worker` | Python | Celery, Redis, dead-letter queue |
