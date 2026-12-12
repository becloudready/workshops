Lab: Deploy an EC2 Instance with Terraform
==========================================

Goal
----

Deploy an EC2 instance on AWS using Terraform, verify the created resources, and capture useful outputs.

Prerequisites
-------------

- AWS CLI configured with working credentials
- Terraform installed and available on PATH
- An AWS account with permission to create EC2, Security Group, and Key Pair resources

Lab Steps
---------

1. Part 1: Create Terraform Files (No Scripts)

  Step 1: Create a working folder
  -------------------------------

```bash
mkdir lab3-ec2
cd lab3-ec2
```

  Step 2: Create `main.tf`
  ------------------------

```hcl
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
    tls = {
      source  = "hashicorp/tls"
      version = "~> 4.0"
    }
    local = {
      source  = "hashicorp/local"
      version = "~> 2.0"
    }
  }
}

provider "aws" {
  region = var.aws_region
}

data "aws_ami" "amazon_linux" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["al2023-ami-2023.*-x86_64"]
  }

  filter {
    name   = "virtualization-type"
    values = ["hvm"]
  }
}

resource "tls_private_key" "ec2_key" {
  algorithm = "RSA"
  rsa_bits  = 4096
}

resource "aws_key_pair" "ec2_key_pair" {
  key_name   = var.key_name
  public_key = tls_private_key.ec2_key.public_key_openssh
}

resource "local_file" "private_key_pem" {
  filename        = "${path.module}/${var.key_name}.pem"
  content         = tls_private_key.ec2_key.private_key_pem
  file_permission = "0400"
}

resource "aws_security_group" "ec2_sg" {
  name        = "${var.project_name}-sg"
  description = "Allow SSH and HTTP"

  ingress {
    description = "SSH"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    description = "HTTP"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "${var.project_name}-sg"
  }
}

resource "aws_instance" "ec2" {
  ami                    = data.aws_ami.amazon_linux.id
  instance_type          = var.instance_type
  key_name               = aws_key_pair.ec2_key_pair.key_name
  vpc_security_group_ids = [aws_security_group.ec2_sg.id]

  tags = {
    Name = "${var.project_name}-ec2"
  }
}
```

  Step 3: Create `variables.tf`
  -----------------------------

```hcl
variable "aws_region" {
  type    = string
  default = "us-east-1"
}

variable "project_name" {
  type    = string
  default = "terraform-lab3"
}

variable "instance_type" {
  type    = string
  default = "t2.micro"
}

variable "key_name" {
  type    = string
  default = "terraform-lab3-key"
}
```

  Step 4: Create `outputs.tf`
  ---------------------------

```hcl
output "instance_public_ip" {
  value = aws_instance.ec2.public_ip
}

output "instance_id" {
  value = aws_instance.ec2.id
}

output "ssh_command" {
  value = "ssh -i ${local_file.private_key_pem.filename} ec2-user@${aws_instance.ec2.public_ip}"
}
```

  Step 5: Create `terraform.tfvars`
  ---------------------------------

```hcl
aws_region    = "us-east-1"
project_name  = "terraform-lab3"
instance_type = "t2.micro"
key_name      = "terraform-lab3-key"
```

2. Part 2: Deploy EC2 with Terraform

  Step 1: Initialize
  ------------------

```bash
terraform init
```

  Step 2: Plan
  ------------

```bash
terraform plan
```

  Step 3: Apply
  -------------

```bash
terraform apply
```

Type `yes` when prompted.

  Step 4: Capture outputs
  -----------------------

```bash
terraform output
```

3. Part 3: Validate EC2 Deployment

  Step 1: Verify in AWS Console
  -----------------------------

- Confirm the EC2 instance is in `running` state.
- Confirm security group and key pair were created.

  Step 2: Optional SSH check
  --------------------------

Use the command shown in `terraform output ssh_command`.

Cleanup
-------

When done, destroy all AWS resources to avoid charges:

```bash
terraform destroy
```

Type `yes` when prompted.
