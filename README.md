# Terraform AWS Infrastructure Demo

This project demonstrates provisioning AWS infrastructure using Terraform.  
It was built while completing the AWS Terraform workshop and extended to strengthen infrastructure-as-code workflows and troubleshooting skills.

## What this project deploys

- VPC and networking components
- Compute resources (EC2)
- Security groups and access rules
- IAM roles and permissions
- Supporting infrastructure resources

## Technologies Used

- Terraform
- AWS
- VPC networking
- IAM & security groups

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
