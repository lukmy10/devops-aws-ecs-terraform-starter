# DevOps AWS ECS Terraform Starter (Fargate)

🚀 **Minimalist, zero-server Infrastructure as Code (IaC) starter for deploying a containerized web application on Amazon ECS using AWS Fargate.**

This project provisions a lightweight, serverless container environment inside the AWS Default VPC—eliminating the overhead of managing EC2 instances, Application Load Balancers, or complex networking while maintaining clean security group perimeter rules.

## 🏗 Architecture Overview

- **Networking (Default VPC & Security Group):** Automatically discovers the default AWS VPC and subnets, provisioning a dedicated stateful Security Group (`aws_security_group`) that exposes only the required container HTTP port (`80`).
- **Serverless Compute (AWS Fargate):** Runs a single `nginxdemos/hello` diagnostic container (`0.25 vCPU` / `512 MB RAM`) with an assigned public IP address for immediate browser verification.
- **Direct Console Output:** Generates a direct link to the active ECS Service tasks tab in the AWS Management Console to inspect the dynamically assigned Public IP.

```mermaid
flowchart LR
    User(["Engineer"]) --> TF["Terraform"]
    subgraph AWS ["AWS Cloud (Default VPC)"]
        TF --> SG["Security Group<br/>(TCP :80)"]
        TF --> Cluster["ECS Cluster"]
        Cluster --> Service["ECS Service<br/>(desired_count = 1)"]
        Service --> Task["Fargate Task<br/>(nginxdemos/hello + Public IP)"]
    end
    SG -.-> Task
```

## 📂 Repository Structure

```text
devops-aws-ecs-terraform-starter/
├── terraform/
│   ├── main.tf                   # Variables, networking, ECS Fargate resources & outputs
│   └── vars.auto.tfvars.example  # Template for AWS credentials and region
├── .gitignore                    # Excludes sensitive .tfvars and local Terraform state
├── LICENSE                       # Apache-2.0 license
└── README.md                     # Project documentation
```

## 🚀 Getting Started

### 1. Prerequisites
- **Terraform** (`>= 1.5.0`) installed locally
- **AWS IAM Credentials** (`Access Key ID` & `Secret Access Key`) with permissions for EC2/VPC and ECS

### 2. Configuration
Navigate to the `terraform/` directory, copy the example variable file, and insert your AWS credentials:

```bash
cd terraform
cp vars.auto.tfvars.example vars.auto.tfvars
```

Edit `vars.auto.tfvars`:

```hcl
aws_access_key = "YOUR_AWS_ACCESS_KEY_ID"
aws_secret_key = "YOUR_AWS_SECRET_ACCESS_KEY"
aws_region     = "eu-central-1"
```

### 3. Deploy Infrastructure
Initialize Terraform and apply the configuration:

```bash
terraform init
terraform apply -auto-approve
```

### 4. Access the Application
1. Click the **`ecs_console_url`** printed in the Terraform output.
2. Open the running **Task** from the list and copy its **Public IP** under the *Configuration* / *Network bindings* section.
3. Navigate to `http://<PUBLIC_IP>` in your browser to view the live container metadata page.

## 🧹 Teardown

To remove all provisioned AWS resources and avoid ongoing charges:

```bash
terraform destroy -auto-approve
```

## 📄 License

This project is licensed under the Apache License 2.0.

