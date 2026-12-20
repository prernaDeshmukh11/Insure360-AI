# INSURE360 AI
## Project Scope Document

**Document ID:** INS360-SCOPE-001  
**Version:** 1.0  
**Status:** Draft  
**Project:** Intelligent Insurance Policy, Claims & Analytics Management Platform

---

## 1. Purpose

This document defines the scope, boundaries, deliverables, exclusions, assumptions, and constraints of the Insure360 AI project.

It establishes a common understanding of the capabilities that will be developed in the initial project release.

## 2. Project Overview

Insure360 AI is a web-based insurance management platform designed to manage customer information, insurance policies, claims, and business analytics.

The platform will also incorporate Generative AI capabilities to assist users with insurance-related questions, claim document summarisation, and information retrieval.

The application will be developed as a portfolio project using synthetic insurance data.

## 3. Project Objectives

- Centralise customer information.
- Manage insurance policy lifecycles.
- Support insurance claim submission and tracking.
- Assist claim adjusters with AI-generated document summaries.
- Provide an AI-powered insurance knowledge assistant.
- Generate business analytics and reports.
- Implement secure authentication and role-based access.

## 4. Scope of the Project

### 4.1 Customer Management Module

**Included functionality:**
- Customer registration.
- Customer profile creation.
- View and update customer details.
- Search customers.
- View associated insurance policies.
- View customer claim history.

**Expected outcome:**

A centralised customer management module that allows authorised users to maintain and retrieve customer information.

### 4.2 Insurance Policy Management Module

**Included functionality:**
- Create insurance policies.
- View policy details.
- Update policy information.
- Support Auto, Home, Life, and Motorcycle insurance categories.
- Track policy start and expiry dates.
- Manage policy renewal.
- Manage policy cancellation.
- Calculate indicative premiums using predefined business rules.

**Expected outcome:**

A policy management module that supports the basic insurance policy lifecycle.

### 4.3 Claims Management Module

**Included functionality:**
- Submit insurance claims.
- Associate claims with existing policies.
- Upload supporting documents.
- View claim details.
- Assign claims to adjusters.
- Update claim status.
- Record claim assessment information.
- Track settlement information.

**Expected outcome:**

A structured claim management workflow that improves visibility into claim processing.

### 4.4 AI-Powered Insurance Assistant

**Included functionality:**
- Answer insurance-related questions.
- Retrieve information from authorised insurance documents.
- Explain policy coverage and exclusions based on available documents.
- Provide contextual responses.
- Indicate when sufficient supporting information is unavailable.

**Expected outcome:**

An AI assistant that helps users understand insurance information using authorised knowledge sources.

### 4.5 AI Claim Document Processing

**Included functionality:**
- Accept uploaded claim documents.
- Extract relevant information from supported document formats.
- Generate document summaries.
- Identify potentially missing information.
- Present AI-generated findings to authorised employees.

**Expected outcome:**

A document assistance feature that reduces repetitive information-review activities.

### 4.6 AI Claim Adjuster Copilot

**Included functionality:**
- Display claim summaries.
- Present extracted document information.
- Highlight potentially missing documents.
- Provide relevant policy information.
- Assist adjusters in reviewing claim information.

**Important business rule:**

AI will not independently approve or reject claims. Final decisions remain with authorised human professionals.

### 4.7 Analytics and Reporting Module

**Included functionality:**
- Policy distribution analysis.
- Claims status reporting.
- Insurance category analysis.
- Claim processing trends.
- Settlement performance reporting.
- Business performance dashboards.

**Expected outcome:**

A reporting capability that helps management understand insurance operations.

### 4.8 Authentication and Security

**Included functionality:**
- User login.
- User authentication.
- Role-based access control.
- Protected application endpoints.
- Audit logging for important business activities.

**Expected outcome:**

A secure application where users can access functionality according to their assigned roles.

## 5. User Roles

| Role | Scope of Access |
|---|---|
| Customer | View own policies, submit claims and track claim status |
| Insurance Employee | Manage customers and policies |
| Claim Adjuster | Review assigned claims and supporting documents |
| Customer Support Executive | Access permitted customer and policy information and assist with queries |
| Business Manager | View business analytics and reports |
| Administrator | Manage users, roles and application access |

## 6. Project Deliverables

| Deliverable ID | Deliverable | Description |
|---|---|---|
| DEL-001 | Business Analysis Documentation | Project Charter, BRD, stakeholder analysis, scope and requirements |
| DEL-002 | Database Design | Entity relationships and database schema |
| DEL-003 | Backend Application | ASP.NET Core Web API |
| DEL-004 | Frontend Application | Angular web application |
| DEL-005 | Authentication Module | Secure login and role-based access |
| DEL-006 | Insurance Modules | Customer, policy and claims management |
| DEL-007 | AI Integration | LLM integration and AI-powered assistant |
| DEL-008 | RAG Implementation | Retrieval from authorised insurance knowledge documents |
| DEL-009 | Analytics | Business dashboards and reports |
| DEL-010 | Testing | Unit, integration and API testing |
| DEL-011 | Deployment | Application deployment and configuration |
| DEL-012 | Project Documentation | Technical documentation and GitHub README |

## 7. Out of Scope

The following features are excluded from the initial release:

- Real insurance company integrations.
- Production customer information.
- Actual insurance policy issuance.
- Real premium payment processing.
- Automatic claim approval or rejection using AI.
- Integration with real banking or payment gateways.
- Training a foundation language model from scratch.
- Advanced production-grade fraud detection.
- Native Android or iOS applications.

These features may be evaluated as future enhancements.

## 8. Assumptions

1. Synthetic customer and insurance data will be used.
2. The initial application is intended for demonstration and portfolio purposes.
3. Insurance business rules will be simplified.
4. AI capabilities will use existing LLM APIs.
5. Users will have appropriate application credentials.
6. Required external AI services will be accessible during development.
7. Initial deployment will use a manageable cloud infrastructure.

## 9. Project Constraints

- Development will use C# and ASP.NET Core.
- Angular will be used for the frontend.
- SQL Server will be used for relational data storage.
- AI integration will depend on external model APIs.
- Development resources and time are limited.
- Security and privacy must be considered throughout development.

## 10. Dependencies

| Dependency ID | Dependency | Purpose |
|---|---|---|
| DEP-001 | SQL Server | Application database |
| DEP-002 | .NET | Backend development |
| DEP-003 | Angular | Frontend development |
| DEP-004 | LLM API | Generative AI capabilities |
| DEP-005 | Embedding Model | Document vectorisation |
| DEP-006 | Azure AI Search | Knowledge retrieval |
| DEP-007 | Power BI | Business analytics |
| DEP-008 | GitHub | Source control and documentation |

## 11. Scope Change Management

Any request to introduce new functionality or modify agreed project scope must be evaluated before implementation.

The following process will be followed:

1. Record the change request.
2. Understand the business reason.
3. Analyse technical and business impact.
4. Estimate additional effort.
5. Review priority.
6. Approve or reject the change.
7. Update relevant project documentation.
8. Implement approved changes.

## 12. Acceptance Criteria

The initial project scope will be considered delivered when:

- Customer management functionality is operational.
- Policy management functionality is operational.
- Claims can be submitted and tracked.
- Claim documents can be uploaded.
- AI document summaries can be generated and reviewed.
- The insurance assistant can retrieve relevant authorised information.
- Analytics dashboards display application data.
- Authentication and role-based access are implemented.
- Core functionality passes defined tests.
- The application can be demonstrated successfully.

## 13. Future Scope

Potential future enhancements include:

- Advanced fraud detection assistance.
- Predictive claim analytics.
- Automated customer notifications.
- Integration with external insurance systems.
- Microsoft Copilot Studio integration.
- Additional insurance product categories.
- Advanced AI monitoring and evaluation.

## 14. Approval

| Role | Name | Status |
|---|---|---|
| Business Analyst | Project Team | Draft |
| Business Stakeholder | To Be Identified | Pending |
| Project Manager | To Be Identified | Pending |
| Technical Lead | To Be Identified | Pending |

---

**End of Document**
