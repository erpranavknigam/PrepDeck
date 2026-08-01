# PREP DECK - Project Structure

> Technology Stack
- .NET 8 Web API
- Entity Framework Core (Model First)
- SQL Server
- JWT Authentication
- React (Frontend)
- Clean Architecture
- AutoMapper
- FluentValidation
- Serilog
- Swagger / OpenAPI

---

# Solution Structure

```
PrepDeck.sln

src/
│
├── PrepDeck.Api
│
├── PrepDeck.Application
│
├── PrepDeck.Domain
│
├── PrepDeck.Infrastructure
│
└── PrepDeck.Shared

tests/

├── PrepDeck.UnitTests
│
└── PrepDeck.IntegrationTests
```

---

# 1. PrepDeck.Api

Contains only API related code.

Responsibilities

- Controllers
- Middleware
- Authentication Configuration
- Swagger
- Dependency Injection
- API Versioning
- Exception Handling
- Request Pipeline
- Health Checks

Structure

```
PrepDeck.Api
│
├── Controllers
│
│   ├── v1
│   │
│   ├── AuthController.cs
│   ├── UsersController.cs
│   ├── QuestionsController.cs
│   ├── DashboardController.cs
│   ├── QuizController.cs
│   └── ...
│
├── Middleware
│
│   ├── ExceptionMiddleware.cs
│   ├── RequestLoggingMiddleware.cs
│   └── RateLimitingMiddleware.cs
│
├── Filters
│
├── Extensions
│
├── Configuration
│
├── DependencyInjection
│
├── Properties
│
├── Program.cs
│
└── appsettings.json
```

---

# 2. PrepDeck.Application

Contains complete business logic.

No database code.

No EF Core.

No Controllers.

Structure

```
PrepDeck.Application
│
├── Features
│
│   ├── Authentication
│   │
│   ├── Commands
│   │
│   ├── Queries
│   │
│   ├── DTOs
│   │
│   ├── Validators
│   │
│   ├── Interfaces
│   │
│   └── Mapping
│
│
├── Common
│
│   ├── Exceptions
│   ├── Responses
│   ├── Constants
│   ├── Enums
│   ├── Helpers
│   └── Behaviors
│
└── DependencyInjection.cs
```

Example

```
Features

Authentication

    Commands

        Register

        Login

        ForgotPassword

        ResetPassword

    Queries

        GetCurrentUser

    DTOs

    Validators

Questions

Users

Dashboard

Quiz

Progress
```

Every feature remains isolated.

---

# 3. PrepDeck.Domain

Contains only business entities.

No EF Core configuration.

No database code.

Structure

```
PrepDeck.Domain

├── Entities

├── Enums

├── Interfaces

├── Common

└── Events
```

Example

```
Entities

User

Role

Permission

Question

Topic

Company

Quiz

Solution

Discussion

Hint

Submission

Bookmark
```

---

# 4. PrepDeck.Infrastructure

Contains everything related to database and external services.

Structure

```
PrepDeck.Infrastructure

├── Persistence
│
│   ├── Context
│   │
│   ├── Configurations
│   │
│   ├── Migrations
│   │
│   └── Seed
│
├── Repositories
│
├── Identity
│
├── Authentication
│
├── Email
│
├── Storage
│
├── Logging
│
├── Services
│
└── DependencyInjection.cs
```

Example

```
Persistence

ApplicationDbContext

Configurations

UserConfiguration

RoleConfiguration

QuestionConfiguration

TopicConfiguration

Migration

Seed

Admin User

Roles

Permissions
```

---

# 5. PrepDeck.Shared

Contains reusable classes.

Structure

```
PrepDeck.Shared

├── Constants

├── Enums

├── Models

├── Utilities

├── Extensions

└── Responses
```

---

# Tests

```
PrepDeck.UnitTests

Services

Validators

Controllers

Business Logic

--------------------------------

PrepDeck.IntegrationTests

Authentication

Questions

Users

Dashboard

Quiz
```

---

# Folder Naming Convention

Use Singular names.

Examples

```
User

Question

Topic

Company

Discussion

Quiz
```

Controllers

```
UsersController

QuestionsController

QuizController
```

DTO

```
RegisterUserRequest

RegisterUserResponse

UpdateProfileRequest

QuestionDto
```

Services

```
IUserService

UserService

IQuestionService

QuestionService
```

Repository

```
IUserRepository

UserRepository
```

---

# API Versioning

```
api/v1/auth/login

api/v1/auth/register

api/v1/questions

api/v1/users/profile
```

Future

```
api/v2/questions
```

---

# Configuration Files

```
appsettings.json

appsettings.Development.json

appsettings.Production.json
```

---

# Environment Variables

Never store

- JWT Secret
- Connection String
- SMTP Password
- API Keys

inside source code.

---

# Validation

Use

FluentValidation

Never validate inside controllers.

---

# Mapping

Use

AutoMapper

Never expose Entity directly.

Always use DTO.

---

# Logging

Use Serilog.

Log

- Errors
- Warnings
- Authentication
- Failed Login
- Slow Requests
- Unhandled Exceptions

Never log

- Password
- JWT
- Refresh Token

---

# Exception Handling

Use Global Exception Middleware.

Return standard response.

Example

```
{
    "success": false,
    "message": "Validation failed.",
    "errors": {
        "email": [
            "Email already exists."
        ]
    }
}
```

---

# Authentication

JWT Access Token

Refresh Token

Role Based Authorization

Policies

Claims

---

# Authorization

Roles

- Student

- Admin

Permissions

- ManageUsers

- ManageQuestions

- ManageQuiz

- ViewReports

Future roles can be added without code changes.

---

# Database

Approach

Model First

Entity Framework Core

Migration Based

Never edit production database manually.

---

# Auditing

Every auditable table should contain

```
CreatedOn

CreatedBy

UpdatedOn

UpdatedBy

CreatorIpAddress

UpdatorIpAddress
```

Soft delete where required

```
IsDeleted
```

---

# Common Response

Every API should return

```
{
    "success": true,
    "message": "...",
    "data": {}
}
```

Error

```
{
    "success": false,
    "message": "...",
    "errors": {}
}
```

---

# Coding Standards

- PascalCase for Classes
- camelCase for variables
- Async methods end with Async
- One class per file
- One responsibility per class
- Constructor Dependency Injection only
- No static helper classes unless necessary
- No business logic inside Controllers
- No SQL inside Controllers
- No Entity returned from APIs
- Nullable Reference Types enabled
- XML documentation for public APIs

---

# Future Scalability

Architecture supports

- Redis Cache
- Background Jobs (Hangfire)
- SignalR
- Azure Blob Storage
- AWS S3
- Docker
- Kubernetes
- CI/CD
- Microservices migration
- Message Queue (RabbitMQ/Azure Service Bus)

without major restructuring.

---

# Development Workflow

1. Update Requirements
2. Update API Design
3. Update Database Design
4. Review Database Relationships
5. Create Domain Models
6. Configure EF Core
7. Generate Migration
8. Update Database
9. Create DTOs
10. Create Validators
11. Implement Services
12. Implement Controllers
13. Unit Testing
14. Integration Testing
15. API Documentation