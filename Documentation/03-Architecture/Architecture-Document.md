# Insure360 AI – Architecture Document

**Project Name:** Insure360 AI – Intelligent Insurance Policy, Claims & Analytics Management Platform  
**Document Type:** Solution Architecture Document  
**Version:** 1.0  
**Status:** Draft  
**Architecture Style:** Modular Monolith with Clean Architecture

---

## 1. Introduction

Insure360 AI is an intelligent insurance management platform designed to manage customer information, insurance policies, claims, documents, and business analytics.

The platform integrates Generative AI to assist users with insurance-related queries, claim document summarisation, information extraction, and customer support.

The system will use a modular architecture to maintain separation of responsibilities, improve maintainability, and support future enhancements.

## 2. Architecture Objectives

The architecture aims to achieve the following objectives:

- Maintain a scalable and maintainable application structure.
- Separate business logic from infrastructure and presentation layers.
- Provide secure access based on user roles.
- Support multiple insurance product categories.
- Integrate AI capabilities into insurance workflows.
- Maintain accurate and reliable business data.
- Support automated testing and continuous integration.
- Allow future cloud deployment and enhancements.

## 3. Proposed System Architecture

The application will follow a layered architecture using the Modular Monolith approach.

### High-Level Architecture

```text
              USERS
                 |
                 v
          ANGULAR FRONTEND
                 |
                 v
        ASP.NET CORE WEB API
                 |
       APPLICATION LAYER
                 |
          CORE / DOMAIN
                 |
       INFRASTRUCTURE LAYER
          /      |       \
         v       v        v
     SQL SERVER  AI     DOCUMENT
                SERVICES  STORAGE
                  |
                  v
          LLM + RAG SERVICES

                 |
                 v
           POWER BI
          ANALYTICS
```

### Architecture Components

1. Angular frontend – user interface.
2. ASP.NET Core Web API – handles HTTP requests and responses.
3. Application layer – manages application use cases.
4. Core/Domain layer – contains business entities and rules.
5. Infrastructure layer – manages database and external integrations.
6. SQL Server – stores application data.
7. AI services – provide LLM and RAG functionality.
8. Document storage – stores uploaded insurance documents.
9. Power BI – provides business analytics and reporting.

## 4. Technology Stack

| Component | Technology | Purpose |
|---|---|---|
| Frontend | Angular | User interface |
| Backend | C# / .NET 10 | Application development |
| API | ASP.NET Core Web API | Backend communication |
| Database | SQL Server | Data storage |
| ORM | Entity Framework Core | Database operations |
| Authentication | ASP.NET Core Identity + JWT | User authentication |
| AI Model | OpenAI API | Generative AI |
| AI Orchestration | Microsoft Semantic Kernel | AI integration and orchestration |
| Vector Search | Azure AI Search | RAG document retrieval |
| Document Storage | Azure Blob Storage | Document storage |
| Analytics | Power BI | Dashboards and reports |
| Testing | xUnit and Moq | Automated testing |
| API Testing | Swagger / Postman | API validation |
| Version Control | Git and GitHub | Source code management |
| Deployment | Microsoft Azure | Cloud hosting |
| CI/CD | GitHub Actions | Build and deployment automation |

## 5. Application Architecture Layers

### 5.1 Presentation Layer

Technology: Angular

Responsibilities:

- Display application screens.
- Collect user input.
- Display customer, policy, and claim information.
- Communicate with backend APIs.
- Display AI-generated responses.
- Provide dashboards and reports.

### 5.2 API Layer

Technology: ASP.NET Core Web API

Responsibilities:

- Receive HTTP requests.
- Validate incoming requests.
- Apply authentication and authorisation.
- Call application services.
- Return appropriate HTTP responses.

### 5.3 Application Layer

Responsibilities:

- Implement application use cases.
- Coordinate business operations.
- Handle request and response models.
- Manage application workflows.
- Coordinate AI service calls.

### 5.4 Core / Domain Layer

Responsibilities:

- Define business entities.
- Maintain domain rules.
- Define business interfaces.
- Represent insurance-related concepts.

Examples:

- Customer
- InsurancePolicy
- Claim
- ClaimDocument
- User
- ClaimAssessment

### 5.5 Infrastructure Layer

Responsibilities:

- Implement database access.
- Integrate external AI services.
- Manage document storage.
- Implement repository interfaces.
- Handle external service communication.

## 6. Functional Modules

### 6.1 Customer Management

- Register customers.
- View customer profiles.
- Update permitted customer details.
- Search customer information.

### 6.2 Policy Management

- Create insurance policies.
- View policy details.
- Update policies.
- Renew policies.
- Cancel policies.
- Calculate premiums.

### 6.3 Claims Management

- Submit insurance claims.
- View claim details.
- Assign claims to adjusters.
- Review claims.
- Update claim status.
- Record claim assessments.

### 6.4 Claim Document Management

- Upload claim documents.
- View uploaded documents.
- Extract document information.
- Generate AI document summaries.
- Identify missing documents.

### 6.5 AI Insurance Assistant

- Answer insurance-related questions.
- Retrieve relevant policy information.
- Generate contextual responses.
- Display supporting references.
- Maintain conversation history.

### 6.6 AI Claim Adjuster Copilot

- Generate claim summaries.
- Highlight important claim information.
- Provide relevant policy context.
- Support human claim review.

AI recommendations will not independently approve or reject claims.

### 6.7 Analytics and Reporting

- Policy distribution dashboard.
- Claims dashboard.
- Settlement analysis.
- Management reports.

## 7. AI and RAG Architecture

The platform will use Retrieval-Augmented Generation (RAG) to provide answers based on authorised insurance documents.

### RAG Processing Flow

```text
Insurance Documents
        |
        v
Document Processing
        |
        v
Text Extraction
        |
        v
Text Chunking
        |
        v
Embedding Generation
        |
        v
Azure AI Search
   (Vector Index)
```

### User Query Flow

```text
User Question
      |
      v
Angular Frontend
      |
      v
ASP.NET Core API
      |
      v
Semantic Kernel
      |
      v
Azure AI Search
      |
      v
Relevant Document Context
      |
      v
OpenAI API
      |
      v
Grounded AI Response
      |
      v
Angular Frontend
```

The system will retrieve relevant information before generating an answer.

AI responses should include supporting references wherever available.

## 8. Security Architecture

Security will be implemented across the application.

### Authentication

- ASP.NET Core Identity.
- JWT-based authentication.
- Secure password management.

### Authorisation

Role-Based Access Control (RBAC) will be implemented.

Proposed roles:

- Customer
- Insurance Employee
- Claim Adjuster
- Customer Support Executive
- Business Manager
- Administrator

### Additional Security Measures

- HTTPS communication.
- Input validation.
- Secure API endpoints.
- Protection against unauthorised data access.
- Audit logging.
- Secure management of API keys.
- Data access restrictions based on user roles.

## 9. Database Architecture

SQL Server will be used as the primary relational database.

Entity Framework Core will manage database operations.

Major entities include:

- Customer
- InsurancePolicy
- InsuranceProduct
- Claim
- ClaimDocument
- ClaimAssessment
- User
- Role
- AIConversation
- AIMessage
- AuditLog

The database design will maintain appropriate relationships and referential integrity.

## 10. Deployment Architecture

The proposed cloud deployment will use Microsoft Azure.

Major components:

| Component | Proposed Azure Service |
|---|---|
| Frontend | Azure Static Web Apps or App Service |
| Backend API | Azure App Service |
| Database | Azure SQL Database |
| Document Storage | Azure Blob Storage |
| AI Model | OpenAI API / Azure OpenAI |
| Vector Search | Azure AI Search |
| Secrets | Azure Key Vault |
| Monitoring | Azure Application Insights |
| CI/CD | GitHub Actions |

Final deployment services will be selected during implementation.

## 11. Testing Architecture

The application will include:

- Unit testing.
- API testing.
- Integration testing.
- Database testing.
- Authentication and authorisation testing.
- AI response evaluation.
- End-to-end testing.

Tools:

- xUnit
- Moq
- Swagger
- Postman

## 12. Future Enhancements

Potential future improvements include:

- Microsoft Copilot Studio integration.
- Advanced AI-powered claim assistance.
- Automated document classification.
- Advanced fraud indicators for human investigation.
- Multilingual insurance assistance.
- Advanced business intelligence.
- Mobile application support.

## 13. Open Technical Decisions

The following decisions will be finalised during implementation:

1. OpenAI API versus Azure OpenAI.
2. Azure AI Search configuration and pricing.
3. Final cloud hosting configuration.
4. Document retention policies.
5. AI model evaluation criteria.
6. Production authentication and identity configuration.

## 14. Architecture Summary

Insure360 AI will use a Modular Monolith architecture with Clean Architecture principles.

The platform will combine Angular, ASP.NET Core Web API, SQL Server, Generative AI, RAG, and Power BI.

The architecture is designed to support secure insurance operations, maintainable software development, intelligent assistance, and future scalability.
