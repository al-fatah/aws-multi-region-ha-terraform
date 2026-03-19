# Deployment Guide

## Prerequisites
- AWS CLI configured
- Terraform installed
- AWS account with sufficient permissions

## Deploy Primary Region Foundation
cd terraform/environments/primary
terraform init
terraform fmt -recursive
terraform validate
terraform plan
terraform apply