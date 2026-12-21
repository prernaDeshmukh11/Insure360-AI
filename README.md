# Insure360 AI – Intelligent Insurance Management Platform

An AI-powered insurance management platform designed to simplify customer management, policy administration, claims processing, document analysis, and business intelligence.

**Project Status:** 🚧 In Development  
**Architecture:** Modular Monolith with Clean Architecture  
**Domain:** Insurance / InsurTech

---

## Project Overview

Insure360 AI is a full-stack insurance management application that combines modern .NET development with Generative AI and Retrieval-Augmented Generation (RAG).

The platform aims to provide a centralised solution for insurance customers, employees, claim adjusters, customer support executives, and business managers.

It will use AI to assist with insurance-related questions, claim document summarisation, information extraction, and customer support while keeping important business decisions under human control.

## Business Problems Addressed

Traditional insurance operations involve multiple processes and large amounts of documentation.

This project aims to address:

- Fragmented customer and policy information.
- Manual claim document review.
- Time-consuming insurance information retrieval.
- Difficulty tracking claim progress.
- Limited visibility into business performance.
- Repetitive customer support activities.

## Key Features

### 1. Customer Management
- Customer registration.
- Customer profile management.
- Customer search.
- Customer information retrieval.

### 2. Insurance Policy Management
- Create and manage insurance policies.
- Policy renewal and cancellation.
- Policy status tracking.
- Premium calculation.

### 3. Claims Management
- Submit insurance claims.
- Track claim status.
- Assign claims to adjusters.
- Record claim assessments.
- Manage claim reviews.

### 4. AI-Powered Document Processing
- Upload claim documents.
- Extract document information.
- Generate document summaries.
- Identify missing documents.

### 5. Generative AI Insurance Assistant
- Answer insurance-related questions.
- Retrieve relevant policy information.
- Generate contextual responses.
- Display supporting document references.

### 6. AI Claim Adjuster Copilot
- Generate claim summaries.
- Highlight important claim information.
- Provide relevant policy context.
- Support human claim review.

### 7. Business Intelligence
- Policy distribution dashboard.
- Claims dashboard.
- Settlement analysis.
- Management reporting.

## Technology Stack

| Category | Technology |
|---|---|
| Frontend | Angular |
| Backend | C# / ASP.NET Core Web API |
| Framework | .NET 10 |
| Database | Microsoft SQL Server |
| ORM | Entity Framework Core |
| Authentication | ASP.NET Core Identity / JWT |
| AI Integration | OpenAI API |
| AI Orchestration | Microsoft Semantic Kernel |
| RAG | Retrieval-Augmented Generation |
| Vector Search | Azure AI Search |
| Analytics | Power BI |
| Unit Testing | xUnit / Moq |
| API Testing | Swagger / Postman |
| Version Control | Git / GitHub |
| Cloud | Microsoft Azure |
| CI/CD | GitHub Actions |

## High-Level Architecture

```text
              USERS
                 |
                 v
          ANGULAR FRONTEND
                 |
                 v
        ASP.NET CORE WEB API
                 |
                 v
         APPLICATION LAYER
                 |
                 v
           DOMAIN LAYER
                 |
                 v
        INFRASTRUCTURE LAYER
          /      |       \
         v       v        v
     SQL SERVER  AI     DOCUMENT
                SERVICES STORAGE
                  |
                  v
             LLM + RAG
                  |
                  v
          GROUNDED AI RESPONSES
```

## Project Structure

```text
Insure360-AI/
│
├── Documentation/
│   ├── 01-Business-Analysis/
│   ├── 02-Requirements/
│   ├── 03-Architecture/
│   ├── 04-Database-Design/
│   └── 05-Testing/
│
├── Backend/
│   ├── Insure360.API/
│   ├── Insure360.Core/
│   ├── Insure360.Application/
│   ├── Insure360.Infrastructure/
│   └── Insure360.Tests/
│
├── Frontend/
│
├── AI/
│   ├── Prompt-Templates/
│   ├── Semantic-Kernel/
│   ├── RAG-Pipeline/
│   └── Document-Processing/
│
├── Analytics/
│
└── README.md
```

## AI Implementation Approach

The AI assistant will use Retrieval-Augmented Generation (RAG).

Proposed workflow:

1. Upload insurance documents.
2. Extract text from documents.
3. Divide text into smaller chunks.
4. Generate embeddings.
5. Store searchable vectors in Azure AI Search.
6. Retrieve relevant content based on user questions.
7. Pass retrieved context to the language model.
8. Generate a grounded response with supporting references.

AI-generated claim insights will support human reviewers rather than independently approve or reject claims.

## Security

The application will implement:

- JWT-based authentication.
- Role-Based Access Control.
- Secure API endpoints.
- Input validation.
- Audit logging.
- Secure document storage.
- Protection of sensitive information.

## Project Documentation

The following documentation is maintained in this repository:

| Document | Description |
|---|---|
| Project Charter | Project objectives and vision |
| Business Requirements Document | Business requirements |
| Stakeholder Analysis | Stakeholder identification and responsibilities |
| Scope Document | Project scope and boundaries |
| Functional Requirements Document | Functional system requirements |
| User Stories | Agile user requirements |
| Acceptance Criteria | Conditions for story completion |
| Requirements Traceability Matrix | Requirement-to-test traceability |
| Architecture Document | Proposed system architecture |
| Database Design Document | Database structure and relationships |
| Test Plan | Testing strategy and approach |

## Development Roadmap

- [x] Project Charter
- [x] Business Requirements Document
- [x] Stakeholder Analysis
- [x] Scope Document
- [x] Functional Requirements Document
- [x] User Stories
- [x] Acceptance Criteria
- [x] Requirements Traceability Matrix – initial setup
- [x] Architecture Document – initial draft
- [x] Database Design Document – initial draft
- [x] Test Plan – initial draft
- [ ] Complete Requirements Traceability Matrix
- [ ] Backend development
- [ ] Database implementation
- [ ] API development
- [ ] Angular frontend development
- [ ] Authentication and authorisation
- [ ] Generative AI integration
- [ ] RAG implementation
- [ ] Power BI dashboards
- [ ] Automated testing
- [ ] Cloud deployment

## Project Objectives

This project is being developed to demonstrate practical skills in:

- Full-stack .NET development.
- Angular application development.
- Insurance domain knowledge.
- Clean Architecture.
- REST API development.
- SQL Server database design.
- Generative AI integration.
- RAG implementation.
- Business analysis and requirements engineering.
- Software testing and deployment.

## Disclaimer

This is an independent portfolio project developed for educational and professional demonstration purposes.

All sample customer, policy, claim, and insurance information will be synthetic. No confidential company or real customer information is used.

---

**Project:** Insure360 AI  
**Domain:** Insurance Technology  
**Development Focus:** .NET Full-Stack, Generative AI, RAG and Business Intelligence
