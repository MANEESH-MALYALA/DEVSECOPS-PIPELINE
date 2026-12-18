# Architecture

```mermaid
flowchart LR
    A[Commit or pull request] --> B[Python HTTP service tests]
    B --> C[Terraform init and validate]
    C --> D[Docker image build]
    D --> E[Trivy IaC report]
    E --> F[Trivy image security gate]
    F --> G[Gitleaks secret detection]
```

The sample application has no external service dependencies. Its container runs as a non-root user and exposes a health endpoint. The Terraform lab models an encrypted, versioned, private S3 bucket, a VPC and an isolated security group.

CI never deploys infrastructure, publishes an image, or uses AWS credentials. The project is an educational demonstration, not a production system.
