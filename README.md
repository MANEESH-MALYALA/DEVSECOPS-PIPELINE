# AWS DevSecOps Pipeline Lab

An educational Cloud/DevOps portfolio project demonstrating security checks in CI without deploying cloud infrastructure.

## What this repository contains

- Python HTTP service with a JSON health endpoint and three automated HTTP tests.
- Non-root Docker container with a health check.
- Terraform AWS lab: private S3 access, encryption, versioning, tags, VPC and isolated security group.
- GitHub Actions workflow for tests, Terraform validation, container build, Trivy configuration/image scanning and Gitleaks secret detection.

## Run locally

```bash
python -m unittest discover -s app -v
python app/app.py
# In a second shell:
curl http://localhost:8080/health
```

```bash
docker build -t devsecops-demo app
docker run --rm -p 127.0.0.1:8080:8080 devsecops-demo
```

For IaC validation with Terraform and provider downloads available:

```bash
terraform -chdir=terraform init -backend=false
terraform -chdir=terraform validate
```

Do not run `terraform apply` without reviewing the configuration, permissions and potential AWS charges. CI only validates; nothing is automatically deployed.

## Security and design

See [architecture](docs/ARCHITECTURE.md) and [security findings](docs/FINDINGS.md) for implemented controls, scan behavior and limitations. CI status is available in the Actions tab. This is a lab, not production infrastructure or evidence of a successful deployment.

## License

MIT (see [LICENSE](LICENSE)).
