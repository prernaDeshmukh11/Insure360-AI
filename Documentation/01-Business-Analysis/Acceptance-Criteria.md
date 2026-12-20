# Insure360 AI – Acceptance Criteria

**Project:** Insure360 AI – Intelligent Insurance Policy, Claims & Analytics Management Platform  
**Document:** Acceptance Criteria  
**Version:** 1.0  
**Status:** Draft  
**Related Document:** User-Stories.md  
**User Story Range:** US-001 to US-035

---

## 1. Purpose

This document defines the acceptance criteria for all 35 user stories identified in the Insure360 AI project.

Acceptance criteria specify the expected system behaviour, validation rules, positive scenarios, negative scenarios and business-rule validations.

The criteria will be used by developers, business analysts and QA testers to verify that each feature meets the agreed business requirements.

## 2. Acceptance Criteria Format

The following format is used:

- **Given:** The initial condition or context.
- **When:** The user performs an action.
- **Then:** The expected system outcome.

---

# 3. Customer Management

## US-001: Customer Registration

**User Story:** As a customer, I want to register on the platform so that I can access insurance services.

### Positive Scenarios
1. Given a user is on the registration page, when they enter all required valid information and submit the form, then the system should create a customer account.
2. Given registration is successful, when the account is created, then the system should display a success message.
3. Given registration is successful, then the system should assign the default Customer role, subject to the agreed registration model.

### Negative Scenarios
1. When mandatory fields are missing, then the system should display appropriate validation messages.
2. When an invalid email format is entered, then the system should reject the input.
3. When an email address already exists, then the system should prevent duplicate registration.
4. When password requirements are not satisfied, then the system should display password validation guidance.

### Business Rules
- Each customer account must have a unique identifier.
- Customer registration must not grant administrative privileges.
- Required registration fields are subject to business confirmation.

---

## US-002: View Customer Profile

**User Story:** As a customer, I want to view my profile so that I can check my personal information.

### Positive Scenarios
1. Given a customer is authenticated, when they open their profile, then the system should display their saved profile information.
2. Given the customer has associated policies, then the system should display relevant policy information where authorised.

### Negative Scenarios
1. When an unauthenticated user attempts to access the profile, then the system should deny access.
2. When a customer attempts to access another customer's profile without permission, then the system should deny access.
3. When profile information is unavailable, then the system should display an appropriate message.

### Business Rules
- Customers can view only their own profiles.
- Employees may access customer profiles according to assigned permissions.

---

## US-003: Update Customer Profile

**User Story:** As a customer, I want to update my personal information so that my records remain accurate.

### Positive Scenarios
1. Given a customer is viewing their profile, when they update permitted fields with valid information, then the system should save the changes.
2. When the update is successful, then the system should display a confirmation message.

### Negative Scenarios
1. When invalid information is entered, then the system should display validation errors.
2. When mandatory fields are cleared, then the system should prevent saving.
3. When an unauthorised user attempts to update the profile, then the system should deny the operation.

### Business Rules
- Customers can update only permitted profile fields.
- Sensitive information changes may require additional verification.
- Changes should be recorded where audit logging is applicable.

---

## US-004: Search Customer

**User Story:** As an insurance employee, I want to search for customers so that I can quickly access customer records.

### Positive Scenarios
1. Given an authorised employee is on the customer search page, when they enter a valid search term, then matching customer records should be displayed.
2. When the employee searches using an available customer identifier, then the corresponding customer record should be returned.

### Negative Scenarios
1. When no matching customer exists, then the system should display a no-records-found message.
2. When the search input is invalid, then the system should display an appropriate validation message.
3. When an unauthorised user attempts employee-level customer search, then the system should deny access.

### Business Rules
- Customer information must be visible according to role-based permissions.
- Search results must not expose unauthorised sensitive information.

---

# 4. Insurance Policy Management

## US-005: Create Insurance Policy

**User Story:** As an insurance employee, I want to create an insurance policy so that customers can be covered under an insurance plan.

### Positive Scenarios
1. Given an authorised employee opens the policy creation form, when they enter valid customer and policy information, then the system should create a policy record.
2. When a policy is created successfully, then the system should generate a unique policy identifier.
3. When policy creation is completed, then the system should display the policy details.

### Negative Scenarios
1. When mandatory policy information is missing, then the system should prevent submission.
2. When the selected customer does not exist, then the system should reject the policy creation request.
3. When invalid policy dates are entered, then the system should display validation errors.
4. When an unauthorised user attempts to create a policy, then the system should deny access.

### Business Rules
- Each policy must be associated with a valid customer.
- Each policy must have a unique policy identifier.
- Supported policy categories include Auto, Home, Life and Motorcycle.
- Policy creation rules and required fields must follow the approved business requirements.

---

## US-006: View Insurance Policy

**User Story:** As a customer, I want to view my insurance policy details so that I can understand my coverage.

### Positive Scenarios
1. Given a customer is authenticated, when they select one of their policies, then the system should display policy details.
2. The displayed information should include available policy number, category, coverage, premium and policy status.
3. Given an authorised employee accesses a policy, then the system should display information according to their permissions.

### Negative Scenarios
1. When a policy does not exist, then the system should display an appropriate message.
2. When a customer attempts to view another customer's policy, then the system should deny access.
3. When an unauthorised user attempts access, then the system should deny the request.

### Business Rules
- Customers can view only their own policies.
- Policy information must follow role-based access restrictions.

---

## US-007: Update Insurance Policy

**User Story:** As an insurance employee, I want to update policy information so that policy records remain accurate.

### Positive Scenarios
1. Given an authorised employee opens an existing policy, when they update permitted fields with valid information, then the system should save the changes.
2. When the update is successful, then the system should display confirmation.
3. Updated policy information should be reflected when the policy is viewed again.

### Negative Scenarios
1. When an invalid policy identifier is provided, then the system should reject the request.
2. When invalid policy information is entered, then the system should display validation errors.
3. When an unauthorised user attempts an update, then the system should deny access.

### Business Rules
- Only authorised employees can update policy records.
- Restricted fields must follow approved policy administration rules.
- Changes should be auditable.

---

## US-008: Renew Insurance Policy

**User Story:** As a customer, I want to renew my insurance policy so that my coverage can continue.

### Positive Scenarios
1. Given a policy is eligible for renewal, when the renewal process is initiated, then the system should allow the renewal request.
2. When renewal is successfully completed, then the system should update the relevant policy period and renewal information.
3. The system should display the renewal confirmation.

### Negative Scenarios
1. When a policy is not eligible for renewal, then the system should prevent the renewal.
2. When required renewal information is missing, then the system should request the missing information.
3. When an unauthorised user attempts a renewal, then the system should deny access.

### Business Rules
- Renewal eligibility must follow configured business rules.
- Renewal dates must follow the approved policy-period rules.
- Premium calculations must follow the approved calculation method.

---

## US-009: Cancel Insurance Policy

**User Story:** As an insurance employee, I want to cancel an insurance policy so that inactive policies are properly managed.

### Positive Scenarios
1. Given an authorised employee selects an eligible policy, when they initiate cancellation with the required information, then the system should process the cancellation.
2. When cancellation is successful, then the policy status should be updated.
3. The system should record cancellation information.

### Negative Scenarios
1. When the policy does not exist, then the system should reject the request.
2. When cancellation is not permitted under the applicable rules, then the system should prevent the operation.
3. When an unauthorised user attempts cancellation, then the system should deny access.

### Business Rules
- Policy cancellation must follow approved cancellation rules.
- Cancellation reasons should be recorded where required.
- Policy history should remain available for authorised users.

---

## US-010: Calculate Insurance Premium

**User Story:** As an insurance employee, I want the system to calculate insurance premiums so that customers receive accurate premium information.

### Positive Scenarios
1. Given all required premium inputs are available, when the employee requests a premium calculation, then the system should calculate and display the premium.
2. Given the inputs are changed, when the calculation is performed again, then the system should calculate the premium using the updated inputs.
3. The system should display the calculation result clearly.

### Negative Scenarios
1. When mandatory calculation inputs are missing, then the system should request the missing information.
2. When invalid values are entered, then the system should display validation messages.
3. When the calculation cannot be completed, then the system should display an appropriate error.

### Business Rules
- Premium calculations must use approved business rules.
- Calculation factors may differ by insurance category.
- Exact formulas and rating factors are subject to business confirmation.

---

# 5. Claims Management

## US-011: Submit Insurance Claim

**User Story:** As a customer, I want to submit an insurance claim so that I can request compensation for an insured event.

### Positive Scenarios
1. Given a customer has an eligible policy, when they enter valid claim information and submit the request, then the system should create a claim record.
2. When a claim is submitted successfully, then the system should generate a unique claim identifier.
3. The system should display the claim submission confirmation.

### Negative Scenarios
1. When mandatory claim information is missing, then the system should prevent submission.
2. When the associated policy does not exist, then the system should reject the request.
3. When the customer attempts to submit a claim against an ineligible policy, then the system should apply the configured eligibility rules.
4. When an unauthorised user attempts submission, then the system should deny access.

### Business Rules
- Each claim must be associated with a valid policy.
- Each claim must have a unique identifier.
- Claim eligibility must follow policy terms and configured business rules.

---

## US-012: View Claim Status

**User Story:** As a customer, I want to view my claim status so that I can track claim progress.

### Positive Scenarios
1. Given a customer is authenticated, when they open their claim, then the system should display the current claim status.
2. The system should display available claim details and relevant status information.
3. When an authorised employee updates the claim status, then the updated status should be visible to the customer where permitted.

### Negative Scenarios
1. When the claim does not exist, then the system should display an appropriate message.
2. When a customer attempts to access another customer's claim, then the system should deny access.
3. When an unauthorised user attempts access, then the system should deny the request.

### Business Rules
- Customers can view only their own claims.
- Claim status visibility must follow access-control rules.

---

## US-013: Assign Claim to Adjuster

**User Story:** As a claims manager, I want to assign claims to adjusters so that claims can be reviewed efficiently.

### Positive Scenarios
1. Given a claims manager selects an unassigned claim, when they assign an eligible adjuster, then the system should save the assignment.
2. The assigned adjuster should be able to view the claim according to their permissions.
3. The system should display the updated assignment information.

### Negative Scenarios
1. When the selected claim does not exist, then the system should reject the assignment.
2. When the selected adjuster is not an eligible system user, then the system should prevent assignment.
3. When an unauthorised user attempts assignment, then the system should deny access.

### Business Rules
- Only authorised claims managers can assign claims.
- Claim assignments must reference valid adjuster accounts.
- Assignment changes should be recorded for audit purposes.

---

## US-014: Review Insurance Claim

**User Story:** As a claims adjuster, I want to review submitted claims so that I can assess claim information.

### Positive Scenarios
1. Given an adjuster is assigned to a claim, when they open the claim, then the system should display the available claim information.
2. The adjuster should be able to review relevant policy and claim details.
3. The adjuster should be able to record review observations where permitted.

### Negative Scenarios
1. When the claim does not exist, then the system should display an appropriate message.
2. When an adjuster is not authorised to access the claim, then the system should deny access.
3. When required claim information is unavailable, then the system should identify the missing information.

### Business Rules
- Claim review must be performed by authorised personnel.
- AI-generated findings must be treated as supporting information.
- Final claim decisions must remain with authorised human personnel.

---

## US-015: Update Claim Status

**User Story:** As a claims adjuster, I want to update claim status so that claim progress is accurately tracked.

### Positive Scenarios
1. Given an authorised adjuster opens an assigned claim, when they select a permitted next status, then the system should update the claim.
2. When the status is updated successfully, then the system should display confirmation.
3. The updated status should be visible to authorised users.

### Negative Scenarios
1. When an invalid status is selected, then the system should reject the update.
2. When a status transition is not permitted, then the system should prevent the update.
3. When an unauthorised user attempts to update status, then the system should deny access.

### Business Rules
- Supported statuses include Submitted, Under Review, Additional Documents Required, Assessment in Progress, Approved, Rejected, Settled and Closed.
- Status transitions must follow the approved workflow.
- Status changes should be recorded in the audit history.

---

## US-016: Assess Insurance Claim

**User Story:** As a claims adjuster, I want to assess claim details so that I can determine the appropriate claim outcome.

### Positive Scenarios
1. Given an adjuster has access to a claim, when they review the relevant claim and policy information, then the system should allow them to record assessment findings.
2. The system should allow the adjuster to record relevant assessment notes.
3. Assessment information should be available to authorised users.

### Negative Scenarios
1. When required assessment information is unavailable, then the system should identify the missing information.
2. When an unauthorised user attempts to record an assessment, then the system should deny access.
3. When invalid assessment information is submitted, then the system should display validation errors.

### Business Rules
- Assessment findings must be recorded by authorised personnel.
- AI may assist with summarisation and information extraction.
- AI must not independently approve or reject claims.

---

## US-017: Upload Claim Documents

**User Story:** As a customer, I want to upload claim documents so that I can provide supporting evidence.

### Positive Scenarios
1. Given a customer has an eligible claim, when they upload a supported document, then the system should store the document against the claim.
2. When the upload succeeds, then the system should display confirmation.
3. The uploaded document should be available to authorised users.

### Negative Scenarios
1. When an unsupported file format is uploaded, then the system should reject the file.
2. When a file exceeds the configured maximum size, then the system should reject the upload.
3. When the upload fails, then the system should display an appropriate error.
4. When an unauthorised user attempts an upload, then the system should deny access.

### Business Rules
- Supported formats include PDF, JPG, JPEG and PNG.
- Maximum file size must be configurable and is subject to confirmation.
- Uploaded documents must be associated with the correct claim.
- Document access must follow role-based permissions.

---

## US-018: View Claim Documents

**User Story:** As a claims adjuster, I want to view uploaded claim documents so that I can examine supporting evidence.

### Positive Scenarios
1. Given an adjuster is authorised to access a claim, when they open the document section, then the system should display the available documents.
2. When the adjuster selects a document, then the system should allow access according to document permissions.

### Negative Scenarios
1. When no documents are available, then the system should display an appropriate message.
2. When the document cannot be found, then the system should display an error.
3. When an unauthorised user attempts to access a document, then the system should deny access.

### Business Rules
- Documents must be accessible only to authorised users.
- Documents must remain associated with their respective claims.

---

# 6. AI-Powered Insurance Assistant

## US-019: Summarise Insurance Documents

**User Story:** As an insurance employee, I want AI to summarise insurance documents so that I can understand important information quickly.

### Positive Scenarios
1. Given an authorised user selects an available supported document, when they request an AI summary, then the system should generate a summary.
2. The summary should highlight relevant information contained in the document.
3. The system should clearly identify the output as AI-generated.

### Negative Scenarios
1. When the document cannot be processed, then the system should display an appropriate error.
2. When the document contains insufficient readable information, then the system should communicate the limitation.
3. When an unauthorised user requests a summary, then the system should deny access.

### Business Rules
- AI summaries must be based on the supplied document.
- AI-generated content must not be treated as a verified final decision.
- Users must be able to review the original document.

---

## US-020: Identify Missing Claim Documents

**User Story:** As a claims adjuster, I want AI to identify missing claim documents so that I can request additional information.

### Positive Scenarios
1. Given claim documents are available, when the adjuster requests a missing-document analysis, then the system should compare available documents against configured requirements.
2. The system should display potentially missing documents.
3. The system should allow the adjuster to review the findings.

### Negative Scenarios
1. When no claim documents are available, then the system should communicate that analysis cannot be completed.
2. When document requirements are not configured, then the system should identify the limitation.
3. When document processing fails, then the system should display an appropriate error.

### Business Rules
- Document requirements must be based on approved business rules.
- AI findings must be reviewed by an authorised person.
- AI must not independently reject a claim due to missing documents.

---

## US-021: Ask Insurance Questions

**User Story:** As a customer, I want to ask insurance-related questions so that I can understand my policy and coverage.

### Positive Scenarios
1. Given a customer is authenticated, when they ask a question about an authorised policy, then the assistant should provide a relevant answer.
2. The assistant should use available authorised insurance knowledge sources.
3. The assistant should communicate when the requested information cannot be found.

### Negative Scenarios
1. When the user asks an unrelated question, then the assistant should respond according to configured scope restrictions.
2. When no relevant information is available, then the assistant should avoid inventing an answer.
3. When a user requests another customer's confidential information, then the assistant should deny the request.

### Business Rules
- Responses must respect customer access permissions.
- Insurance answers should be grounded in authorised knowledge sources.
- The assistant must not guarantee coverage or claim outcomes.

---

## US-022: Retrieve Policy Information Using AI

**User Story:** As a customer, I want the AI assistant to retrieve relevant policy information so that I can get accurate answers.

### Positive Scenarios
1. Given authorised policy information is available, when a customer asks a relevant question, then the assistant should retrieve related information.
2. The assistant should provide an answer based on the retrieved content.
3. The assistant should identify the source information where supported.

### Negative Scenarios
1. When no relevant policy information is found, then the assistant should communicate that limitation.
2. When the requested policy is not accessible to the customer, then the assistant should deny access.
3. When retrieval fails, then the system should display an appropriate response.

### Business Rules
- Retrieval must be limited to authorised information.
- Retrieved information must be relevant to the user's question.
- The system must not expose restricted policy information.

---

## US-023: Display Supporting References

**User Story:** As a customer, I want to see supporting references for AI answers so that I can verify the information.

### Positive Scenarios
1. Given an AI answer is generated from retrieved documents, when the response is displayed, then the system should provide available supporting references.
2. References should identify the relevant source document or section where possible.
3. The user should be able to distinguish referenced information from unsupported statements.

### Negative Scenarios
1. When no supporting source is found, then the assistant should communicate that the answer could not be verified.
2. When a reference is unavailable, then the system should not display a broken or misleading reference.
3. When a source is restricted, then the system should not expose it to an unauthorised user.

### Business Rules
- References must correspond to actual retrieved sources.
- The system must not fabricate citations.
- Source access must follow role-based permissions.

---

## US-024: View AI Conversation History

**User Story:** As a customer, I want to view my previous AI conversations so that I can refer to earlier discussions.

### Positive Scenarios
1. Given a customer has previous conversations, when they open conversation history, then the system should display their available conversations.
2. When a conversation is selected, then the system should display its available messages.

### Negative Scenarios
1. When no conversation history exists, then the system should display an appropriate message.
2. When a customer attempts to access another customer's conversations, then the system should deny access.
3. When conversation data is unavailable, then the system should display an appropriate error.

### Business Rules
- Conversation history must be associated with the correct user.
- Access must follow privacy and retention rules.
- Sensitive information must not be exposed to unauthorised users.

---

# 7. AI Claim Adjuster Copilot

## US-025: Generate AI Claim Summary

**User Story:** As a claims adjuster, I want AI to summarise claim information so that I can review claims efficiently.

### Positive Scenarios
1. Given a claim contains available information, when the adjuster requests a summary, then the system should generate a structured claim summary.
2. The summary should include relevant information available in the claim record and supporting documents.
3. The system should identify the output as AI-generated.

### Negative Scenarios
1. When claim information is insufficient, then the system should communicate the limitation.
2. When document processing fails, then the system should display an appropriate error.
3. When an unauthorised user requests the summary, then the system should deny access.

### Business Rules
- AI summaries must be based on available claim information.
- AI must not independently determine claim approval or rejection.
- Adjusters remain responsible for reviewing the findings.

---

## US-026: Identify Missing Claim Information

**User Story:** As a claims adjuster, I want AI to identify missing claim information so that I can request clarification.

### Positive Scenarios
1. Given claim information is available, when the adjuster requests an analysis, then the system should identify potentially missing information.
2. The system should display the missing information in a readable format.
3. The adjuster should be able to review the findings.

### Negative Scenarios
1. When the claim contains insufficient information for analysis, then the system should communicate the limitation.
2. When analysis fails, then the system should display an appropriate error.
3. When an unauthorised user requests analysis, then the system should deny access.

### Business Rules
- Missing information must be evaluated against configured requirements.
- AI findings must be treated as recommendations for human review.

---

## US-027: Review AI Claim Findings

**User Story:** As a claims adjuster, I want to review AI-generated findings so that I can make informed decisions.

### Positive Scenarios
1. Given AI findings are available, when an authorised adjuster opens the findings, then the system should display the generated information.
2. The adjuster should be able to compare AI findings with available claim information.
3. The adjuster should be able to record review observations where supported.

### Negative Scenarios
1. When AI findings are unavailable, then the system should display an appropriate message.
2. When an unauthorised user attempts to access findings, then the system should deny access.
3. When AI findings contain incomplete information, then the system should communicate the limitation.

### Business Rules
- AI findings are advisory.
- Human adjusters retain final decision-making authority.
- Review activities should be auditable.

---

# 8. Customer Support Assistance

## US-028: Generate Customer Support Response

**User Story:** As a support employee, I want AI to generate customer support responses so that I can respond efficiently.

### Positive Scenarios
1. Given a support employee enters a customer query, when they request an AI-generated response, then the system should generate a suggested reply.
2. The generated response should be relevant to the supplied query and authorised knowledge sources.
3. The system should identify the response as an AI-generated draft.

### Negative Scenarios
1. When the input is empty, then the system should request a customer query.
2. When the AI service is unavailable, then the system should display an appropriate error.
3. When the request contains restricted information, then the system should apply configured security controls.

### Business Rules
- AI-generated responses are drafts.
- Employees must review responses before sending them.
- The system must not disclose confidential customer information.

---

## US-029: Edit AI-Generated Response

**User Story:** As a support employee, I want to edit AI-generated responses so that I can ensure accuracy before sending them.

### Positive Scenarios
1. Given an AI-generated draft is available, when the employee edits the response, then the system should allow permitted changes.
2. When the employee saves the edited response, then the system should retain the updated draft.
3. The employee should be able to review the final text before sending it.

### Negative Scenarios
1. When an empty response is submitted where content is required, then the system should display validation.
2. When an unauthorised user attempts to edit the response, then the system should deny access.
3. When saving fails, then the system should display an appropriate error.

### Business Rules
- Employees are responsible for reviewing the final response.
- AI-generated content must not be sent automatically without the required human approval.

---

# 9. Analytics and Reporting

## US-030: View Policy Dashboard

**User Story:** As an administrator, I want to view policy analytics so that I can monitor policy performance.

### Positive Scenarios
1. Given an authorised administrator opens the dashboard, when policy data is available, then the system should display policy analytics.
2. The dashboard should show available policy categories and status information.
3. When dashboard filters are applied, then the displayed results should reflect the selected filters.

### Negative Scenarios
1. When no policy data is available, then the dashboard should display an appropriate empty state.
2. When data retrieval fails, then the system should display an error.
3. When an unauthorised user attempts access, then the system should deny access.

### Business Rules
- Dashboard data must reflect available authorised records.
- Access must follow reporting permissions.
- Metrics must use agreed business definitions.

---

## US-031: View Claims Dashboard

**User Story:** As an administrator, I want to view claims analytics so that I can monitor claim operations.

### Positive Scenarios
1. Given an authorised administrator opens the dashboard, when claims data is available, then the system should display claim analytics.
2. The dashboard should display available claim statuses and category information.
3. When filters are applied, then the results should reflect the selected criteria.

### Negative Scenarios
1. When no claim data is available, then the dashboard should display an empty state.
2. When dashboard data cannot be retrieved, then the system should display an appropriate error.
3. When an unauthorised user attempts access, then the system should deny access.

### Business Rules
- Claim analytics must use consistent status definitions.
- Dashboard access must follow role-based permissions.

---

## US-032: View Claim Settlement Trends

**User Story:** As an administrator, I want to view claim settlement trends so that I can understand settlement performance.

### Positive Scenarios
1. Given settlement data is available, when an administrator opens the settlement report, then the system should display relevant trends.
2. The report should display available settlement metrics over the selected period.
3. When date filters are changed, then the report should update accordingly.

### Negative Scenarios
1. When settlement data is unavailable, then the system should display an appropriate message.
2. When an invalid reporting period is selected, then the system should display validation.
3. When an unauthorised user attempts access, then the system should deny access.

### Business Rules
- Settlement metrics must follow approved business definitions.
- Reports must use available and authorised data.
- Reporting periods must follow the configured date rules.

---

# 10. Authentication and Security

## US-033: User Login

**User Story:** As a registered user, I want to log in securely so that I can access authorised platform features.

### Positive Scenarios
1. Given a registered user enters valid credentials, when they submit the login form, then the system should authenticate the user.
2. When authentication succeeds, then the system should provide access according to the user's assigned role.
3. The system should allow the user to log out.

### Negative Scenarios
1. When invalid credentials are entered, then the system should deny login.
2. When mandatory login fields are missing, then the system should display validation messages.
3. When an inactive or disabled account attempts login, then the system should deny access according to account rules.

### Business Rules
- Authentication must be required for protected functionality.
- Users must access only authorised resources.
- Passwords must be stored securely using approved password-hashing mechanisms.

---

## US-034: Manage User Roles

**User Story:** As an administrator, I want to manage user roles so that users receive appropriate access permissions.

### Positive Scenarios
1. Given an authorised administrator opens user management, when they assign a permitted role to a user, then the system should save the role assignment.
2. When a role is updated successfully, then the system should apply the corresponding permissions.
3. The system should display the updated role information.

### Negative Scenarios
1. When an invalid role is selected, then the system should reject the update.
2. When an unauthorised user attempts role management, then the system should deny access.
3. When the selected user does not exist, then the system should display an appropriate error.

### Business Rules
- Only authorised administrators can manage roles.
- Users must not be able to grant themselves elevated privileges.
- Role changes should be recorded for audit purposes.

---

## US-035: View Audit Records

**User Story:** As an administrator, I want to view audit records so that I can track important system activities.

### Positive Scenarios
1. Given an authorised administrator opens the audit section, when audit records are available, then the system should display the permitted records.
2. The administrator should be able to review relevant activity information.
3. When filters are applied, then the system should display matching audit records.

### Negative Scenarios
1. When no audit records are available, then the system should display an appropriate message.
2. When an unauthorised user attempts access, then the system should deny access.
3. When audit data cannot be retrieved, then the system should display an appropriate error.

### Business Rules
- Audit records must be protected from unauthorised modification.
- Audit access must follow administrator permissions.
- Audit retention must follow the configured retention policy.

---

# 11. Cross-Functional Acceptance Criteria

The following criteria apply across the platform:

1. All protected operations must enforce authentication.
2. Role-based access control must be applied to restricted functionality.
3. Validation errors must be understandable to users.
4. System errors must not expose sensitive technical information.
5. Important business activities must be logged where audit requirements apply.
6. AI-generated content must be clearly identified.
7. AI-generated findings must be reviewable by authorised users.
8. AI must not independently make final insurance claim decisions.
9. Customer information must be protected against unauthorised access.
10. The system must provide appropriate feedback for successful and unsuccessful operations.

---

# 12. Open Business Decisions

The following items require confirmation before final implementation:

| ID | Open Decision | Status |
|---|---|---|
| OBD-001 | Confirm mandatory customer registration fields. | Open |
| OBD-002 | Confirm required policy fields for each insurance category. | Open |
| OBD-003 | Confirm insurance premium calculation formulas and rating factors. | Open |
| OBD-004 | Confirm claim eligibility and status-transition rules. | Open |
| OBD-005 | Confirm required supporting documents for each claim category. | Open |
| OBD-006 | Confirm maximum document upload size. | Open |

These decisions should be finalised with the relevant business stakeholders before the corresponding features are implemented.

---

# 13. Document Completion Criteria

This document will be considered ready for baseline approval when:

- All 35 user stories have acceptance criteria.
- Positive and negative scenarios are documented.
- Business-rule validations are included.
- User Story IDs match the User Stories document.
- Open business decisions are tracked.
- Relevant stakeholders review and approve the criteria.

**End of Document**
