# Terraform + Docker + Monitoring + CI/CD Example

This repository demonstrates a full-stack infra + app scaffold:

- Terraform: VPC, security group, EC2, IAM (infra/terraform)
- Docker: containerized Flask app (app/)
- Docker Compose: multi-service stack with Prometheus, Grafana, Loki, Promtail
- GitHub Actions: CI/CD workflow to build, test, and (optionally) deploy

Quick local run (uses Docker Compose):

```bash
docker compose up --build
```

Terraform notes:
- Configure AWS credentials in environment or CI secrets before running Terraform apply.
- See `infra/terraform/README.md` for usage.
