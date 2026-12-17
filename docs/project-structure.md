# OluBitsFinOps — Project Structure and Namespace Conventions

## Purpose

This document defines the initial internal organization of the OluBitsFinOps solution.

The objective is to maintain clear responsibilities, consistent namespaces, and a structure that can evolve as business features are implemented.

## Solution Structure

```text
OluBitsFinOps/
├── docs/
│   ├── git-workflow.md
│   └── project-structure.md
├── src/
│   ├── OluBitsFinOps.Domain/
│   │   └── Entities/              (planned)
│   ├── OluBitsFinOps.Application/
│   │   ├── Interfaces/            (planned)
│   │   └── Services/              (planned)
│   ├── OluBitsFinOps.Infrastructure/
│   │   └── Persistence/           (planned)
│   └── OlubitsFinOps.Api/
│       └── Controllers/           (existing)
└── OluBitsFinOps.slnx
```

Planned folders will be introduced when their first meaningful implementation files are created.

## Project Responsibilities

### Domain

Contains core business entities, business rules, and domain behaviour.

Domain must remain independent of the other solution projects.

### Application

Contains application use cases, orchestration logic, and abstractions required by application workflows.

Application may reference Domain but must not reference Infrastructure.

### Infrastructure

Contains technical implementations such as database persistence and external service integrations.

Infrastructure may reference Application and Domain.

### API

Contains HTTP endpoints, request handling, and dependency injection configuration.

API references Application and Infrastructure.

## Namespace Conventions

Namespaces should follow the project name and logical folder structure.

Examples:

- `OluBitsFinOps.Domain.Entities`
- `OluBitsFinOps.Application.Interfaces`
- `OluBitsFinOps.Application.Services`
- `OluBitsFinOps.Infrastructure.Persistence`
- `OlubitsFinOps.Api.Controllers`

Namespaces are logical identifiers and are not required by C# to match physical folders. We follow this convention for consistency and maintainability.

## Design Guidelines

1. Avoid creating folders or abstractions without a clear responsibility.
2. Keep core business rules inside Domain.
3. Keep application use-case coordination inside Application.
4. Keep persistence and external technology implementations inside Infrastructure.
5. Keep controllers focused on HTTP concerns and delegation to Application.
6. Avoid introducing unnecessary complexity before it is justified by actual requirements.
7. Revisit the structure as the application grows, including the possibility of feature-based organization.

## Architectural Boundaries

The intended project reference relationships are:

- Domain → No project references
- Application → Domain
- Infrastructure → Application and Domain
- API → Application and Infrastructure

These boundaries were established in Task 15.

Automated architectural enforcement may be introduced as part of the testing and quality strategy.


## API and Layer Responsibility Conventions

### Controllers

Controllers are responsible for:

- Receiving and handling HTTP requests.
- Handling request binding and HTTP-level validation.
- Delegating application operations to Application services.
- Returning appropriate HTTP responses and status codes.

Controllers must not contain core business logic or access the database directly.

### Data Transfer Objects (DTOs)

DTOs define the data exchanged across application boundaries.

- Application DTOs represent use-case inputs and outputs.
- API-specific DTOs may be introduced when HTTP contracts differ from application contracts.
- DTOs must not contain core business logic or persistence behaviour.
- Domain entities should not be exposed directly as API responses.

### Application Services

Application services are responsible for:

- Coordinating application use cases.
- Performing application-level validation.
- Creating or interacting with domain entities.
- Accessing persistence and external services through abstractions.
- Returning application results to the calling layer.

Application services must not depend directly on Infrastructure implementations or HTTP-specific types.

### Domain Entities

Domain entities are responsible for:

- Representing core business concepts.
- Maintaining valid business state.
- Enforcing business rules and invariants.
- Encapsulating domain behaviour.

Domain entities must remain independent of HTTP, database persistence and external service implementations.

### Repository Interfaces and Implementations

Repository interfaces required by application workflows belong in the Application layer.

Concrete repository implementations belong in the Infrastructure layer.

Infrastructure is responsible for:

- Database access through Entity Framework Core.
- Entity persistence and retrieval.
- Database-specific configurations and migrations.
- External service integrations.

Repository implementations must not take ownership of core business rules.

### Dependency Injection

Dependencies should be supplied through constructor injection where appropriate.

The API project serves as the composition root, where application services and infrastructure implementations are registered.

Application services should depend on abstractions for infrastructure operations rather than instantiate concrete infrastructure classes.

### Example Request Flow

The following illustrates the intended flow for recording an expense:

1. A client submits an HTTP POST request containing expense details.
2. The API controller receives and validates the request format.
3. The controller delegates the operation to an Application service.
4. The Application service creates an Expense domain entity.
5. The Domain entity enforces its business rules.
6. The Application service calls a repository interface.
7. The Infrastructure repository implementation persists the expense.
8. The Application service returns the operation result.
9. The API controller returns an appropriate HTTP response.

This example represents the intended architecture and does not imply that the expense-recording feature has already been implemented.
