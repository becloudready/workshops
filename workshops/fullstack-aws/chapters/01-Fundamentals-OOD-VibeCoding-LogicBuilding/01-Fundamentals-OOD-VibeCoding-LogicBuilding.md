Chapter 01: Fundamentals, OOD, Vibe Coding and Logic Building
=============================================================

Goal
----

Build a working understanding of the following, independent of any one programming language or framework:

1. Object-Oriented Programming: core Object-Oriented Design (OOD) principles, applied to banking entities.
2. Logical Thinking: breaking a problem down into entities, rules, and flows before writing code.
3. Core Programming Logic: implementing and validating business rules in code.
4. AI-Assisted Coding ("Vibe Coding"): using AI assistants to build real software, not just generate snippets, by driving full application development through structured prompting.

Learning outcomes:

- Understand what "vibe coding" means in a professional context
- Write effective prompts that produce working, structured code
- Build a basic web API from scratch using AI assistance
- Know when to guide the AI vs. when to trust its output

The instructions in this chapter are technology agnostic. Pick one language and follow the matching notes in the Implementation Guidance section at the end.

Sample Prompts
--------------

Prompt 1: Starter web API ("Hello World + Users API")

Replace the placeholder in square brackets with your chosen language and framework before using the prompt.

    You are a senior software developer. Generate a very simple, beginner-friendly web API
    using [LANGUAGE AND WEB FRAMEWORK].

    Goal:
    Build a minimal "Hello World + Users API" app for teaching purposes.

    Requirements:
    1. Use the language and framework named above
    2. Do NOT use a real database (use an in-memory list for simplicity)
    3. Keep everything in a single source file, or the smallest number of files the framework allows

    Features:
    1. GET / → returns "Hello World"
    2. POST /users → create a user
    3. GET /users → list all users

    User object:
    - id (auto-increment)
    - name
    - email

    Constraints:
    - Keep code extremely simple and readable
    - Add comments explaining each part
    - No authentication, no hashing, no environment variables
    - No complex structure, no unnecessary files

    Also include:
    1. The dependency or project file the framework needs

    2. Step-by-step setup instructions:
       - Install the required tooling
       - Create the project folder
       - Install dependencies

    3. Instructions to run the app:
       - Command to start the app
       - How to access it in a browser
       - How to access interactive API documentation, if the framework provides it

    4. Sample curl commands:
       - create user (POST /users)
       - list users (GET /users)

    5. Example request JSON
    6. Example response JSON

    At the end, explain in simple terms:
    - how POST /users works
    - where the data is stored
    - why this is not production-ready (no database, no persistence)

Sample Project Reference
------------------------

Project: Bank App Console with Programming Logic and OOD

Link: <https://github.com/rohity294/RohitSingh_CogPractice/tree/bankapp-console>

Concepts and Topics Covered
---------------------------

- Object-Oriented Programming (OOP): classes, objects, inheritance, encapsulation, polymorphism.
- Domain Modeling: designing models for Bank, Account (Savings/Checking), Customer, Transaction, and Branch.
- Business Logic and Validation: enforcing rules (e.g., minimum balance requirements, transfer limits, non-negative deposits).
- Vibe Coding Workflow: prompt engineering for code scaffolding, rapid prototyping, and algorithmic problem-solving.

Module Roadmap and Tasks
------------------------

1. Banking Domain Analysis

   Identify the entities:

   - Customer: ID, Name, Email, Accounts list, Branch ID.
   - Account: Account Number, Type (Checking/Savings), Balance, Owner ID.
   - Transaction: ID, From Account, To Account, Amount, Timestamp, Type (Deposit/Withdrawal/Transfer).
   - Branch: Branch Code, Location, Manager ID, Staff list.

2. Implement OOP Models

   Create a base type and specialized types:

   - Account, the base type, with operations to deposit, withdraw, and get the balance.
   - Savings Account, extending Account, with minimum balance enforcement.
   - Checking Account, extending Account, with overdraft limit logic.

   Keep the balance private to the account so it can only change through deposit and withdraw.

3. Implement Business Logic Rules

   Build logic to answer domain questions:

   - Which accounts belong to a specific branch?
   - What is the total transaction volume for a branch per month?
   - Which branches have a staff-to-manager ratio over a specified limit?

   Reject invalid operations (negative amounts, insufficient funds, limit breaches) with a clear error rather than silently ignoring them.

4. Logic Building and Vibe Coding Exercises

   - Use an AI coding assistant to generate edge-case validation scenarios (e.g., concurrent withdrawal handling logic, negative inputs).
   - Refactor auto-generated code to adhere to clean code principles.
   - Write automated tests for the business rules and run them after every change.

Implementation Guidance
-----------------------

The roadmap above is the same for every language. The notes below map each step to the usual tools and constructs of three languages. Choose one and stay with it for the chapter.

A) Python

- Setup: install Python 3.10 or later. Create a virtual environment with: python -m venv venv, activate it, and install packages with pip.
- Project layout: one module per entity or one models module; run the console app with: python main.py.
- Naming: PascalCase for classes, snake_case for functions and variables.
- Base type and inheritance: make Account an abstract base class using the abc module; SavingsAccount and CheckingAccount inherit from it and override withdraw.
- Encapsulation: store the balance in an attribute with a leading underscore and expose it through a read-only property.
- Money: use Decimal from the decimal module, not float.
- Fixed sets of values: use Enum for account type and transaction type.
- Errors: raise ValueError or a custom exception class for rule violations.
- Collections and dates: list and dict for storage; datetime for timestamps.
- Console input and output: input and print.
- Testing: pytest.
- Web API for the sample prompt: FastAPI, started with: uvicorn main:app --reload. The app runs at <http://127.0.0.1:8000> with interactive docs at <http://127.0.0.1:8000/docs>.

B) Java

- Setup: install JDK 17 or later and a build tool, Maven or Gradle.
- Project layout: one public class per file, grouped in packages (for example model, service); run the console app from a class with a main method.
- Naming: PascalCase for classes, camelCase for methods and variables.
- Base type and inheritance: declare Account as an abstract class; SavingsAccount and CheckingAccount use extends and override withdraw.
- Encapsulation: private fields with public getter methods; no setter for the balance.
- Money: use BigDecimal, not double.
- Fixed sets of values: use enum for account type and transaction type.
- Errors: throw IllegalArgumentException or a custom exception class for rule violations.
- Collections and dates: List and Map from java.util for storage; LocalDateTime for timestamps.
- Console input and output: Scanner and System.out.println.
- Testing: JUnit 5.
- Web API for the sample prompt: Spring Boot with the Spring Web dependency, started with: mvn spring-boot:run. The app runs at <http://localhost:8080>.

C) C# .NET

- Setup: install the .NET SDK, version 8 or later.
- Project layout: create a console project with: dotnet new console -n BankApp, keep one class per file, and run it with: dotnet run.
- Naming: PascalCase for classes, methods, and properties; camelCase for local variables.
- Base type and inheritance: declare Account as an abstract class with a virtual Withdraw method; SavingsAccount and CheckingAccount inherit from it and override Withdraw.
- Encapsulation: expose the balance as a property with a private setter.
- Money: use the decimal type, not double.
- Fixed sets of values: use enum for account type and transaction type.
- Errors: throw ArgumentException or InvalidOperationException, or a custom exception class, for rule violations.
- Collections and dates: the generic List and Dictionary collections for storage; DateTime for timestamps.
- Console input and output: Console.ReadLine and Console.WriteLine.
- Testing: xUnit, created with: dotnet new xunit and run with: dotnet test.
- Web API for the sample prompt: ASP.NET Core minimal API, created with: dotnet new webapi and started with: dotnet run. The URL and port are printed in the console at startup.
