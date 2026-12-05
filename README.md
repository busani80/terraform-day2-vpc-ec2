# Day 2 - VPC + EC2 + CloudWatch

Built a complete AWS network with Terraform.

## What I Built
- VPC (10.0.0.0/16) with public subnet
- Internet Gateway + Route Table
- Security Group (SSH + HTTP only)
- EC2 t3.micro running Nginx
- CloudWatch Alarm for high CPU (>70%)

## Proof
Deployed and accessed live web page via EC2 public IP.

## Cost Control
- t3.micro Free Tier eligible
- Destroyed after testing with `terraform destroy`

## How to Run
```bash
terraform init
terraform plan
terraform apply



