Chapter 04: Testing, Unit Testing, API Testing with Postman
==========================================================

Goal
----

Build a working understanding of the following, independent of any one programming language or framework:

1. Unit Testing: automated tests that prove the business logic is correct and stays correct.
2. Mocking: isolating the service layer from the database so tests are fast and repeatable.
3. API Testing with Postman: manual and automated verification of the running API through collections, environment variables, and test scripts.
4. Test-Driven Development (TDD): writing the test first, then the code that makes it pass.

Together these ensure service reliability, error resilience, and correct logic enforcement.

Learning outcomes:

- Understand the TDD cycle: Red, Green, Refactor
- Write unit and integration tests for a REST API
- Use AI to generate tests first and the implementation second
- Verify status codes, response schemas, and payloads with Postman
- Know why tests matter before shipping to production

The instructions in this chapter are technology agnostic. Pick one language and follow the matching notes in the Implementation Guidance section.

Sample Prompts
--------------

When using AI in this chapter, follow one rule: do not ask the AI to only write the feature. Ask it to write the test first.

Replace the placeholders in square brackets with your chosen language, framework, and test framework before using the prompts.

Prompt 1: Write the tests first

    Write [TEST FRAMEWORK] test cases first for my [LANGUAGE AND WEB FRAMEWORK] employee app.

    I want to add:
    1. filter by department
    2. duplicate email validation
    3. employee summary endpoint

    Keep tests beginner-friendly.
    Explain what each test is checking.
    Do not write the feature code yet.

Prompt 2: Implement after the tests fail

    Now implement only the code needed to make these tests pass.
    Keep the code simple and readable.
    Explain what changed.

Sample Project Reference
------------------------

Project: REST API built with the TDD approach

Link: <https://github.com/rohity294/RohitSingh_CogPractice/tree/WithTddDemo>

Covers: test cases, assertions, unit testing, business layer test coverage, and test runners.

Concepts and Topics Covered
---------------------------

- Unit Testing: the standard test framework for your chosen language (see Implementation Guidance).
- API Testing: Postman collections, environment variables, pre-request scripts, and tests or assertions.
- Mocking: isolation of service layers from database calls.
- Test-Driven Development: the Red, Green, Refactor cycle.

Module Roadmap and Tasks
------------------------

1. Unit Testing Banking Logic

   Write unit tests for core financial logic:

   - Test overdraft protection logic.
   - Test transfer failure scenarios (insufficient funds, negative amounts).
   - Mock the database repositories during service layer unit tests.

2. Postman Collection Setup

   - Build a structured Postman collection named Bank System API Suite.
   - Create the environment variables {{base_url}}, {{customer_id}}, and {{account_number}}.

3. Postman Test Scripts

   Write tests verifying HTTP status codes, response schemas, and payloads. Postman test scripts are written in JavaScript, whatever language the API itself uses:

       pm.test("Status code is 201 Created", function () {
           pm.response.to.have.status(201);
       });

       pm.test("Response contains the new customer id", function () {
           const body = pm.response.json();
           pm.expect(body).to.have.property("id");
           pm.environment.set("customer_id", body.id);
       });

   The second test saves the new id into {{customer_id}}, so later requests in the collection can use it.

Implementation Guidance
-----------------------

The roadmap above is the same for every language. The notes below map each step to the usual tools and constructs of three languages. Choose one and stay with it for the chapter. Postman works the same way for all three.

A) Python

- Test framework: pytest (unittest, from the standard library, is an alternative).
- Layout: test files named test_ followed by the module name, containing functions whose names start with test_.
- Assertions: the plain assert statement; pytest.raises to check that an error is raised.
- Setup: pytest fixtures for shared test data.
- Mocking: Mock and patch from unittest.mock, or pass a fake repository object into the service.
- API-level tests: the FastAPI TestClient, which calls the endpoints without starting a server.
- Run: pytest, or pytest -v for one line per test.
- Coverage: install pytest-cov and run: pytest --cov.

B) Java

- Test framework: JUnit 5.
- Layout: test classes under src/test/java, named after the class under test with a Test suffix; test methods marked with @Test.
- Assertions: assertEquals and assertTrue; assertThrows to check that an exception is thrown.
- Setup: a method marked with @BeforeEach for shared test data.
- Mocking: Mockito, with @Mock for the repository, @InjectMocks for the service, and when followed by thenReturn to define behavior.
- API-level tests: MockMvc with @WebMvcTest, which calls the controllers without starting a server.
- Run: mvn test.
- Coverage: the JaCoCo plugin.

C) C# .NET

- Test framework: xUnit.
- Layout: a separate test project created with: dotnet new xunit, referencing the main project with: dotnet add reference; test methods marked with the Fact attribute, or Theory for several inputs.
- Assertions: Assert.Equal and Assert.True; Assert.Throws to check that an exception is thrown.
- Setup: the test class constructor for shared test data.
- Mocking: Moq, creating a Mock of the repository interface, with Setup and Returns to define behavior and Verify to check calls.
- API-level tests: WebApplicationFactory from the Microsoft.AspNetCore.Mvc.Testing package, which hosts the API in memory.
- Run: dotnet test.
- Coverage: dotnet test --collect:"XPlat Code Coverage".

Optional Extra Lab: TDD on the Employee API
-------------------------------------------

Objective: extend your existing Employee Management API using the TDD cycle:

1. Write a test
2. Run the test
3. See it fail
4. Write the code
5. Run the test again
6. Refactor if needed

Starting point: you already have GET /employees, POST /employees, GET /employees/{id}, PUT /employees/{id}, and DELETE /employees/{id}, on a simple in-memory or MongoDB-backed employee app.

TDD rule for this lab, for every new feature:

1. Write the test first
2. Run the test and confirm it fails
3. Implement the feature
4. Run the tests again
5. Clean up the code if needed

Features to add:

1. Filter Employees by Department

   API: GET /employees?department=IT

   Expected behavior:

   - Return only employees from the given department
   - If no employees match, return an empty list

   Test ideas:

   - department exists
   - department does not exist
   - multiple employees in the same department

2. Search Employees by Name

   API: GET /employees?name=John

   Expected behavior:

   - Return matching employees
   - Partial match is a bonus
   - Case-insensitive match is a bonus

   Test ideas:

   - exact name match
   - no match found
   - optional: partial name match

3. Prevent Duplicate Email

   Rule: two employees cannot have the same email.

   Expected behavior:

   - If a duplicate email is submitted, return an error
   - Suggested status code: 400

   Test ideas:

   - create the first employee with an email
   - create a second employee with the same email
   - verify the second request fails

4. Validate Required Fields

   Rule: an employee must have name, email, role, and department.

   Expected behavior:

   - A missing field returns 400 or a validation error

   Test ideas:

   - missing name
   - missing email
   - missing role
   - missing department

5. Employee Summary Endpoint

   API: GET /employees/summary

   Expected response example:

       {
         "total_employees": 5,
         "departments": ["IT", "HR", "Finance"]
       }

   Test ideas:

   - returns the correct total count
   - returns a unique department list

Example TDD workflow, for the duplicate email check:

1. Write a test named after the behavior, for example: create employee with duplicate email is rejected
2. Run the test: it fails
3. Add the logic: check whether the email already exists
4. Run the test again: it passes

Recommended tools: the test framework and API-level test client listed for your language in the Implementation Guidance section, kept in a dedicated test file or test project.

Minimum required work, for each student or team:

- 3 new features
- test cases for each feature
- proof that the tests failed before the code was added
- proof that the tests passed after implementation

Deliverables:

1. Updated application code
2. The test file or test project
3. Screenshot or terminal output showing failing tests first and passing tests later
4. A short note answering: which features did you add, which test did you write first, and what bug or failure did the test catch?
