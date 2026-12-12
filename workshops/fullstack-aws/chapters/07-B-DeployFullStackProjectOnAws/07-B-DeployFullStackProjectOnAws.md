08-B-DeployFullStackProjectOnAws
================================

Goal
----

Deploy the complete Bank Design full-stack application onto AWS cloud infrastructure with production-ready patterns.

Concepts and Topics Covered
---------------------------

- Frontend Hosting: React frontend hosted in an AWS S3 bucket (optionally fronted by CloudFront).
- Backend Hosting: API Gateway + Lambda.
- Database Hosting: MongoDB Cloud Atlas, or AWS MongoDB option (for example DocumentDB) if account permissions allow.
- Domain and Security: HTTPS/SSL and CORS configuration between frontend and backend.

Lab Steps
---------

1. Part 1: Backend Deployment

	- Deploy backend APIs on Lambda and expose them through API Gateway routes.
	- Configure Lambda environment variables and secrets (for example database URI, DB name, JWT secret) using Systems Manager Parameter Store or Lambda environment settings.
	- Enable and validate CORS in API Gateway and Lambda responses.

2. Part 2: Frontend Deployment

	- Build the React production bundle (`npm run build`).
	- Upload build artifacts to an S3 bucket configured for static hosting.
	- Update frontend API base URL to the API Gateway invoke URL.
	- Optionally attach CloudFront for HTTPS and global caching.

3. Part 3: CORS and End-to-End Verification

	- Configure CORS headers on the backend to allow incoming traffic from the CloudFront URL.
	- Conduct end-to-end integration tests on the production URL.

4. Part 4: Database Connectivity

	- Preferred: connect Lambda to MongoDB Cloud Atlas using a least-privilege DB user and IP/network access policy.
	- Alternative: connect Lambda to AWS MongoDB option (for example DocumentDB) when IAM and network permissions are available.
	- Validate read/write flows from API Gateway -> Lambda -> database.