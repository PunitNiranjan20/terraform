# Terraform AWS EC2 Instance - Basic Assignment

## Objective
Learn Terraform basics including init, plan, apply, and creating AWS resources using Infrastructure as Code.

## Prerequisites
- Terraform installed
- AWS CLI installed
- AWS account with IAM user and Access Keys

## Installation Steps

### 1. Install Terraform
```bash
sudo apt-get update && sudo apt-get install -y gnupg software-properties-common curl
curl -fsSL https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt-get update && sudo apt-get install -y terraform
terraform -version
```

### 2. Install AWS CLI
```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
sudo apt install unzip -y
unzip awscliv2.zip
sudo ./aws/install
aws --version
```

### 3. Configure AWS Credentials
```bash
aws configure
```
Enter the following when prompted:
- AWS Access Key ID → your Access Key
- AWS Secret Access Key → your Secret Key
- Default region name → ap-south-1
- Default output format → json

Verify credentials:
```bash
aws sts get-caller-identity
```

## Project Structure
## Terraform Configuration

### main.tf
- Configures AWS provider with region ap-south-1 (Mumbai)
- Creates EC2 instance with:
  - AMI: ami-0f58b397bc5c1f2e8 (Amazon Linux)
  - Instance Type: t2.micro (Free Tier eligible)
  - Tag: Name = Terraform-Student-Instance

### outputs.tf
- Outputs the public IP address of the instance
- Outputs the instance ID

## Commands Used

### Initialize Terraform
Downloads required AWS provider plugin.
```bash
terraform init
```

### Preview Changes
Shows what resources will be created without making any changes.
```bash
terraform plan
```

### Apply Configuration
Creates the EC2 instance on AWS.
```bash
terraform apply
```
Type `yes` when prompted.

### Destroy Resources
Removes all created resources to avoid AWS charges.
```bash
terraform destroy
```

## Resources Created
| Resource | Details |
|----------|---------|
| EC2 Instance | Amazon Linux, t2.micro |
| Region | ap-south-1 (Mumbai, India) |
| AMI | ami-0f58b397bc5c1f2e8 |
| Instance Type | t2.micro (Free Tier) |
| Name Tag | Terraform-Student-Instance |

## Verification
After running terraform apply, verify the instance on AWS Console:
1. Go to https://console.aws.amazon.com
2. Navigate to EC2 → Instances
3. Switch region to Asia Pacific (Mumbai) ap-south-1
4. You should see Terraform-Student-Instance in running state

## Author
Terraform Basic Assignment - AWS EC2
