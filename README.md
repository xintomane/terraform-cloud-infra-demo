# Terraform AWS Infrastructure Demo

Using Terraform, this project shows how to setup AWS infrastructure for high availability through stateless web tier design with shared storage, automated demand-driven scaling, and multi-AZ database and multi-AZ application scaling.

## Architecture Overview

This infrastructure demonstrates a typical cloud application architecture deployed with Terraform.

### Core Components

**Networking**

- Amazon VPC provides network isolation and subnet segmentation.

**Compute & Storage**

- Amazon EC2 hosts application workloads.
- Amazon EFS provides shared file storage.
- Amazon S3 provides scalable object storage.

**Database**

- Amazon RDS provides managed relational database services.

**Security & Identity**

- AWS IAM controls access to resources.
- AWS Secrets Manager securely stores and retrieves credentials.
- AWS Certificate Manager (ACM) provisions TLS certificates.

**Operations & Management**

- AWS Systems Manager enables secure instance management and automation.

**Content Delivery**

- Amazon CloudFront delivers content securely with HTTPS.

## What I Practiced

- Infrastructure as Code fundamentals
- Resource dependencies & state management
- Debugging Terraform deployment failures
- Safe teardown and resource cleanup
- Understanding AWS networking relationships

## Deployment

Initialize Terraform:

```bash
terraform init
```

Preview changes:

```bash
terraform plan
```

Deploy:

```bash
terraform apply
```

Destroy resources:

```bash
terraform destroy
```
