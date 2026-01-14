Key Components:
	•	VPC: Multi-AZ public subnets (eu-central-1 - Berlin region)
	•	ASG: 1-3 × t3.large (2 vCPU, 8GB RAM) with nginx/PHP
	•	ALB: HTTP load balancing + health checks
	•	RDS: MySQL 8.0 (db.t3.micro, 20GB)
	•	Security: SSH/HTTP open, RDS private (SG-restricted)

# Install Terraform >= 1.5.0
terraform version

# AWS CLI configured
aws sts get-caller-identity

# Create project directory
mkdir terraform-portfolio && cd terraform-portfolio

├── main.tf          # Core infrastructure
├── providers.tf     # AWS provider config
├── variables.tf     # Customizable inputs
├── userdata.sh      # EC2 bootstrap script
├── outputs.tf       # LB DNS, RDS endpoint
└── README.md        # This file
# Clone/copy all files
terraform init
terraform validate
terraform plan
terraform apply  # type 'yes'
