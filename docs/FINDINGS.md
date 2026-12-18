# Security review and remaining work

## Remediated in the repository

- An invalid shell heredoc prefix in Terraform variables.
- No application, container build, tests or workflow content.
- S3 lacked explicit server-side encryption, versioning, and public-access blocking.
- The example security group exposed SSH to the internet; that rule was removed.
- Resource tags were absent.

## Known limitations

- No S3 access logging, VPC flow logs, customer-managed KMS key, remote Terraform state or environment-specific network design are configured. Evaluate these requirements before real deployment.
- Trivy infrastructure findings are report-only for this lab; image scanning gates fixable HIGH/CRITICAL vulnerabilities. Gitleaks detects secrets using its default rules.
- Release-tagged pipeline dependencies should be reviewed and pinned to verified commit SHAs before production use.
- No AWS deployment, live penetration test, or production compliance claim is made.
- GitHub Actions results must be reviewed separately; a workflow file is not proof of a successful run.
