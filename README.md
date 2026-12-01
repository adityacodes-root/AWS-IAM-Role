This is a lab practical for the Cloud-Enablcd Intelligent Systems course at my University.


## Aim

Create a SageMaker IAM execution role using Terraform.

## Requirements

- An AWS account with permission to manage IAM roles and policies
- Terraform installed
- AWS credentials configured locally

Do not store AWS access keys in this project or commit them to source control.

## Run

From this directory:

```powershell
terraform init
terraform plan
terraform apply
```

Review the plan before confirming. To remove the resources after the practical:

```powershell
terraform destroy
```
