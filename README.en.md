# FIAP Cloud Games - Payments Microservice (Phase 4)

Microservice responsible for the payment lifecycle on the FIAP Cloud Games platform: transaction creation, gateway callback processing, refunds, and publishing events to the platform’s other services.

## Table of Contents

- [AWS Architecture (Phase 4)](#aws-architecture-phase-4)
- [Architecture Diagram](#architecture-diagram)
- [Asynchronous Flow](#asynchronous-flow)
- [Microservice Responsibilities](#microservice-responsibilities)
- [Integration Flows](#integration-flows)
- [How to Run the Project](#how-to-run-the-project)
- [Folder Structure](#folder-structure)
- [Project Architecture (Clean Architecture)](#project-architecture-clean-architecture)
- [Technologies Used](#technologies-used)
- [Environment Variables](#environment-variables)
- [Related Repositories](#related-repositories)

---

## AWS Architecture (Phase 4)

The main application is containerized, and the pipeline enables publishing the image to Amazon ECR and deploying it to Amazon EKS. Asynchronous integration uses RabbitMQ with MassTransit. The repository also includes an AWS Lambda adapter for publishing events to Amazon SQS.

AWS services used:

- Amazon ECR for image versioning and storage
- Amazon EKS for running the microservice
- RabbitMQ for queues and asynchronous message exchange
- AWS Lambda and Amazon SQS as an optional serverless adapter
- Serilog, Loki, and Grafana for logs and observability
- Terraform (through the orchestration repository) for infrastructure provisioning

---

## Architecture Diagram

```mermaid
flowchart LR
    Client[Catalog / Payment Gateway] --> EKS[Payments Worker/API on Amazon EKS]
    EKS --> SQL[(SQL Server)]
    EKS --> MQ_CMD[RabbitMQ - payments.commands]
    EKS --> MQ_EVT[RabbitMQ - payment events]
    MQ_EVT --> Consumers[Catalog / Notifications / Audit]
    EKS --> Logs[Serilog / Loki]
```

---

## Asynchronous Flow

```mermaid
sequenceDiagram
    participant Catalog as Catalog Service
    participant Commands as RabbitMQ payments.commands
    participant Payments as Payments Service
    participant Events as RabbitMQ payment events
    participant Notifications as Notifications Worker

    Catalog->>Commands: Publish Event (InitiatePaymentCommand)
    Payments->>Commands: Consume Message
    Payments->>Payments: Process Event (create transaction + payment link)
    Payments->>Events: Publish Event (PaymentLinkGeneratedEvent)
    Events->>Notifications: Consume Message
```

---

## Microservice Responsibilities

- Generate payment links from received commands
- Process gateway callbacks at the webhook endpoint
- Update transaction statuses (Succeeded, Failed, Cancelled, Refunded)
- Process refund requests
- Publish domain events to the Catalog and Notifications services
- Expose an HTTP endpoint for simulating and validating payment callbacks

---

## Integration Flows

### 1. Payment Initiation

```mermaid
sequenceDiagram
    participant Catalog as Catalog Service
    participant Commands as RabbitMQ payments.commands
    participant Payments as Payments Service
    participant Events as RabbitMQ payment events

    Catalog->>Commands: Publish Event (InitiatePaymentCommand)
    Payments->>Commands: Consume Message
    Payments->>Payments: Process Event (create payment + link)
    Payments->>Events: Publish Event (PaymentLinkGeneratedEvent)
```

Input:

- Queue: payments.commands
- Message: InitiatePaymentCommand
- Fields: OrderId, Amount, UserId, UserEmail

Output:

- Queue: catalog.events and notifications.events
- Event: PaymentLinkGeneratedEvent
- Fields: OrderId, UserEmail, PaymentTransactionId, PaymentLinkUrl

### 2. Payment Processing (Webhook)

```mermaid
sequenceDiagram
    participant User as User
    participant Gateway as Payment Gateway
    participant Payments as Payments Service
    participant Events as RabbitMQ payment events

    User->>Gateway: Opens payment link
    Gateway->>Payments: POST /api/webhooks/gateway-notification
    Payments->>Payments: Process Event (update payment status)
    alt Payment approved
        Payments->>Events: Publish Event (PaymentSucceededEvent)
    else Payment declined/cancelled
        Payments->>Events: Publish Event (PaymentFailedEvent)
    end
```

Endpoint:

- URL: POST /api/webhooks/gateway-notification
- Header: X-WEBHOOK-API-KEY
- Payload: PaymentGatewayCallbackDto

### 3. Payment Refund

```mermaid
sequenceDiagram
    participant Catalog as Catalog Service
    participant Commands as RabbitMQ payments.commands
    participant Payments as Payments Service
    participant Events as RabbitMQ payment events

    Catalog->>Commands: Publish Event (RefundPaymentCommand)
    Payments->>Commands: Consume Message
    Payments->>Payments: Process Event (validate and refund)
    alt Refund completed
        Payments->>Events: Publish Event (PaymentRefundedEvent)
    else Refund error
        Payments->>Events: Publish Event (PaymentFailedEvent)
    end
```

Input:

- Queue: payments.commands
- Message: RefundPaymentCommand
- Fields: OrderId, UserId, Reason

Output:

- Queue: catalog.events and notifications.events
- Events: PaymentRefundedEvent, PaymentFailedEvent

---

## How to Run the Project

### Prerequisites

- Git
- .NET SDK 10
- SQL Server accessible to the application
- dotnet-ef (restored through the tool manifest)

### Local execution with .NET

1. Clone the repository

   ```bash
   git clone https://github.com/louresb/cloud-games-fase-4-payments.git
   cd cloud-games-fase-4-payments
   ```

2. Restore tools and dependencies

   ```bash
   dotnet tool restore
   dotnet restore ./cloud-games-fase-4-payments.sln
   ```

3. Configure local secrets

   ```bash
   cd src/Fiap.CloudGames.Worker
   dotnet user-secrets init
   dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=localhost,1433;Database=CloudGamesPayments;User Id=sa;Password=SuaSenha;TrustServerCertificate=True;"
   dotnet user-secrets set "PaymentSettings:WebhookApiKey" "your-local-api-key-for-testing"
   ```

4. Apply migrations

   ```bash
   cd ../../
   dotnet ef database update --project src/Fiap.CloudGames.Infrastructure --startup-project src/Fiap.CloudGames.Worker --context AppDbContext
   ```

5. Run the service

   ```bash
   dotnet run --project src/Fiap.CloudGames.Worker
   ```

6. Validate endpoints

- Swagger UI: http://localhost:5000/swagger
- OpenAPI JSON: http://localhost:5000/swagger/v1/swagger.json
- Health check live: http://localhost:5000/health/live
- Health check ready: http://localhost:5000/health/ready

### AWS deployment and infrastructure

AWS provisioning, pipelines, and runtime infrastructure are centralized in the orchestration repository:

- https://github.com/louresb/cloud-games-fase-4-orchestration-aws

---

## Folder Structure

```text
.
├── .config/
├── src/
│   ├── Fiap.CloudGames.Worker/
│   ├── Fiap.CloudGames.Application/
│   │   └── Payments/
│   ├── Fiap.CloudGames.Domain/
│   │   └── Payments/
│   ├── Fiap.CloudGames.Infrastructure/
│   │   ├── Payments/
│   │   └── Persistence/
│   └── Fiap.CloudGames.Payments.Lambda/
├── tests/
│   └── Fiap.CloudGames.Tests/
├── Dockerfile
├── cloud-games-fase-4-payments.sln
└── README.md
```

---

## Project Architecture (Clean Architecture)

The microservice adopts Clean Architecture to isolate responsibilities and safely evolve business rules.

Layers:

- Worker: HTTP exposure, application composition, and bootstrap
- Application: use cases, handlers, events, and application contracts
- Domain: entities, enums, and domain contracts
- Infrastructure: persistence, external integrations, and technical implementations
- Lambda: optional adapter for publishing events to Amazon SQS

---

## Technologies Used

- .NET 10 / ASP.NET Core
- Entity Framework Core (SQL Server)
- AWS SDK for .NET (SQS)
- AWS Lambda (.NET)
- Amazon EKS
- Amazon ECR
- Amazon SQS
- Amazon CloudWatch
- Terraform (orchestration repository)
- Swagger / OpenAPI
- Serilog

---

## Environment Variables

### Application runtime

| Variable | Description | Example |
|---|---|---|
| ASPNETCORE_ENVIRONMENT | Runtime environment | Development |
| ConnectionStrings__DefaultConnection | Database connection string | Server=localhost,1433;Database=CloudGamesPayments;User Id=sa;Password=***;TrustServerCertificate=True; |
| PaymentSettings__WebhookApiKey | API key for webhook authentication | your-local-api-key-for-testing |
| Queues__Payments__Commands | Payments command queue name | payments.commands |
| Queues__Payments__Events | Payments event queue name | payments.events |
| Queues__Catalog__Events | Catalog event queue name | catalog.events |
| Queues__Notifications__Events | Notification event queue name | notifications.events |

### Lambda runtime

| Variable | Description | Example |
|---|---|---|
| PAYMENTS_NOTIFICATIONS_QUEUE_URL | Notifications SQS queue URL | https://sqs.us-east-1.amazonaws.com/123456789012/payments-notifications |
| CORRELATION_ID | Correlation ID for event traceability | 9f1d0c4a-7f2e-4f86-9f17-7bb6f9f1e2ac |

---

## Related Repositories

- AWS Orchestration: https://github.com/louresb/cloud-games-fase-4-orchestration-aws
- Users: https://github.com/louresb/cloud-games-fase-4-users
- Catalog: https://github.com/louresb/cloud-games-fase-4-catalog
- Notifications: https://github.com/louresb/cloud-games-fase-4-notifications
- Audit: https://github.com/louresb/cloud-games-fase-4-audit
