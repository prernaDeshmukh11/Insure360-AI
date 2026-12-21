# Insure360 AI – Test Plan

**Project Name:** Insure360 AI – Intelligent Insurance Policy, Claims & Analytics Management Platform  
**Document Type:** Software Test Plan  
**Version:** 1.0  
**Status:** Draft  
**Testing Approach:** Manual and Automated Testing

---

## 1. Introduction

The purpose of this Test Plan is to define the testing strategy, scope, objectives, resources, and activities required to validate the Insure360 AI application.

Insure360 AI is an intelligent insurance management platform that supports customer management, insurance policies, claims processing, document management, AI assistance, and business analytics.

Testing will ensure that the application meets its functional and non-functional requirements and provides reliable, secure, and accurate results.

## 2. Testing Objectives

The main objectives are:

1. Verify that all functional requirements are implemented correctly.
2. Validate application workflows against approved user stories.
3. Identify and report defects.
4. Verify authentication and role-based access.
5. Validate database operations and data integrity.
6. Evaluate AI-generated responses for relevance and accuracy.
7. Verify application performance and reliability.
8. Ensure that critical business workflows work as expected.

## 3. Testing Scope

### 3.1 Features Included in Testing

The following modules will be tested:

| Module | Testing Scope |
|---|---|
| Customer Management | Registration, profile viewing, updating and searching |
| Policy Management | Creation, viewing, updating, renewal, cancellation and premium calculation |
| Claims Management | Submission, viewing, assignment, review and status updates |
| Document Management | Uploading, viewing, extraction and summarisation |
| AI Insurance Assistant | Insurance questions, retrieval and contextual responses |
| AI Claim Adjuster Copilot | Claim summaries and supporting information |
| Customer Support | AI response generation and editing |
| Analytics | Policy and claims dashboards and settlement analysis |
| Security | Login, user roles and audit logging |

### 3.2 Features Excluded from Initial Testing

The following features are outside the initial implementation scope:

- Native mobile application.
- Integration with real insurance company production systems.
- Real payment gateway integration.
- Production-level automated fraud detection.
- Integration with confidential insurance customer data.

These may be considered in future releases.

## 4. Testing Types

### 4.1 Unit Testing

**Purpose:** Verify individual methods and components independently.

Examples:

- Customer validation.
- Premium calculation.
- Claim status validation.
- Business rule execution.

**Tools:** xUnit and Moq.

### 4.2 Integration Testing

**Purpose:** Verify communication between different application components.

Examples:

- API to database communication.
- Customer creation through API.
- Claim submission and document association.
- AI service integration.

### 4.3 Functional Testing

**Purpose:** Verify that application functionality meets approved requirements.

Examples:

- Register a customer.
- Create an insurance policy.
- Submit an insurance claim.
- Upload claim documents.
- Generate an AI claim summary.

### 4.4 API Testing

**Purpose:** Validate backend API endpoints.

Examples:

- HTTP status codes.
- Request validation.
- Response structure.
- Error handling.
- Authentication requirements.

**Tools:** Swagger and Postman.

### 4.5 UI Testing

**Purpose:** Verify that application screens work correctly.

Examples:

- Login screen.
- Customer profile screen.
- Policy management screen.
- Claim submission screen.
- Analytics dashboard.

### 4.6 Security Testing

**Purpose:** Verify that application data and functionality are protected.

Examples:

- Unauthenticated access prevention.
- Role-based access restrictions.
- Invalid login handling.
- Customer data access restrictions.
- API authorisation.

### 4.7 Performance Testing

**Purpose:** Evaluate application response time and behaviour under expected workloads.

Examples:

- Customer search response time.
- Policy retrieval performance.
- Dashboard loading.
- Multiple concurrent API requests.

### 4.8 Regression Testing

**Purpose:** Ensure that existing functionality continues working after application changes.

Regression testing will be performed after significant code changes and bug fixes.

### 4.9 User Acceptance Testing (UAT)

**Purpose:** Confirm that the application meets business expectations.

Proposed UAT participants:

- Customer representative.
- Insurance employee.
- Claim adjuster.
- Customer support executive.
- Business manager.

UAT will be performed against approved acceptance criteria.

## 5. Testing Tools and Technologies

| Testing Activity | Tool |
|---|---|
| Unit Testing | xUnit |
| Mocking | Moq |
| API Testing | Postman |
| API Documentation | Swagger |
| Database Testing | SQL Server Management Studio |
| UI Testing | Manual testing initially |
| Source Code Management | GitHub |
| CI/CD | GitHub Actions |
| Performance Testing | Apache JMeter |
| Defect Tracking | GitHub Issues |
| AI Evaluation | Custom test datasets and evaluation criteria |

## 6. Test Environment

The initial testing environment will use:

| Component | Technology |
|---|---|
| Operating System | Windows |
| Frontend | Angular |
| Backend | ASP.NET Core Web API |
| Runtime | .NET 10 |
| Database | SQL Server |
| ORM | Entity Framework Core |
| API Testing | Postman / Swagger |
| AI Integration | OpenAI API |
| Version Control | GitHub |

Testing will initially be performed in a local development environment.

A separate staging environment may be introduced before deployment.

## 7. Roles and Responsibilities

| Role | Responsibility |
|---|---|
| Business Analyst | Validate requirements and acceptance criteria |
| Developer | Implement functionality and fix defects |
| QA Tester | Execute test cases and report defects |
| Database Developer | Validate database structure and data integrity |
| AI Developer | Validate AI integration and response quality |
| Business User | Perform UAT and provide feedback |

For this portfolio project, some responsibilities may be performed by the same person.

## 8. Entry Criteria

Testing can begin when:

1. Relevant functionality has been developed.
2. Requirements are documented.
3. Acceptance criteria are available.
4. The test environment is ready.
5. Test data is prepared.
6. The application is accessible.

## 9. Exit Criteria

Testing for a feature or release can be considered complete when:

1. Planned test cases have been executed.
2. Critical and high-priority defects are resolved.
3. Retesting is completed.
4. Regression testing is completed.
5. Acceptance criteria are satisfied.
6. Test results are documented.

Any remaining defects must be documented and assessed before release.

## 10. Defect Management Process

The following defect management process will be followed:

```text
Defect Identified
       |
       v
Defect Logged
       |
       v
Defect Assigned
       |
       v
Developer Investigation
       |
       v
Defect Fixed
       |
       v
Retesting
       |
       v
Regression Testing
       |
       v
Defect Closed
```

### Defect Severity

| Severity | Description |
|---|---|
| Critical | Application crash or major business functionality unavailable |
| High | Important functionality not working |
| Medium | Functionality partially affected |
| Low | Minor UI or cosmetic issue |

### Defect Priority

| Priority | Description |
|---|---|
| P1 | Immediate resolution required |
| P2 | Resolve as soon as possible |
| P3 | Resolve in a planned release |
| P4 | Low-priority improvement |

Severity describes the impact of a defect, while priority describes how urgently it should be fixed.

## 11. High-Level Test Scenarios

### 11.1 Customer Management

| Test ID | Test Scenario | Expected Result |
|---|---|---|
| TC-001 | Register customer with valid information | Customer registered successfully |
| TC-002 | View customer profile | Correct customer information displayed |
| TC-003 | Update permitted customer details | Profile updated successfully |
| TC-004 | Search customer using valid details | Matching customer displayed |

### 11.2 Policy Management

| Test ID | Test Scenario | Expected Result |
|---|---|---|
| TC-005 | Create insurance policy | Policy created successfully |
| TC-006 | View existing policy | Policy information displayed |
| TC-007 | Update permitted policy details | Policy updated successfully |
| TC-008 | Renew eligible policy | Policy renewal completed |
| TC-009 | Cancel eligible policy | Policy cancellation recorded |
| TC-010 | Calculate insurance premium | Correct premium calculated |

### 11.3 Claims Management

| Test ID | Test Scenario | Expected Result |
|---|---|---|
| TC-011 | Submit claim with valid information | Claim submitted successfully |
| TC-012 | View claim details | Correct claim information displayed |
| TC-013 | Assign claim to adjuster | Claim assigned successfully |
| TC-014 | Review claim information | Relevant claim information displayed |
| TC-015 | Update claim status | Claim status updated |
| TC-016 | Record claim assessment | Assessment saved successfully
