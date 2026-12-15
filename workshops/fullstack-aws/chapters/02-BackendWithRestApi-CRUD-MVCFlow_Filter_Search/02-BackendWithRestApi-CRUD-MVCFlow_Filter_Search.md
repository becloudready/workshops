Chapter 02: Backend with REST API, CRUD, MVC Flow, Filter and Search
====================================================================

Goal
----

Build a working understanding of the following, independent of any one programming language or framework:

1. REST API Design: resources, HTTP methods, status codes, and request and response bodies.
2. CRUD Operations: creating, reading, updating, and deleting Customers, Accounts, Branches, and Transactions for the Bank Management System.
3. MVC Flow: a modular backend built with the Model-View-Controller (MVC) or Layered Architecture pattern, where each request flows from controller to service to data layer.
4. Filter and Search: narrowing list results with query parameters.

Learning outcomes:

- Build a RESTful CRUD API
- Separate request handling, business logic, and data access into layers
- Add filtering and search to list endpoints
- Understand the difference between in-memory and persistent storage
- Model data for a document database and connect a backend to MongoDB (optional head start for Chapter 03)

The instructions in this chapter are technology agnostic. Pick one language and follow the matching notes in the Implementation Guidance section.

Sample Prompts
--------------

Prompt 1: Layered CRUD API for the Bank Management System

Replace the placeholder in square brackets with your chosen language and framework before using the prompt.

    You are a senior backend developer. Generate a simple, beginner-friendly REST API
    using [LANGUAGE AND WEB FRAMEWORK].

    Goal:
    Build a Customers API for a Bank Management System, for teaching purposes.

    Architecture:
    Use a layered (MVC style) structure with three clearly separated parts:
    1. Controller: receives HTTP requests and returns HTTP responses, no business logic
    2. Service: business rules and validation
    3. Repository: data storage, using an in-memory collection (no real database)

    Endpoints:
    1. POST /api/v1/customers → create a customer
    2. GET /api/v1/customers → list customers
    3. GET /api/v1/customers/{id} → get one customer
    4. PUT /api/v1/customers/{id} → update a customer
    5. DELETE /api/v1/customers/{id} → deactivate a customer

    Customer object:
    - id (auto-increment)
    - name
    - email
    - branch_id
    - active

    Filter and search:
    - GET /api/v1/customers?branch_id=123 → filter by branch
    - GET /api/v1/customers?name=John → search by name, case-insensitive, partial match

    Validation and status codes:
    - 201 when a customer is created, 200 for successful reads and updates
    - 400 for an empty name, an invalid email, or a duplicate email
    - 404 when the customer id does not exist

    Constraints:
    - Keep code simple and readable
    - Add comments explaining each layer and how a request flows through them
    - No authentication, no database

    Also include:
    1. Setup and run instructions
    2. Sample curl commands for every endpoint
    3. Example request and response JSON

    At the end, explain in simple terms:
    - what each layer is responsible for
    - how a request travels from the controller to the repository and back
    - what would change if the in-memory collection were replaced by a database

Sample Project Reference
------------------------

Project: Bank App Backend API with MVC (implemented in Java with Spring Boot)

Link: <https://github.com/rohity294/RohitSingh_CogPractice/tree/bankapp-Java-Springboot-Backend-API-MVC>

Covers: REST API, MVC, backend, and the constructor and dependency injection patterns.

Concepts and Topics Covered
---------------------------

- Framework: a web framework for your chosen language (see Implementation Guidance).
- Architecture: Controller or Router, then Service or Logic, then Repository or Data layer.
- REST Constraints: HTTP methods (GET, POST, PUT, DELETE) and status codes (200, 201, 400, 404, 500).
- CRUD Operations: managing Customers, Accounts, Branches, and Transactions.
- Dependency Injection: giving each layer the layer below it through its constructor, rather than creating it internally.

Module Roadmap and Tasks
------------------------

1. Project Architecture Setup

   Set up a directory layout that separates the layers:

       app/
           controllers/    API routes and request handling
           services/       business and domain logic
           models/         in-memory or database schemas
           entry point     application startup

2. Implement Core Banking CRUD Endpoints

   Customer endpoints:

   - POST /api/v1/customers (create customer profile)
   - GET /api/v1/customers (list customers)
   - GET /api/v1/customers/{id} (get customer details)
   - PUT /api/v1/customers/{id} (update info)
   - DELETE /api/v1/customers/{id} (deactivate the customer)

   Account and transaction endpoints:

   - POST /api/v1/accounts (open new account)
   - POST /api/v1/transactions/transfer (process money transfer)

3. Filtering and Search Capabilities

   Implement query parameter filtering:

   - GET /api/v1/accounts?branch_id=123&min_balance=1000
   - GET /api/v1/transactions?start_date=2026-01-01&type=TRANSFER

   Every filter is optional. With no query parameters, the endpoint returns the full list.

4. Validation and Error Handling

   Return the right status code for each outcome:

   - 200 for a successful read, update, or delete
   - 201 for a successful create
   - 400 for invalid input (empty name, invalid email, duplicate email, negative amount)
   - 404 when the requested record does not exist
   - 500 only for unexpected server errors

Implementation Guidance
-----------------------

The roadmap above is the same for every language. The notes below map each step to the usual tools and constructs of three languages. Choose one and stay with it for the chapter.

A) Python

- Framework: FastAPI (Flask is an alternative).
- Project layout: an app package with controllers, services, and models folders, and main.py as the entry point.
- Controllers: one APIRouter per resource, registered in main.py with include_router.
- Models and validation: Pydantic models for request and response bodies; invalid input is rejected automatically.
- Services and dependency injection: plain classes for services and repositories, passed to route functions with Depends.
- Status codes and errors: set status_code on the route for 201; raise HTTPException for 400 and 404.
- Path and query parameters: declare them as function parameters; give query parameters a default of None to make them optional.
- In-memory storage: a dict keyed by id.
- Run: uvicorn app.main:app --reload. The app runs at <http://127.0.0.1:8000> with interactive docs at <http://127.0.0.1:8000/docs>.
- Testing: pytest with the FastAPI TestClient.

B) Java

- Framework: Spring Boot with the Spring Web dependency.
- Project layout: controller, service, repository, and model packages, with the main application class as the entry point.
- Controllers: classes marked with @RestController and @RequestMapping; methods marked with @GetMapping, @PostMapping, @PutMapping, and @DeleteMapping.
- Models and validation: plain classes or records for request and response bodies; add the Spring Boot validation starter and use @Valid with @NotBlank and @Email.
- Services and dependency injection: classes marked with @Service and @Repository, received through constructor injection.
- Status codes and errors: return ResponseEntity to set the status; throw ResponseStatusException or handle exceptions centrally with @RestControllerAdvice.
- Path and query parameters: @PathVariable for the id; @RequestParam with required set to false for optional filters.
- In-memory storage: a ConcurrentHashMap keyed by id.
- Run: mvn spring-boot:run. The app runs at <http://localhost:8080>.
- Testing: JUnit 5 with MockMvc.

C) C# .NET

- Framework: ASP.NET Core Web API with controllers.
- Project layout: create the project with: dotnet new webapi --use-controllers, then use Controllers, Services, and Models folders, with Program.cs as the entry point.
- Controllers: classes that inherit from ControllerBase and carry the ApiController and Route attributes; methods carry the HttpGet, HttpPost, HttpPut, and HttpDelete attributes.
- Models and validation: classes or records for request and response bodies; use the Required and EmailAddress data annotations, which the ApiController attribute turns into automatic 400 responses.
- Services and dependency injection: register services in Program.cs with builder.Services (AddSingleton for an in-memory store, AddScoped otherwise) and receive them through constructor injection.
- Status codes and errors: return Ok, CreatedAtAction, BadRequest, or NotFound from the controller method.
- Path and query parameters: the id comes from the route template; optional filters are nullable method parameters marked with FromQuery.
- In-memory storage: a ConcurrentDictionary keyed by id.
- Run: dotnet run. The URL and port are printed in the console at startup.
- Testing: xUnit with WebApplicationFactory.

Optional Extra Lab: Employee Database API
-----------------------------------------

Lab goal: take the web API you built in Chapter 01 and modify it so it works as an Employee Database application instead of a generic users app.

By the end of this lab, you should be able to:

- rename and reshape an existing API
- connect the app to employee-style data
- add a few useful features
- understand what changed and why

Scenario: you already built a simple app with GET /, POST /users, and GET /users. Now turn it into a small Employee Database API for a company.

Starting point: your existing Chapter 01 app, with an in-memory list and basic user create and list functionality.

New employee data model:

    {
      "id": 1,
      "name": "John Doe",
      "email": "john@test.com",
      "role": "Engineer",
      "department": "IT"
    }

Lab tasks:

1. Rename the App Concepts

   Update the app from users to employees:

   - POST /users becomes POST /employees
   - GET /users becomes GET /employees

   Also update variable names, comments, sample data, and messages in responses.

2. Update the Data Structure

   The old app had id, name, and email. Add role and department, so each employee contains id, name, email, role, and department.

3. Add New Features

   - Get employee by ID: GET /employees/{id}. Return the matching employee, or an error if not found.
   - Update employee: PUT /employees/{id}. Allow updates to name, email, role, and department.
   - Delete employee: DELETE /employees/{id}. Remove the employee from the list and return a success message, or an error if not found.

4. Add Basic Error Handling

   - Employee not found: 404
   - Empty name: 400
   - Invalid email: 400
   - Duplicate email: 400

5. Add a Simple Search or Filter Feature

   Add at least one of these:

   - Filter by department: GET /employees?department=IT
   - Filter by role: GET /employees?role=Engineer
   - Search by name: GET /employees?name=John

Suggested starter sample data:

    [
      {"id": 1, "name": "John Doe", "email": "john@test.com", "role": "Engineer", "department": "IT"},
      {"id": 2, "name": "Sarah Lee", "email": "sarah@test.com", "role": "Manager", "department": "HR"},
      {"id": 3, "name": "Mike Ross", "email": "mike@test.com", "role": "Analyst", "department": "Finance"}
    ]

Suggested API list for the final app:

- GET / (Hello World)
- POST /employees (create employee)
- GET /employees (list employees)
- GET /employees/{id} (get one employee)
- PUT /employees/{id} (update employee)
- DELETE /employees/{id} (delete employee)

Deliverables:

1. Updated source code
2. Updated dependency or project file
3. At least 5 sample employee records
4. Screenshots from the browser or interactive API docs, and from Postman or curl
5. A short explanation of what you changed, what feature you added, and what error handling you implemented

Lab rules:

- Reuse your old app instead of starting from scratch
- You may use AI to help generate code
- You must understand every change you make
- Be ready to explain where data is stored, how an employee is found by id, how validation works, and how errors are returned

Bonus tasks:

- Add a department filter
- Add a role filter
- Add response messages
- Add 2 to 3 validation rules
- Move sample data into a separate file

Appendix: MongoDB Community Server Quick Start
----------------------------------------------

This appendix is a head start for Chapter 03, where the API is connected to a database. It is not needed for the in-memory work in this chapter.

Windows:

1. Download the installer from <https://www.mongodb.com/try/download/community>
2. Run the installer and choose Complete Install, with MongoDB installed as a Service
3. Verify the installation:

       mongosh

4. Start MongoDB, if it did not start automatically:

       net start MongoDB

macOS (Homebrew):

1. Install:

       brew tap mongodb/brew
       brew install mongodb-community

2. Start MongoDB:

       brew services start mongodb-community

3. Connect:

       mongosh

Linux (Ubuntu or Debian):

1. Install:

       sudo apt update
       sudo apt install -y mongodb

2. Start MongoDB:

       sudo systemctl start mongodb

3. Enable on boot:

       sudo systemctl enable mongodb

4. Connect:

       mongosh

Common commands inside mongosh:

Create or switch database:

    use company_db

Insert an employee:

    db.employees.insertOne({
      name: "John Doe",
      email: "john@test.com",
      role: "Engineer",
      department: "IT"
    })

View data:

    db.employees.find().pretty()

Update:

    db.employees.updateOne(
      { name: "John Doe" },
      { $set: { role: "Senior Engineer" } }
    )

Delete:

    db.employees.deleteOne({ name: "John Doe" })
