Chapter 05-B: Postman Testing with JWT
======================================

Goal
----

Build a working understanding of the following, independent of the language or framework the API is written in:

1. Token Capture: logging in from Postman and storing the returned JWT automatically.
2. Auth Inheritance: sending the token on every request without copying it by hand.
3. Role Simulation: testing role-restricted routes as different users.
4. Negative Testing: confirming that the API refuses access when it should.

Learning outcomes:

- Automate the authentication flow inside a Postman collection
- Reuse one token across a whole collection through variables and inherited authorization
- Verify 200, 401, and 403 responses for each role
- Explain the difference between 401 Unauthorized and 403 Forbidden

The instructions in this chapter are technology agnostic, because Postman works the same way against any backend. The Implementation Guidance section lists the few details that depend on the backend from Chapter 05-A.

Sample Prompts
--------------

Prompt 1: Generate a Postman collection for a JWT-secured API

Replace the placeholder in square brackets with your own details before using the prompt.

    You are an API testing specialist. I have a REST API secured with JWT and role-based
    access control, running at [BASE URL].

    Login:
    - POST /login returns a JSON body with the token in the access_token field

    Users:
    - admin / admin123 / role=admin
    - user / user123 / role=user

    Route access:
    - GET /employees → admin or user
    - POST /employees → admin only
    - PUT /employees/{id} → admin only
    - DELETE /employees/{id} → admin only

    Generate a Postman collection (v2.1 JSON) that I can import directly.

    Requirements:
    1. A collection variable base_url and a collection variable jwt_token
    2. Collection-level authorization set to Bearer Token using {{jwt_token}}
    3. A login request for each user, with a script that saves the token into jwt_token
    4. A folder for each role containing the requests that role should and should not
       be able to call
    5. A test script on every request that checks the expected status code:
       200 or 201 when allowed, 403 when the role is not allowed
    6. One request with no token and one with a malformed token, both expecting 401

    Keep the scripts short and add a comment explaining each one.

    At the end, explain in simple terms:
    - how the token gets from the login response into the other requests
    - the difference between 401 and 403

Sample Project Reference
------------------------

Project: Combined demo of a JWT-secured API backend and frontend

Link: <https://github.com/rohity294/RohitSingh_CogPractice/tree/combined-demo-jwt-backend-frontend>

Covers:

- Concepts related to adding API security
- JWT token concepts
- Authentication and authorization integrated using JWT
- A JWT-secured API backend
- A frontend configured to use the JWT-secured API backend
- A ready-to-import Postman collection for testing JWT using Postman

Concepts and Topics Covered
---------------------------

- Postman Auth Inheritance: inheriting bearer tokens across dynamic request hierarchies.
- Scripting: extracting dynamic tokens from login responses into collection variables.
- Role Simulation: testing access denials (401 Unauthorized and 403 Forbidden).

Module Roadmap and Tasks
------------------------

1. Token Capture Scripting

   Add a post-response script to the POST /login request. Postman scripts are written in JavaScript, whatever language the API itself uses:

       var jsonData = pm.response.json();
       pm.collectionVariables.set("jwt_token", jsonData.access_token);

2. Collection-Level Authentication

   - On the collection, set the authorization type to Bearer Token with the value {{jwt_token}}.
   - Leave every sub-folder and request on Inherit auth from parent, so they all send the token.

3. Security Test Matrix

   Execute test suites checking:

   - Valid login: access granted (200 OK).
   - CUSTOMER accessing Manager analytics: access denied (403 Forbidden).
   - Expired or malformed token: rejection (401 Unauthorized).

   Add a test script to each request so the expected outcome is checked automatically, for example:

       pm.test("Customer is denied access to manager analytics", function () {
           pm.response.to.have.status(403);
       });

Implementation Guidance
-----------------------

The Postman steps above are the same for every backend. Only the details below depend on the language used in Chapter 05-A. Match the token field name in the capture script to whatever your login endpoint actually returns.

A) Python

- Base URL: <http://127.0.0.1:8000> for a FastAPI app started with uvicorn.
- Login request body: JSON if you wrote your own login model. If the login route uses the FastAPI OAuth2PasswordRequestForm, send username and password as x-www-form-urlencoded form fields instead.
- Token field: access_token by FastAPI convention.

B) Java

- Base URL: <http://localhost:8080> for a Spring Boot app.
- Login request body: JSON matching your login request class.
- Token field: whatever your login response class names it, commonly token or accessToken.

C) C# .NET

- Base URL: the address printed in the console when the app starts with dotnet run.
- Login request body: JSON matching your login request model.
- Token field: whatever your login response names it; ASP.NET Core writes JSON property names in camelCase by default, so a Token property arrives as token.
- HTTPS: if the app uses the local development certificate and Postman reports a certificate error, trust the certificate with: dotnet dev-certs https --trust.
