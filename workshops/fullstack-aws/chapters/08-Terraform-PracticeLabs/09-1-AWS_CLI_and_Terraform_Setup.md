09-1-AWS_CLI_and_Terraform_Setup
================================

Goal
----

Install, configure, and verify AWS CLI and Terraform so the Chapter 08 labs can be run reliably from a local machine.

Concepts and Topics Covered
---------------------------

- AWS CLI installation and credential configuration.
- Authentication verification using AWS STS.
- Terraform installation and local verification.
- Security basics for handling access keys and secrets.

Lab Steps
---------

1. Part 1: AWS CLI Setup

	 - Download and install AWS CLI for your operating system:
		 - AWS documentation: [AWS CLI Installation Guide](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)

	 - Verify installation:

		 ```bash
		 aws --version
		 ```

	 - Configure credentials:

		 ```bash
		 aws configure
		 ```

	 - Provide values when prompted:

		 | Configuration Field | Value |
		 | --- | --- |
		 | AWS Access Key ID | Enter your Access Key ID |
		 | AWS Secret Access Key | Enter your Secret Access Key |
		 | Default region name | `us-east-1` |
		 | Default output format | `json` |

	 - Confirm authentication:

		 ```bash
		 aws sts get-caller-identity
		 ```

2. Part 2: Generate Access Keys (If Needed)

	 1. Sign in to the AWS Console.
	 2. Open your account menu (top-right).
	 3. Go to **Security credentials**.
	 4. Under **Access keys**, choose **Create access key**.
	 5. Store keys securely and avoid committing them to source control.

3. Part 3: Terraform Setup

	 - Download and install Terraform:
		 - HashiCorp docs: [Terraform Install](https://developer.hashicorp.com/terraform/install)

	 - Verify installation:

		 ```bash
		 terraform --version
		 ```

4. Part 4: Setup Validation Checklist

	 - `aws --version` runs successfully.
	 - `aws sts get-caller-identity` returns account and user details.
	 - `terraform --version` runs successfully.
	 - Region is set to the expected lab region (`us-east-1`).

Security Note
-------------

Never disclose, screenshot, or commit AWS access keys. Use least privilege IAM policies and rotate credentials regularly.