Chapter 05-A: Adding Security to the Backend: Authentication, Authorization, JWT and RBAC
=======================================================================================

Goal
----

Build a working understanding of the following, independent of any one programming language or framework:

1. Authentication: proving who the caller is, through registration, login, and safely stored passwords.
2. Authorization: deciding what an authenticated caller is allowed to do.
3. JSON Web Tokens (JWT): issuing a signed token at login and verifying it on every request.
4. Role-Based Access Control (RBAC): distinguishing between Customers, Tellers, Branch Managers, and Admins.

Learning outcomes:

- Understand common API security vulnerabilities
- Implement HTTP Basic and JWT authentication
- Protect routes with middleware
- Restrict endpoints by role and return the right status code when access is refused
- Store secrets safely (environment variables, not hardcoded)

The instructions in this chapter are technology agnostic. Pick one language and follow the matching notes in the Implementation Guidance section.

Sample Prompts
--------------

Replace the placeholder in square brackets with your chosen language and framework before using the prompts. Start with Prompt 1 to learn the idea of protected routes, then move to Prompt 2.

Prompt 1: HTTP Basic Authentication

    I have a beginner-friendly [LANGUAGE AND WEB FRAMEWORK] employee app with endpoints:
    GET /employees
    POST /employees
    GET /employees/{id}
    PUT /employees/{id}
    DELETE /employees/{id}

    Help me add HTTP Basic Authentication step by step.

    Requirements:
    1. Use the framework's built-in HTTP Basic support where it has one
    2. Hardcode two users:
       - admin / admin123 / role=admin
       - user / user123 / role=user
    3. Protect GET /employees so authenticated users can access it
    4. Protect POST, PUT, DELETE so only admin can access them
    5. Keep the code simple and beginner-friendly
    6. Explain every change
    7. Do not use database authentication yet
    8. Show the full updated code
    9. Show how to test in the interactive API docs, if available, and in Postman

Prompt 2: JWT Authentication with Roles

    I have a beginner [LANGUAGE AND WEB FRAMEWORK] Employee Management app and I want to
    upgrade it with JWT authentication for teaching purposes.

    Please modify the app so students can learn:
    1. login
    2. password verification
    3. JWT creation
    4. token validation
    5. role-based access control

    Requirements:
    - use the language and framework named above
    - smallest number of files the framework allows
    - hardcoded users only for now
    - admin and user role
    - JWT Bearer token auth
    - protect employee routes
    - beginner-friendly code and explanations

    Hardcoded users:
    - admin / admin123 / role=admin
    - user / user123 / role=user

    JWT requirements:
    - include username and role in token
    - include expiration
    - validate signature and expiration
    - return 401 for bad token/login
    - return 403 for insufficient role

    Route access:
    - GET /employees → admin or user
    - POST /employees → admin only
    - PUT /employees/{id} → admin only
    - DELETE /employees/{id} → admin only

    Output required:
    - dependency install commands
    - full code
    - run instructions
    - sample login curl
    - sample protected route curl
    - simple explanation of the JWT authentication flow

    Keep it simple enough for fresh graduate students to understand and maintain.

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

- Authentication: password hashing (bcrypt), login routes, access and refresh tokens.
- Authorization: Role-Based Access Control (RBAC).
- JWT: payload structure, signing key, token verification middleware.
- Status Codes: 401 when the caller is not authenticated, 403 when the caller is authenticated but not allowed.

Module Roadmap and Tasks
------------------------

1. Identity and Password Management

   - Implement secure user registration and login endpoints.
   - Store passwords using bcrypt salted hashing, never as plain text.

2. JWT Issuance and Verification Middleware

   - Issue a JWT upon successful authentication, containing the sub, email, and roles claims and an expiration time.
   - Intercept incoming requests and read the standard Authorization header, which carries the word Bearer followed by the token.
   - Reject requests with a missing, malformed, or expired token with 401.
   - Keep the signing key in an environment variable, not in source code.

3. Implement RBAC Rules

   Roles: CUSTOMER, TELLER, BRANCH_MANAGER, ADMIN.

   Restrict endpoints:

   - CUSTOMER: can view only their own accounts and execute transfers.
   - TELLER: can deposit and withdraw on behalf of customers.
   - BRANCH_MANAGER: can view branch performance metadata and staff metrics.
   - ADMIN: can manage users, roles, and branches.

   Return 403 when an authenticated user calls an endpoint their role does not allow.

Implementation Guidance
-----------------------

The roadmap above is the same for every language. The notes below map each step to the usual tools and constructs of three languages. Choose one and stay with it for the chapter.

A) Python

- Framework support: the fastapi.security module.
- HTTP Basic (Prompt 1): HTTPBasic and HTTPBasicCredentials, received in a route through Depends.
- Password hashing: the bcrypt package.
- JWT library: PyJWT, installed with: pip install pyjwt. Create tokens with jwt.encode and verify them with jwt.decode.
- Expiration: add an exp claim built from the current time plus a timedelta.
- Token verification: a dependency function that reads the token with HTTPBearer or OAuth2PasswordBearer, decodes it, and returns the current user.
- RBAC: a second dependency that checks the user's role and is added to each protected route with Depends.
- Errors: raise HTTPException with 401 for a bad token or login and 403 for an insufficient role.
- Secrets: read the signing key from an environment variable using os.environ.

B) Java

- Framework support: Spring Security, added with the Spring Boot security starter.
- HTTP Basic (Prompt 1): enable httpBasic in the SecurityFilterChain configuration, with users defined in an in-memory user details service.
- Password hashing: BCryptPasswordEncoder.
- JWT library: JJWT (the io.jsonwebtoken library), or the Spring Security OAuth2 resource server support.
- Expiration: set the expiration date when building the token.
- Token verification: a filter that extends OncePerRequestFilter, validates the token, and places the user in the SecurityContext; configure sessions as stateless.
- RBAC: @PreAuthorize with hasRole on controller methods (enabled by @EnableMethodSecurity), or hasRole rules on request matchers in the SecurityFilterChain.
- Errors: Spring Security returns 401 and 403 for you once the filter chain is configured.
- Secrets: define the signing key property in application.properties, with its value supplied from an environment variable.

C) C# .NET

- Framework support: ASP.NET Core authentication and authorization middleware, with the Microsoft.AspNetCore.Authentication.JwtBearer package.
- HTTP Basic (Prompt 1): there is no built-in Basic handler; write a small custom AuthenticationHandler.
- Password hashing: the BCrypt.Net-Next package, or the PasswordHasher class from ASP.NET Core Identity.
- JWT library: JwtSecurityTokenHandler with a SymmetricSecurityKey to create tokens.
- Expiration: set the expires value when creating the token.
- Token verification: call AddAuthentication and AddJwtBearer in Program.cs with TokenValidationParameters, then UseAuthentication followed by UseAuthorization.
- RBAC: the Authorize attribute with its Roles property on controllers or methods; put the role in the token as a role claim.
- Errors: the middleware returns 401 and 403 for you once it is configured.
- Secrets: keep the signing key in user secrets for local use and in an environment variable for anything real.
