
# OluBitsFinOps — Application Architecture

## Purpose

This document describes the initial application architecture of
OluBitsFinOps, including its architectural approach, major components,
dependency relationships, and intended deployment model.

It serves as a reference for developers and guides future architectural
decisions as the product evolves.

## Architecture Overview

OluBitsFinOps adopts a layered monolithic architecture with a
progressive approach towards business modularity.

The application is organised into four logical layers:

- API
- Application
- Domain
- Infrastructure

Although these layers are implemented as separate .NET projects,
they form a single deployable application.

The API project serves as the application entry point and
composition root.

Detailed layer responsibilities, project boundaries, and namespace
conventions are documented in [Project Structure](project-structure.md).

## Architectural Rationale

The layered monolithic architecture was selected based on the
following considerations:

- Current product maturity and business requirements.
- Available engineering capacity.
- Simplicity of development, testing, and deployment.
- Reduced infrastructure and operational complexity.
- Clear separation of responsibilities.
- Maintainability and future extensibility.

Microservices are not currently justified by the application's
business or operational requirements.

The architecture may evolve as the product grows and new requirements
emerge, including independent scaling, deployment, or stronger
business module isolation.

## High-Level Architecture

The following diagram illustrates the intended high-level
architecture of OluBitsFinOps and the interaction between
its major components.

```mermaid
flowchart TD
    Client[API Consumer]

    subgraph FinOps[OluBitsFinOps - Single Deployable Application]
        API[API Layer]
        APP[Application Layer]
        DOM[Domain Layer]
        INF[Infrastructure Layer]

        API --> APP
        APP --> DOM
        APP -. Via repository interface .-> INF
    end

    Client -->|HTTP Request| API
    INF --> DB[(SQL Server)]
```

The four application layers operate within a single deployable
application.

The Application layer interacts with Infrastructure implementations
through abstractions and dependency injection.

The database exists outside the application deployment boundary.

This diagram represents intended runtime interactions rather than
compile-time project dependencies.


## Project Dependency Relationships

The following diagram illustrates the direct compile-time
project dependencies within the OluBitsFinOps solution.

```mermaid
flowchart TD
    API[API] --> APP[Application]
    API --> INF[Infrastructure]
    INF --> APP
    INF --> DOM[Domain]
    APP --> DOM
```

The arrows represent project references rather than runtime
request flow.

The Domain project remains independent of all other solution
projects.

The Application project depends on Domain and defines the
abstractions required by application use cases.

The Infrastructure project implements Application abstractions
and provides technical implementations such as database
persistence.

The API project serves as the composition root and references
Application and Infrastructure to configure dependency injection
and expose application functionality through HTTP endpoints.

This dependency structure supports separation of concerns,
dependency inversion, testability, and maintainability.

## Illustrative Expense-Recording Flow

The following sequence diagram illustrates how the application
layers collaborate to process an expense-recording request.

```mermaid
sequenceDiagram
    participant C as API Consumer
    participant A as API
    participant S as Application
    participant D as Domain
    participant I as Infrastructure
    participant DB as SQL Server

    C->>A: POST /api/expenses
    A->>S: Record expense
    S->>D: Create and validate expense
    D-->>S: Expense entity
    S->>I: AddAsync via repository interface
    I->>DB: Save expense
    DB-->>I: Persistence successful
    I-->>S: Operation completed
    S-->>A: Expense result
    A-->>C: HTTP 201 Created
```

The API layer receives the HTTP request and delegates the
operation to the Application layer.

The Application layer coordinates the use case, while the
Domain layer enforces business rules.

The Infrastructure layer handles database persistence through
repository implementations.

The Application layer interacts with repository implementations
through abstractions and dependency injection.

This sequence represents the intended successful execution
flow rather than an already implemented feature.

## Deployment Architecture

OluBitsFinOps is intended to be deployed as a single
application on Microsoft Azure.

Although the solution consists of four separate .NET projects,
the API project serves as the executable entry point, and its
dependent assemblies are included in the published application.

```mermaid
flowchart TD
    Client[API Consumer]

    subgraph Azure[Microsoft Azure]
        subgraph AppService[Azure App Service]
            FinOps[OluBitsFinOps - .NET 10]
        end

        DB[(Azure SQL Database)]
        Monitoring[Azure Application Insights]

        FinOps -->|Database Access| DB
        FinOps -->|Application Telemetry| Monitoring
    end

    Client -->|HTTPS| FinOps
```

The initial deployment architecture consists of:

- Azure App Service for application hosting.
- Azure SQL Database for persistent data storage.
- Azure Application Insights for application monitoring
  and diagnostics.

The database is deployed and managed independently of the
application.

This architecture provides a foundation for future automated
build and deployment pipelines, secure configuration,
monitoring, and operational improvements.

The diagram represents the intended deployment architecture
rather than currently provisioned Azure resources.


## Future Architectural Evolution

OluBitsFinOps will evolve incrementally based on business
requirements, product growth, and operational needs.

Potential architectural improvements include:

- Stronger business module boundaries.
- Event-driven communication and asynchronous processing.
- Caching to improve application performance.
- Background processing for long-running operations.
- Enhanced security, monitoring, and observability.
- Independent deployment of selected business capabilities
  where justified.

The introduction of additional architectural components
will be driven by demonstrated business and technical needs
rather than anticipated complexity.

The current layered monolithic architecture provides a
foundation for these improvements while maintaining
simplicity, testability, and maintainability.
