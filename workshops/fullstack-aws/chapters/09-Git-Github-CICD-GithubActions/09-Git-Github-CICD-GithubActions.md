Git and GitHub Actions Concepts
===============================

Goal
----

Understand basic Git usage, the purpose of GitHub Actions, and a practical CI/CD scenario for a sample `BankRestApi` with `customers` and `accounts`.

Basic Git Commands and Concepts
-------------------------------

Core concepts:

- Repository: project history and code snapshot tracking.
- Commit: a saved change-set with message and author.
- Branch: isolated line of development.
- Merge: combine branch history.
- Remote: hosted copy of the repository (for example GitHub).
- Pull request: reviewed change request before merging.

Common commands:

```bash
git init
git status
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/<user>/<repo>.git
git push -u origin main
git pull
git checkout -b feature/add-customer-validation
git merge feature/add-customer-validation
git log --oneline --graph --decorate
```

What is GitHub Actions?
-----------------------

GitHub Actions is a CI/CD automation platform built into GitHub repositories.
It runs workflows (YAML files) on events such as `push`, `pull_request`, or manual dispatch.

Key terms:

- Workflow: automation definition file in `.github/workflows/`.
- Job: a unit of work in a workflow.
- Step: command/action executed inside a job.
- Runner: machine that executes jobs.
- Secrets and Variables: secure and configurable values injected at runtime.

Minimal example workflow:

```yaml
name: Hello CI
on: [push]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: echo "Running CI on GitHub Actions"
```

Scenario: BankRestApi CI/CD with Quality Gate and Lambda Deploy
----------------------------------------------------------------

Application scope:

- `GET /customers`, `POST /customers`
- `GET /accounts`, `POST /accounts`

Pipeline behavior:

1. On every pull request or push to `main`, run automated tests.
2. If any test fails, workflow fails and deployment is blocked.
3. If all tests pass, deploy package to AWS Lambda.

Example workflow:

```yaml
name: BankRestApi CI-CD

on:
  pull_request:
  push:
    branches: [main]

env:
  AWS_REGION: ${{ vars.AWS_REGION }}
  LAMBDA_FUNCTION_NAME: ${{ vars.LAMBDA_FUNCTION_NAME }}

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt
          pip install pytest
      - name: Run test suite
        run: pytest -q
      - name: Block pipeline when tests fail
        if: failure()
        run: |
          echo "❌ Pipeline blocked: tests failed for BankRestApi (customers/accounts)."
          exit 1

  deploy:
    needs: test
    if: github.ref == 'refs/heads/main' && success()
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ env.AWS_REGION }}
      - name: Build deployment artifact
        run: zip -r function.zip .
      - name: Deploy to AWS Lambda
        run: |
          aws lambda update-function-code \
            --function-name "$LAMBDA_FUNCTION_NAME" \
            --zip-file fileb://function.zip
      - name: Success message
        run: echo "✅ Tests passed. BankRestApi deployed to AWS Lambda."
```

Required GitHub configuration:

- Repository Secrets:
  - `AWS_ACCESS_KEY_ID`
  - `AWS_SECRET_ACCESS_KEY`
- Repository Variables:
  - `AWS_REGION` (for example `us-east-1`)
  - `LAMBDA_FUNCTION_NAME` (target Lambda name)

Expected outcomes:

- Failing test run: deployment job never starts; workflow shows blocked message.
- Passing test run on `main`: deployment executes and updates Lambda function code.
