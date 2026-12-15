Chapter 03: Database Concepts, MongoDB, Integrate with REST API Backend
======================================================================

Goal
----

Build a working understanding of the following, independent of any one programming language or framework:

1. Database Concepts: why data must outlive the running program, and how document databases differ from relational ones.
2. Document Modeling: designing collections and documents for banking data using document modeling best practices.
3. MongoDB: storing, querying, indexing, and aggregating data in a persistent NoSQL database (MongoDB or AWS DocumentDB).
4. Backend Integration: replacing the in-memory storage of the Chapter 02 REST API with the database, without changing the API itself.

Learning outcomes:

- Explain the difference between in-memory and persistent storage
- Model banking data as documents and decide when to embed and when to reference
- Connect a REST API backend to MongoDB through a driver or mapping library
- Create indexes that match the way the API queries the data
- Write aggregation pipelines that answer analytical questions

The instructions in this chapter are technology agnostic. Pick one language and follow the matching notes in the Implementation Guidance section. To install MongoDB locally, see the MongoDB Community Server Quick Start appendix in Chapter 02.

Understanding Key MongoDB Fundamentals
--------------------------------------

Before implementation, make sure these core concepts are clear:

1. Database, Collection, Document

   - A database contains collections.
   - A collection contains documents.
   - A document is a BSON object (JSON-like structure) with flexible fields.

2. BSON and ObjectId

   - MongoDB stores data as BSON (Binary JSON), which supports richer data types than plain JSON.
   - Every document has a unique `_id` field by default, often stored as an `ObjectId`.

3. Embedding vs Referencing

   - Embed related data when it is read together often and the size stays manageable.
   - Reference related data when it grows large, changes independently, or is reused across entities.

4. Querying and Filtering

   - MongoDB queries use field-based filters (e.g., branch code, status, date range).
   - Good query design starts from API access patterns, not from data shape alone.

5. Indexes and Performance

   - Indexes speed up reads and sorts but increase write cost and storage use.
   - Start with indexes for frequently filtered fields and unique business constraints.

6. Consistency and Atomicity

   - Single-document writes are atomic in MongoDB.
   - Multi-document transactions are available when strict cross-document consistency is required.

7. Replication and Availability

   - Replica sets provide high availability through primary-secondary architecture.
   - Applications write to primary and can read from primary or secondaries based on consistency needs.

8. Aggregation Pipeline

   - Aggregation processes data in stages (`$match`, `$group`, `$project`, etc.).
   - It is used for analytics such as branch-wise transfer summaries and trend reports.

9. Security Basics

   - Never hard-code credentials in source code.
   - Use least-privilege users, TLS-enabled connections, and environment-based configuration.

10. Data Lifecycle and Operations

   - Plan for backup/restore, schema evolution, and monitoring from day one.
   - Keep naming, field conventions, and validation rules consistent across teams.

Sample Prompts
--------------

Prompt 1: Replace in-memory storage with MongoDB

Replace the placeholder in square brackets with your chosen language and framework before using the prompt.

    You are a senior backend developer. I have a simple layered REST API written in
    [LANGUAGE AND WEB FRAMEWORK] with a Controller, a Service, and a Repository that
    stores customers in an in-memory collection.

    Goal:
    Replace the in-memory repository with one backed by MongoDB, for teaching purposes.

    Requirements:
    1. Change only the repository layer and the startup configuration
    2. Keep the controller, the service, and every endpoint URL exactly as they are
    3. Read the MongoDB connection string from configuration or an environment variable,
       never hard-code it
    4. Create the database client once at startup and reuse it for every request

    Data:
    - Database: bank_db
    - Collection: customers
    - Fields: name, email, branch_code, active, created_at
    - Use the MongoDB generated _id as the customer id and return it as a string

    Indexes:
    - A unique index on email
    - An index on branch_code

    Behavior:
    - Return 400 when the unique email index rejects a duplicate
    - Return 404 when the id does not exist or is not a valid id

    Constraints:
    - Keep code simple and readable
    - Add comments explaining how a request body becomes a document and how a document
      becomes a response
    - No authentication

    Also include:
    1. The dependency to add and how to install it
    2. Setup and run instructions, including how to set the connection string
    3. Sample curl commands that create, read, update, and delete a customer
    4. The mongosh commands to view the stored documents

    At the end, explain in simple terms:
    - what changed and what stayed the same, and why
    - what connection pooling is and why the client is created only once
    - what an index does and what it costs

Sample Project Reference
------------------------

Both projects are REST API backends implemented in Java with Spring Boot.

Project 1: REST API backend integrated with MongoDB on Atlas (collection-based database)

Link: <https://github.com/rohity294/RohitSingh_CogPractice/tree/SpringbootRESTApiBackend-With-DB-MongoDBCloudAtlas>

Project 2: REST API backend integrated with MySQL (relational database), for comparison

Link: <https://github.com/rohity294/RohitSingh_CogPractice/tree/SpringbootRESTApiBackend-With-DB-Mysql>

Concepts and Topics Covered
---------------------------

- Document Databases: collections, documents, and BSON or JSON storage.
- Relational vs Document Databases: tables, rows, and joins compared with collections, documents, and embedding.
- Schema Design: embedding vs referencing in banking (e.g., embedding recent transactions vs linking separate transaction histories).
- Database Driver or Mapping Library: the library your language uses to talk to MongoDB (see Implementation Guidance).
- Aggregation Pipelines: computing branch analytics and summaries.

Module Roadmap and Tasks
------------------------

1. Schema and Data Modeling

   - Define the MongoDB collections: users, accounts, transactions, branches.
   - Decide, for each relationship, whether to embed the related data or reference it by id.
   - Apply indexes on account_number, branch_code, and created_at for high-performance querying.

2. Database Driver Integration

   - Configure the database client with connection pooling, created once at startup.
   - Keep the connection string in configuration or an environment variable, not in source code.
   - Map incoming HTTP request bodies to MongoDB documents, and documents back to responses.
   - Replace the in-memory repository from Chapter 02 with a database-backed one, leaving the controllers and services unchanged.

3. Advanced Queries and Aggregations

   Write aggregation pipelines to address analytical requirements:

   - Calculate monthly branch-wise transfer volumes.
   - Find branches where the non-direct or contract staff ratio exceeds 20%.

Implementation Guidance
-----------------------

The roadmap above is the same for every language. The notes below map each step to the usual tools and constructs of three languages. Choose one and stay with it for the chapter.

A) Python

- Library: PyMongo, the official driver. Use its AsyncMongoClient for async FastAPI routes (Motor is the older async driver), or Beanie if you want an object-document mapper on top.
- Install: pip install pymongo.
- Connection: create one MongoClient at application startup and reuse it; it manages the connection pool itself.
- Configuration: read the connection string from an environment variable such as MONGODB_URI using os.environ.
- Mapping: convert a Pydantic model to a dict with model_dump before inserting; convert the ObjectId in _id to a string before returning it.
- Queries: insert_one, find_one, find, update_one, and delete_one on the collection.
- Indexes: create_index on the collection, with unique set to True where needed.
- Aggregation: pass a list of stage dicts to the collection's aggregate method.
- Money: store amounts as Decimal128 from the bson package, not float.
- Testing: pytest against a separate test database.

B) Java

- Library: Spring Data MongoDB, added with the Spring Boot MongoDB starter.
- Connection: Spring Boot creates and pools the client for you from the configured connection URI.
- Configuration: set the MongoDB URI property in application.properties, with its value supplied from an environment variable.
- Mapping: model classes marked with @Document, with the id field marked with @Id.
- Queries: repository interfaces that extend MongoRepository, using derived query methods such as findByBranchCode.
- Indexes: @Indexed on the field, with unique set to true where needed.
- Aggregation: MongoTemplate with the Aggregation class, or the @Aggregation annotation on a repository method.
- Money: use BigDecimal in the model and store it as Decimal128.
- Testing: JUnit 5 with @DataMongoTest, against a test database or Testcontainers.

C) C# .NET

- Library: the official MongoDB.Driver package.
- Install: dotnet add package MongoDB.Driver.
- Connection: register one MongoClient as a singleton in Program.cs and inject it; it manages the connection pool itself.
- Configuration: keep the connection string in appsettings.json for local use, and in an environment variable or user secrets for anything real.
- Mapping: plain model classes, with the id property marked with the BsonId and BsonRepresentation attributes so the ObjectId is exposed as a string.
- Queries: InsertOneAsync, Find, ReplaceOneAsync, and DeleteOneAsync on the typed collection, with filters built from Builders or lambda expressions.
- Indexes: Indexes.CreateOneAsync on the collection with a CreateIndexModel, and CreateIndexOptions with Unique set to true where needed.
- Aggregation: the fluent Aggregate method on the collection, or LINQ.
- Money: use the decimal type, marked to be stored as Decimal128.
- Testing: xUnit against a separate test database or Testcontainers.
