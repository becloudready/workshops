# Full-Stack on AWS: Free Bootcamp Curriculum

> Build and ship a production-ready full-stack app on AWS: React + BackendAPI + MongoDB + Terraform + GitHub Actions + AI coding tools.

**⭐ Star and fork this repo.** It's the reference you'll keep coming back to after the bootcamp.

---

## What You'll Build

A deployable, portfolio-ready full-stack application on AWS, built with AI-assisted development.

| Layer | Technology |
|---|---|
| Frontend | React |
| Backend | FastAPI (Python) **or** Java Spring Boot **or** .NET Web API |

| Database | MongoDB |
| Authentication | JWT |
| Infrastructure | Terraform (AWS) |
| CI/CD | GitHub Actions |
| AI Assistant | GitHub Copilot |
| Deployment   | AWS Cloud

---

## Learning Flow (Chapter 01 to Chapter 09)

This workshop is designed as a sequential path. Each chapter builds directly on previous outputs.

| Chapter | File | Student Outcome |
|---|---|---|
| 01 | [01-Fundamentals-OOD-VibeCoding-LogicBuilding](./chapters/01-Fundamentals-OOD-VibeCoding-LogicBuilding/01-Fundamentals-OOD-VibeCoding-LogicBuilding.md) | Understand OOD, business logic modeling, and AI-assisted development workflow |
| 02 | [02-BackendWithRestApi-CRUD-MVCFlow_Filter_Search](./chapters/02-BackendWithRestApi-CRUD-MVCFlow_Filter_Search/02-BackendWithRestApi-CRUD-MVCFlow_Filter_Search.md) | Build layered REST APIs with CRUD, filtering, and search |
| 03 | [03-DatabaseConcepts-MongoDB-IntegrateWithRestApiBackend](./chapters/03-DatabaseConcepts-MongoDB-IntegrateWithRestApiBackend/03-DatabaseConcepts-MongoDB-IntegrateWithRestApiBackend.md) | Replace in-memory storage with MongoDB and design document models |
| 04 | [04-Testing-UnitTest-ApiTestingWithPostman](./chapters/04-Testing-UnitTesting-ApiTestingWithPostman/04-Testing-UnitTest-ApiTestingWithPostman.md) | Apply TDD, unit testing, and API testing with Postman |
| 05-A | [05-A-AddingSecurity-Authentication-Authorization-JWT-RBAC-ToBackend](./chapters/05-A-AddingSecurity-Authentication-Authorization-JWT-RBAC-ToBackend/05-A-AddingSecurity-Authentication-Authorization-JWT-RBAC-ToBackend.md) | Add authentication, authorization, JWT, and RBAC to backend APIs |
| 05-B | [05-B-PostmanTesting-With-JWT-Using-Postman](./chapters/05-B-PostmanTesting-With-JWT-Using-Postman/05-B-PostmanTesting-With-JWT-Using-Postman.md) | Validate JWT-secured routes, role access, and negative auth scenarios |
| 06 | [06-ReactFrontend-ConnectWithBackend](./chapters/06-ReactFrontend-ConnectWithBackend/06-ReactFrontend-ConnectWithBackend.md) | Build React frontend, start with hardcoded UI, then integrate backend APIs |
| 07-A | [07-A-Cloud-AWS-PracticeLabs](./chapters/07-A-Cloud-AWS-PracticeLabs/07-A-Cloud-AWS-PracticeLabs.md) | Practice AWS fundamentals (S3, Lambda, API Gateway, EC2, CloudWatch) |
| 07-B | [07-B-DeployFullStackProjectOnAws](./chapters/07-B-DeployFullStackProjectOnAws/07-B-DeployFullStackProjectOnAws.md) | Deploy full stack: React on S3, backend on API Gateway + Lambda, DB on Atlas/DocumentDB |
| 08 | [09-1-AWS_CLI_and_Terraform_Setup](./chapters/08-Terraform-PracticeLabs/09-1-AWS_CLI_and_Terraform_Setup.md) | Set up AWS CLI + Terraform tooling and credentials |
| 08 | [09-2-Terraform-Basics](./chapters/08-Terraform-PracticeLabs/09-2-Terraform-Basics.md) | Learn IaC workflow: init, plan, apply, destroy, and remote state concepts |
| 08 (Lab) | [09-3-Terraform-Lab3-ec2-cicd](./chapters/08-Terraform-PracticeLabs/labs-terraform/09-3-Terraform-Lab3-ec2-cicd.md) | Provision an EC2 instance directly using Terraform code |
| 09 | [09-Git-Github-CICD-GithubActions](./chapters/09-Git-Github-CICD-GithubActions/09-Git-Github-CICD-GithubActions.md) | Use Git workflows and GitHub Actions CI/CD gates with AWS deployment patterns |

---

## How Students Progress

1. **Foundation first (01-03):** model banking domain, build API layers, then persist data in MongoDB.
2. **Quality and security (04-05):** add tests before features, then lock down APIs with JWT + role rules.
3. **Full-stack integration (06):** build React frontend and connect UI with backend APIs.
4. **Cloud execution (07-A, 07-B):** practice AWS services, then deploy the full stack end to end.
5. **Infrastructure automation and delivery (08-09):** provision with Terraform and automate quality gates + deployment via GitHub Actions.

---

## Projects Subfolder

The `projects/` area contains weekend challenge material, optional take-home projects, and team submission folders.

```text
projects/
├── Friday_Weekend_Challenge/
│   └── 01-notice-board-Friday_Weekend_Challenge/
│       ├── 1_BusinessRequirement.md
│       ├── 2_Git_PR_Workflow.md
│       ├── 3_A_ASSIGNMENT-Version1-DeployWith_AwsGui.md
│       ├── 3_B_ASSIGNMENT-Version2-DeployWithAwsCli.md
│       └── 3_C_ASSIGNMENT-Version3-DeployWithTerraform.md
├── Optional_TakeHome_Challenges/
│   ├── 01-task-tracker/
│   │   ├── backend/
│   │   ├── frontend/
│   │   ├── terraform/
│   │   └── README.md
│   ├── 02-url-bookmark-saver/
│   │   ├── backend/
│   │   ├── frontend/
│   │   ├── scripts/
│   │   ├── terraform/
│   │   └── README.md
│   └── 03-architecture-diagram/
│       ├── frontend/
│       ├── scripts/
│       └── terraform/
└── StudentSubmissions/
    └── (team folders such as Group1, Group2, Group3, Group4)
```

---

## Reference Completed Git Repos

- Chapter 01 (Console OOD): <https://github.com/rohity294/RohitSingh_CogPractice/tree/bankapp-console>

- Chapter 02 (Backend MVC + CRUD): <https://github.com/rohity294/RohitSingh_CogPractice/tree/bankapp-Java-Springboot-Backend-API-MVC>

- Chapter 03 (MongoDB Atlas): <https://github.com/rohity294/RohitSingh_CogPractice/tree/SpringbootRESTApiBackend-With-DB-MongoDBCloudAtlas>

- Chapter 03 (MySQL): <https://github.com/rohity294/RohitSingh_CogPractice/tree/SpringbootRESTApiBackend-With-DB-Mysql>

- Chapter 04 (TDD + Testing): <https://github.com/rohity294/RohitSingh_CogPractice/tree/WithTddDemo>

- Chapter 05-A/05-B/06 (JWT + Frontend Integration): <https://github.com/rohity294/RohitSingh_CogPractice/tree/combined-demo-jwt-backend-frontend>

