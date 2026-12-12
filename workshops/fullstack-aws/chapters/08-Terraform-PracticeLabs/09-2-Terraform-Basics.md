09-Terraform-PracticeLabs
=========================

Goal
----

Automate provisioning, updates, and teardown of the Bank Design cloud infrastructure on AWS using Terraform as Infrastructure as Code (IaC).

Concepts and Topics Covered
---------------------------

- Terraform fundamentals: HCL syntax, providers, resources, variables, and outputs.
- Core Terraform workflow: `terraform init`, `terraform plan`, `terraform apply`, and `terraform destroy`.
- State management: local state, remote state in S3, and state locking with DynamoDB.
- Modular infrastructure: reusable modules for VPC, EC2, S3 frontend hosting, and MongoDB-compatible database infrastructure.

Lab Steps
---------

1. Part 1: Terraform Environment and Provider Setup

  - Create and organize the Terraform project structure:

    ```text
    terraform/
    ├── main.tf
    ├── variables.tf
    ├── outputs.tf
    └── terraform.tfvars
    ```

  - Configure the AWS provider, target region, and baseline variables.

2. Part 2: Build Core Infrastructure with Terraform Resources

  - Define resources for networking, compute, storage, and API hosting based on lab scope.
  - Add variables for reusable configuration (for example region, naming prefix, instance size).
  - Add outputs for critical values (for example API URL, S3 bucket name, CloudFront domain).

3. Part 3: Execute the Terraform Lifecycle

  - Initialize providers and modules using `terraform init`.
  - Preview infrastructure changes using `terraform plan`.
  - Provision resources using `terraform apply`.
  - Remove resources safely using `terraform destroy`.

4. Part 4: Introduce Remote State and Team-safe Workflows

  - Move Terraform state to S3 backend.
  - Enable state locking with DynamoDB.
  - Validate that plans and applies work consistently across multiple contributors.

5. Part 5: Validate and Document

  - Verify provisioned resources in AWS Console.
  - Test endpoint reachability and frontend/backend connectivity.
  - Document variable inputs, outputs, and teardown steps.