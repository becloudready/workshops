Lab: Backend REST API on AWS (Lambda + API Gateway + MongoDB)
==============================================================

Goal
----

A backend REST API hosted fully on AWS using Lambda + API Gateway, with MongoDB as the database.
You can use either MongoDB Cloud Atlas or an AWS MongoDB option (for example DocumentDB, if permissions allow).

```
Browser / curl → API Gateway → Lambda → MongoDB (Atlas or AWS MongoDB)
```

| Method | Path | Description |
|--------|------|-------------|
| GET | `/employees` | Return all employees |
| POST | `/employees` | Add a new employee |

Prerequisites
-------------

- Completed [Lab: Lambda REST API with API Gateway](./lab-02-lambda-rest-api.md)
- Region: **us-east-1**
- Python and pip installed on your local machine (to build the Lambda package)
- A MongoDB connection URI from either:
  - MongoDB Cloud Atlas, or
  - AWS MongoDB option (for example DocumentDB) if your account has access

Lab Steps
---------

1. Part 1: Prepare MongoDB Database Connection

  Option A: MongoDB Cloud Atlas
  -----------------------------

1. Create a free/shared Atlas cluster.
2. Create a database user with readWrite access.
3. Configure network access to allow Lambda outbound traffic (for labs, use temporary broad access if needed).
4. Copy the MongoDB URI, for example:

   ```
   mongodb+srv://<user>:<password>@<cluster>/<dbName>?retryWrites=true&w=majority
   ```

  Option B: AWS MongoDB (DocumentDB)
  ----------------------------------

1. Create a DocumentDB cluster (if your IAM permissions allow).
2. Capture endpoint, username, password, and database name.
3. Ensure Lambda can reach DocumentDB over network (VPC/subnet/security group).
4. Build a URI, for example:

   ```
   mongodb://<user>:<password>@<docdb-endpoint>:27017/<dbName>?tls=true&retryWrites=false
   ```

  Seed initial data (optional)
  ----------------------------

Using mongosh or MongoDB Compass, add sample records into `company.employees`:

```js
use company

db.employees.insertMany([
  { name: "Alice", role: "Engineer" },
  { name: "Bob", role: "Designer" },
  { name: "Carol", role: "Manager" }
])
```

2. Part 2: Build the Lambda Deployment Package

Lambda needs `pymongo` bundled with the function code. Run this on your local machine:

```bash
# Create a working folder
mkdir lambda-mongodb && cd lambda-mongodb

# Install pymongo into the folder
pip install pymongo -t .

# Create the function file
cat > lambda_function.py << 'EOF'
import json
import os
from pymongo import MongoClient

MONGO_URI = os.environ["MONGO_URI"]
DB_NAME = os.environ.get("DB_NAME", "company")

def get_client():
  return MongoClient(MONGO_URI, serverSelectionTimeoutMS=5000)

def lambda_handler(event, context):
    method = event.get("requestContext", {}).get("http", {}).get("method", "GET")
    path   = event.get("rawPath", "/")

    print(f"Request: {method} {path}")

    client = get_client()
    db = client[DB_NAME]
    collection = db["employees"]

    # GET /employees
    if method == "GET" and path == "/employees":
        employees = list(collection.find({}, {"_id": 0}))
        return response(200, {"employees": employees})

    # POST /employees
    if method == "POST" and path == "/employees":
        body = json.loads(event.get("body") or "{}")
        name = body.get("name")
        role = body.get("role")

        if not name or not role:
            return response(400, {"error": "Missing 'name' or 'role'"})

        employee = {"name": name, "role": role}
        collection.insert_one(employee)
        employee.pop("_id", None)
        return response(201, {"created": employee})

    return response(404, {"error": f"Route not found: {method} {path}"})


def response(status_code, body):
    return {
        "statusCode": status_code,
        "headers": {"Content-Type": "application/json"},
        "body": json.dumps(body),
    }
EOF



# Zip everything
zip -r ../lambda-mongodb.zip .
cd ..
```

You should now have a `lambda-mongodb.zip` file ready to upload.

  Expected zip structure
  ----------------------

Lambda requires the handler file and all dependencies at the **root level** of the zip (not inside a subfolder):

```
lambda-mongodb.zip
├── lambda_function.py        ← your handler (root level: required)
├── pymongo/                  ← pymongo package
├── bson/                     ← BSON serialization (bundled with pymongo)
├── gridfs/                   ← GridFS module (bundled with pymongo)
├── dns/                      ← dnspython dependency
└── ...                       ← other pymongo dependencies
```

> **Important:** If `lambda_function.py` is inside a subfolder (e.g. `lambda-mongodb/lambda_function.py`), Lambda will throw `Unable to import module` on every invocation. Always zip from inside the folder, not from outside it.

3. Part 3: Create the Lambda Function

1. Go to **Lambda** → **Create function**
2. Select **Author from scratch**
3. Fill in:
   - Function name: `student-mongodb-api`
   - Runtime: **Python 3.12**
   - Region: **us-east-1**
4. Click **Create function**

  Upload the zip
  --------------

1. In the **Code** tab → **Upload from** → **.zip file**
2. Select `lambda-mongodb.zip`
3. Click **Save**


  Set environment variables
  -------------------------

1. Go to the **Configuration** tab → **Environment variables** → **Edit**
2. Add:
   - Key: `MONGO_URI`: Value: `<atlas-or-aws-mongodb-connection-uri>`
   - Key: `DB_NAME`: Value: `company`
3. Click **Save**

  Increase the timeout
  --------------------

MongoDB connections can be slow on cold start:

1. **Configuration** tab → **General configuration** → **Edit**
2. Set Timeout to **15 seconds**
3. Click **Save**

4. Part 4: Create the API Gateway

1. Go to **API Gateway** → **Create API** → **HTTP API** → **Build**
2. Add integration:
   - Type: **Lambda**
   - Function: `student-mongodb-api`
   - Payload format version: **2.0**
3. API name: `student-mongodb-api-gw`
4. Add routes:

   | Method | Path |
   |--------|------|
   | GET | `/employees` |
   | POST | `/employees` |

5. Click **Next** → **Next** → **Create**
6. Go to **Deploy** → **Stages** → click `$default` → copy the **Invoke URL**

5. Part 5: Seed Some Data

Before testing GET, add a couple of employees:

```bash
curl -X POST https://<your-invoke-url>/employees \
  -H "Content-Type: application/json" \
  -d '{"name": "Alice", "role": "Engineer"}'

curl -X POST https://<your-invoke-url>/employees \
  -H "Content-Type: application/json" \
  -d '{"name": "Bob", "role": "Designer"}'
```

6. Part 6: Test the API

   GET all employees
   -----------------

```bash
curl https://<your-invoke-url>/employees
```

Expected:
```json
{
  "employees": [
    {"name": "Alice", "role": "Engineer"},
    {"name": "Bob", "role": "Designer"}
  ]
}
```

  POST a new employee
  -------------------

```bash
curl -X POST https://<your-invoke-url>/employees \
  -H "Content-Type: application/json" \
  -d '{"name": "Carol", "role": "Manager"}'
```

  Test validation error
  ---------------------

```bash
curl -X POST https://<your-invoke-url>/employees \
  -H "Content-Type: application/json" \
  -d '{"name": "Dave"}'
```

Expected:
```json
{"error": "Missing 'name' or 'role'"}
```

7. Part 7: View Logs

1. Go to **Lambda** → `student-mongodb-api` → **Monitor** tab
2. Click **View CloudWatch logs**
3. Open the latest log stream: you'll see each request and any connection errors

What You Learned
----------------

| Concept | What happened |
|---------|--------------|
| Lambda + API Gateway backend | REST API endpoints are exposed by API Gateway and handled by Lambda |
| Lambda + MongoDB | Lambda connects to MongoDB using `pymongo` and a connection URI |
| Deployment package | Dependencies bundled as a zip: Lambda has no package manager |
| Environment variables | Secrets and config kept out of code |
| Cold start timeout | Initial DB connection can need a longer timeout than the default 3s |
| Serverless + stateful DB | Lambda is stateless while MongoDB (Atlas or AWS MongoDB) stores persistent state |

Cleanup
-------

```
1. API Gateway → student-mongodb-api-gw → Delete
2. Lambda → student-mongodb-api → Delete
3. Delete MongoDB resources you created (Atlas cluster or AWS MongoDB resources)
```
