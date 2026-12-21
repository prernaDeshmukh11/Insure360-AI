# Insure360 AI – Database Design Document

**Project:** Insure360 AI – Intelligent Insurance Policy, Claims & Analytics Management Platform  
**Document Type:** Database Design Document  
**Version:** 1.0  
**Status:** Draft  
**Database:** Microsoft SQL Server  
**ORM:** Entity Framework Core

---

## 1. Introduction

The purpose of this document is to define the database structure for the Insure360 AI application.

The database will store and manage information related to:

- Customers
- Insurance products
- Insurance policies
- Insurance claims
- Claim documents
- Claim assessments
- Application users
- User roles
- AI conversations
- AI messages
- Audit records

The database will support insurance business operations, reporting, security, and AI-powered assistance.

## 2. Database Design Objectives

The database design aims to:

1. Maintain data accuracy and consistency.
2. Avoid unnecessary data duplication.
3. Establish relationships between business entities.
4. Support efficient data retrieval.
5. Maintain secure access to sensitive information.
6. Support future application enhancements.
7. Maintain audit information for important business operations.

## 3. Database Technology

| Component | Technology |
|---|---|
| Database | Microsoft SQL Server |
| ORM | Entity Framework Core |
| Database Access | LINQ |
| Database Migrations | EF Core Migrations |
| Development Tool | SQL Server Management Studio |
| Production Database | Azure SQL Database |

## 4. Database Modules

The database will be organised around the following logical modules:

| Module | Purpose |
|---|---|
| Customer Management | Store customer information |
| Policy Management | Store insurance product and policy information |
| Claims Management | Store claim details and assessments |
| Document Management | Store uploaded document metadata |
| User Management | Manage application users and roles |
| AI Management | Store AI conversations and messages |
| Audit Management | Track important application activities |

## 5. Entity Identification

The following entities are proposed.

| Entity | Description |
|---|---|
| Customer | Stores customer profile information |
| InsuranceProduct | Stores insurance product categories |
| InsurancePolicy | Stores customer insurance policies |
| Claim | Stores insurance claim information |
| ClaimDocument | Stores claim document metadata |
| ClaimAssessment | Stores claim assessment information |
| ApplicationUser | Represents application users |
| ApplicationRole | Represents user roles |
| AIConversation | Stores AI conversation sessions |
| AIMessage | Stores messages exchanged in AI conversations |
| AuditLog | Records important application activities |

## 6. Table Design

### 6.1 Customer Table

**Purpose:** Store customer profile information.

| Column | Data Type | Constraint |
|---|---|---|
| CustomerId | INT | Primary Key, Identity |
| FirstName | NVARCHAR(100) | NOT NULL |
| LastName | NVARCHAR(100) | NOT NULL |
| Email | NVARCHAR(255) | NOT NULL |
| PhoneNumber | NVARCHAR(20) | NOT NULL |
| DateOfBirth | DATE | NOT NULL |
| Address | NVARCHAR(500) | NOT NULL |
| CreatedAt | DATETIME2 | NOT NULL |
| UpdatedAt | DATETIME2 | NULL |

### 6.2 InsuranceProduct Table

**Purpose:** Store insurance product information.

| Column | Data Type | Constraint |
|---|---|---|
| ProductId | INT | Primary Key, Identity |
| ProductName | NVARCHAR(100) | NOT NULL |
| ProductType | NVARCHAR(50) | NOT NULL |
| Description | NVARCHAR(500) | NULL |
| IsActive | BIT | NOT NULL |
| CreatedAt | DATETIME2 | NOT NULL |

Examples of product types:

- Auto Insurance
- Home Insurance
- Life Insurance
- Motorcycle Insurance

### 6.3 InsurancePolicy Table

**Purpose:** Store customer insurance policies.

| Column | Data Type | Constraint |
|---|---|---|
| PolicyId | INT | Primary Key, Identity |
| PolicyNumber | NVARCHAR(50) | Unique, NOT NULL |
| CustomerId | INT | Foreign Key |
| ProductId | INT | Foreign Key |
| StartDate | DATE | NOT NULL |
| EndDate | DATE | NOT NULL |
| PremiumAmount | DECIMAL(18,2) | NOT NULL |
| PolicyStatus | NVARCHAR(30) | NOT NULL |
| CreatedAt | DATETIME2 | NOT NULL |
| UpdatedAt | DATETIME2 | NULL |

### 6.4 Claim Table

**Purpose:** Store insurance claim information.

| Column | Data Type | Constraint |
|---|---|---|
| ClaimId | INT | Primary Key, Identity |
| ClaimNumber | NVARCHAR(50) | Unique, NOT NULL |
| PolicyId | INT | Foreign Key |
| ClaimDescription | NVARCHAR(MAX) | NOT NULL |
| IncidentDate | DATE | NOT NULL |
| ClaimAmount | DECIMAL(18,2) | NOT NULL |
| ApprovedAmount | DECIMAL(18,2) | NULL |
| ClaimStatus | NVARCHAR(30) | NOT NULL |
| AssignedAdjusterId | INT | NULL |
| CreatedAt | DATETIME2 | NOT NULL |
| UpdatedAt | DATETIME2 | NULL |

### 6.5 ClaimDocument Table

**Purpose:** Store information about uploaded claim documents.

| Column | Data Type | Constraint |
|---|---|---|
| DocumentId | INT | Primary Key, Identity |
| ClaimId | INT | Foreign Key |
| FileName | NVARCHAR(255) | NOT NULL |
| FileType | NVARCHAR(100) | NOT NULL |
| StoragePath | NVARCHAR(1000) | NOT NULL |
| UploadedAt | DATETIME2 | NOT NULL |
| UploadedBy | INT | Foreign Key |
| DocumentStatus | NVARCHAR(30) | NOT NULL |

The actual document files will be stored in secure document storage. SQL Server will store their metadata and storage references.

### 6.6 ClaimAssessment Table

**Purpose:** Store claim assessment information.

| Column | Data Type | Constraint |
|---|---|---|
| AssessmentId | INT | Primary Key, Identity |
| ClaimId | INT | Foreign Key |
| AdjusterId | INT | Foreign Key |
| AssessmentNotes | NVARCHAR(MAX) | NOT NULL |
| RecommendedAmount | DECIMAL(18,2) | NULL |
| AssessmentStatus | NVARCHAR(30) | NOT NULL |
| AssessedAt | DATETIME2 | NOT NULL |

### 6.7 ApplicationUser Table

**Purpose:** Store application user information.

| Column | Data Type | Constraint |
|---|---|---|
| UserId | INT | Primary Key, Identity |
| CustomerId | INT | NULL, Foreign Key |
| Email | NVARCHAR(255) | Unique, NOT NULL |
| PasswordHash | NVARCHAR(MAX) | NOT NULL |
| IsActive | BIT | NOT NULL |
| CreatedAt | DATETIME2 | NOT NULL |

**Note:** This is a conceptual user table. The final implementation will use ASP.NET Core Identity tables and its built-in password management rather than implementing custom password storage.

### 6.8 ApplicationRole Table

**Purpose:** Define application roles.

| Column | Data Type | Constraint |
|---|---|---|
| RoleId | INT | Primary Key, Identity |
| RoleName | NVARCHAR(100) | Unique, NOT NULL |
| Description | NVARCHAR(255) | NULL |

Proposed roles:

- Customer
- Insurance Employee
- Claim Adjuster
- Customer Support Executive
- Business Manager
- Administrator

### 6.9 AIConversation Table

**Purpose:** Store AI conversation sessions.

| Column | Data Type | Constraint |
|---|---|---|
| ConversationId | INT | Primary Key, Identity |
| UserId | INT | Foreign Key |
| ConversationTitle | NVARCHAR(255) | NULL |
| CreatedAt | DATETIME2 | NOT NULL |
| UpdatedAt | DATETIME2 | NULL |

### 6.10 AIMessage Table

**Purpose:** Store individual AI conversation messages.

| Column | Data Type | Constraint |
|---|---|---|
| MessageId | INT | Primary Key, Identity |
| ConversationId | INT | Foreign Key |
| MessageRole | NVARCHAR(30) | NOT NULL |
| MessageContent | NVARCHAR(MAX) | NOT NULL |
| CreatedAt | DATETIME2 | NOT NULL |

### 6.11 AuditLog Table

**Purpose:** Maintain a record of important application activities.

| Column | Data Type | Constraint |
|---|---|---|
| AuditId | BIGINT | Primary Key, Identity |
| UserId | INT | NULL, Foreign Key |
| Action | NVARCHAR(100) | NOT NULL |
| EntityName | NVARCHAR(100) | NOT NULL |
| EntityId | NVARCHAR(100) | NULL |
| Description | NVARCHAR(MAX) | NULL |
| CreatedAt | DATETIME2 | NOT NULL |

Audit records should be protected against unauthorised modification.

## 7. Entity Relationships

The following relationships are proposed:

| Parent Entity | Child Entity | Relationship |
|---|---|---|
| Customer | InsurancePolicy | One-to-Many |
| InsuranceProduct | InsurancePolicy | One-to-Many |
| InsurancePolicy | Claim | One-to-Many |
| Claim | ClaimDocument | One-to-Many |
| Claim | ClaimAssessment | One-to-Many |
| ApplicationUser | AIConversation | One-to-Many |
| AIConversation | AIMessage | One-to-Many |
| ApplicationUser | AuditLog | One-to-Many |

Application users and roles will have a many-to-many relationship through the ASP.NET Core Identity user-role mapping table.

## 8. Entity Relationship Diagram (ERD)

```mermaid
erDiagram
    Customer ||--o{ InsurancePolicy : owns
    InsuranceProduct ||--o{ InsurancePolicy : defines
    InsurancePolicy ||--o{ Claim : has
    Claim ||--o{ ClaimDocument : contains
    Claim ||--o{ ClaimAssessment : receives
    ApplicationUser ||--o{ AIConversation : creates
    AIConversation ||--o{ AIMessage : contains
    ApplicationUser ||--o{ AuditLog : generates
```

## 9. Data Validation Rules

The following validation rules will be implemented:

1. Customer email must follow a valid email format.
2. Policy numbers must be unique.
3. Claim numbers must be unique.
4. Policy end date must be later than the start date.
5. Claim amount must be greater than zero.
6. Premium amount must not be negative.
7. Required customer fields must not be empty.
8. Foreign key relationships must be maintained.
9. Only authorised users can access protected information.
10. Uploaded documents must meet file type and size restrictions.

## 10. Indexing Strategy

Indexes will be created to improve database query performance.

Proposed indexes:

| Table | Column | Index Type |
|---|---|---|
| Customer | Email | Unique |
| Customer | PhoneNumber | Non-unique |
| InsurancePolicy | PolicyNumber | Unique |
| InsurancePolicy | CustomerId | Non-unique |
| Claim | ClaimNumber | Unique |
| Claim | PolicyId | Non-unique |
| Claim | ClaimStatus | Non-unique |
| ClaimDocument | ClaimId | Non-unique |

Indexes will be reviewed and optimised based on actual query performance.

## 11. Data Security and Privacy

The database will follow these security principles:

- Role-based access control.
- Secure database connections.
- Encryption in transit.
- Encryption at rest.
- Restricted access to sensitive information.
- Secure document storage.
- Audit logging.
- Secure handling of AI conversation data.
- No use of real customer or confidential insurance data in the portfolio project.

## 12. Database Migration Strategy

Entity Framework Core migrations will be used to manage database schema changes.

Proposed process:

1. Create or update entity classes.
2. Configure entity relationships.
3. Generate EF Core migrations.
4. Review migration scripts.
5. Apply migrations to the development database.
6. Validate database structure.
7. Maintain migration history in source control.

## 13. Open Database Design Decisions

The following decisions will be finalised during implementation:

1. Final customer registration and user-account relationship.
2. Whether a policy can have multiple insured parties.
3. Whether claim documents require version history.
4. Whether claim assessments need a detailed status history.
5. Final role and permission mapping.
6. Data retention requirements for AI conversations.
7. Whether premium calculations require separate rating tables.

## 14. Conclusion

The proposed database design provides a structured foundation for the Insure360 AI application.

SQL Server will maintain the application's core business data, while Entity Framework Core will support database access and schema migrations.

The design will be refined during implementation based on business requirements, security needs, and application workflows.
