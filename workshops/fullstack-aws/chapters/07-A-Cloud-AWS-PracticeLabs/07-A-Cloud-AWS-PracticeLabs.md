Chapter 07-A: Cloud AWS Practice Labs
=====================================

Goal
----

Gain hands-on familiarity with foundational AWS cloud infrastructure services required to host scalable full-stack applications.

Concepts and Topics Covered
---------------------------

- Compute and Serverless: AWS EC2 and AWS Lambda.
- Networking and Content Delivery: AWS VPC and CloudFront.
- Database and Storage: Amazon DocumentDB or RDS, and Amazon S3.
- Security: AWS IAM roles, policies, and security groups.

Concepts Covered under labs-aws
-------------------------------

- Lab 01: Lambda S3 Trigger
  - Event-driven architecture using S3 event notifications.
  - Lambda trigger configuration for object upload (PUT) events.
  - CloudWatch log inspection for serverless debugging.

- Lab 02: Lambda REST API with API Gateway
  - Building REST endpoints (GET and POST) using Lambda as a handler.
  - HTTP API Gateway route mapping and payload format 2.0.
  - Request validation, JSON response patterns, and API error handling.
  - Optional CloudFront fronting for API delivery.

- Lab 03: EC2 Deployment and CI/CD
  - EC2 provisioning with Terraform and security group basics.
  - Nginx deployment using shell scripting over SSH.
  - GitHub Actions deployment workflow with encrypted repository secrets.

- Lab 04: Lambda + API Gateway + MongoDB on EC2
  - Integrating Lambda with MongoDB using pymongo.
  - Packaging Python dependencies into Lambda zip artifacts.
  - Environment variable-based runtime configuration (MONGO_HOST).
  - End-to-end serverless API flow: API Gateway -> Lambda -> MongoDB.