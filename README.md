# Terraform AWS EC2 Instance

A Terraform project to provision an AWS EC2 instance using Infrastructure as Code (IaC).

## 📋 Project Overview

This project creates an Amazon EC2 instance on AWS using Terraform with the following specifications:

| Property       | Value                        |
|----------------|------------------------------|
| AMI            | Amazon Linux 2 (`ami-0f58b397bc5c1f2e8`) |
| Instance Type  | `t2.micro`                   |
| Region         | `ap-south-1` (Mumbai)        |
| Name Tag       | `Terraform-Student-Instance` |

---

## 📁 Project Structure

```
terraform-ec2-assignment/
├── provider.tf      # AWS provider and Terraform version config
├── main.tf          # EC2 instance resource definition
├── variables.tf     # Input variable declarations
├── outputs.tf       # Output values (IP, ID, state)
├── .gitignore       # Excludes state files and .terraform/ directory
└── README.md        # Project documentation
```

---

## ✅ Prerequisites

Before you begin, ensure you have the following installed and configured:

1. **Terraform** (v1.0.0 or higher)
   - Download: https://developer.hashicorp.com/terraform/downloads

2. **AWS CLI** (configured with valid credentials)
   - Download: https://aws.amazon.com/cli/
   - Configure: `aws configure`

3. **AWS IAM permissions** — your AWS user/role must have:
   - `ec2:RunInstances`
   - `ec2:DescribeInstances`
   - `ec2:TerminateInstances`
   - `ec2:CreateTags`

---

## 🚀 Steps to Deploy

### Step 1 — Clone the Repository

```bash
git clone https://github.com/<your-username>/terraform-ec2-assignment.git
cd terraform-ec2-assignment
```

### Step 2 — Configure AWS Credentials

```bash
aws configure
```

You will be prompted to enter:
- AWS Access Key ID
- AWS Secret Access Key
- Default region: `ap-south-1`
- Output format: `json`

### Step 3 — Initialize Terraform

Downloads the required provider plugins (AWS provider).

```bash
terraform init
```

Expected output:
```
Initializing the backend...
Initializing provider plugins...
- Finding hashicorp/aws versions matching "~> 5.0"...
- Installing hashicorp/aws v5.x.x...
Terraform has been successfully initialized!
```

### Step 4 — Preview the Execution Plan

Shows what resources Terraform will create **without** making any changes.

```bash
terraform plan
```

Expected output:
```
Plan: 1 to add, 0 to change, 0 to destroy.
```

### Step 5 — Apply the Configuration

Creates the EC2 instance on AWS.

```bash
terraform apply
```

Type `yes` when prompted to confirm. Expected output:
```
aws_instance.my_instance: Creating...
aws_instance.my_instance: Creation complete after Xs [id=i-xxxxxxxxxxxxxxxxx]

Apply complete! Resources: 1 added, 0 changed, 0 destroyed.

Outputs:
instance_id        = "i-xxxxxxxxxxxxxxxxx"
instance_public_ip = "x.x.x.x"
instance_state     = "running"
```

---

## 📤 Outputs

After a successful `terraform apply`, the following values are displayed:

| Output              | Description                          |
|---------------------|--------------------------------------|
| `instance_id`       | The unique EC2 instance ID           |
| `instance_public_ip`| The public IP address of the instance|
| `instance_state`    | Current state (e.g., `running`)      |

To view outputs at any time:
```bash
terraform output
```

---

## 🧹 Clean Up (Destroy Resources)

To avoid AWS charges, destroy the infrastructure when done:

```bash
terraform destroy
```

Type `yes` when prompted. This will terminate the EC2 instance.

---

## ⚙️ Variables

You can override default values by passing `-var` flags or creating a `terraform.tfvars` file:

```hcl
# terraform.tfvars (do NOT commit this file)
aws_region    = "ap-south-1"
instance_type = "t2.micro"
instance_name = "My-Custom-Instance"
```

Or via CLI:
```bash
terraform apply -var="instance_name=My-Custom-Instance"
```

---

## 🔒 Important Notes

- **Never commit** `*.tfstate` files — they may contain sensitive data.
- **Never commit** `.terraform/` directory — it contains large provider binaries.
- The `.gitignore` file in this repo already excludes these.
- `t2.micro` is eligible for the **AWS Free Tier** (750 hours/month for 12 months).

---

## 🛠️ Commands Reference

| Command              | Description                                      |
|----------------------|--------------------------------------------------|
| `terraform init`     | Initialize project, download providers           |
| `terraform fmt`      | Format `.tf` files to canonical style            |
| `terraform validate` | Validate configuration syntax                    |
| `terraform plan`     | Preview changes without applying                 |
| `terraform apply`    | Create/update infrastructure                     |
| `terraform output`   | Display output values                            |
| `terraform show`     | Show current state                               |
| `terraform destroy`  | Tear down all managed infrastructure             |
