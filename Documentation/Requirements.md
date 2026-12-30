# ResolveAI - Software Requirements

**Document version:** 1.0  
**Project:** Intelligent IT Service Management and Automation Platform  
**Author:** Zainab Afzal

## 1. Project Overview

ResolveAI is an AI-powered IT service management platform designed to streamline ticket management, improve operational efficiency and reduce manual administrative effort.

The platform enables employees to submit IT support tickets and allows administrators and IT engineers to manage, assign, investigate and resolve incidents.

A machine learning service analyses submitted tickets and recommends appropriate categories and priority levels. A rule-based automation engine uses these recommendations to route tickets to the relevant IT departments.

Administrators and IT engineers retain control over the process and can manually override AI-generated recommendations when necessary, ensuring reliable ticket management and human oversight.

The platform will also support REST API integrations, automated testing and cloud deployment.

## 2. Business Problem

Organizations may receive hundreds or thousands of IT support tickets daily, requiring administrators and IT engineers to manually categorize, prioritize and assign incidents to appropriate departments.

This manual process can be time-consuming and prone to human error, potentially resulting in:

- Delayed response and resolution times.
- Incorrect ticket assignments.
- Increased operational costs.
- Inconsistent service quality.
- Repetitive administrative workloads.

Repetitive administrative tasks can also reduce the time available for IT engineers to investigate and resolve technical issues.

ResolveAI aims to address these challenges through intelligent ticket classification, automated routing and workflow automation while maintaining human oversight.

## 3. Project Objectives

- Improve the efficiency of IT ticket management through intelligent automation.
- Reduce repetitive administrative tasks associated with ticket categorization, prioritization and assignment.
- Improve the consistency of ticket classification and routing.
- Provide employees with visibility into the status of their reported issues.
- Enable communication with external systems through REST APIs and webhooks.
- Develop a secure, reliable, maintainable and testable software application.
- Evaluate the effectiveness of machine learning recommendations using synthetic ticket data.

## 4. Target Users

### 4.1 Employees

Employees are the end users of the platform. They can submit IT support tickets, view their submitted tickets and monitor their status.

### 4.2 Administrators

Administrators are responsible for overseeing ticket management, assigning tickets to appropriate departments and engineers, managing user roles and configuring automation rules.

### 4.3 IT Engineers

IT engineers are responsible for investigating and resolving assigned tickets. They can update ticket statuses, record resolutions and override AI-generated recommendations for tickets they are authorized to manage.

## 5. Functional Requirements

### 5.1 Authentication and Authorisation

- **FR-001:** The system shall allow registered users to authenticate using valid credentials.
- **FR-002:** The system shall support three user roles: Employee, Administrator and IT Engineer.
- **FR-003:** The system shall restrict access to functionality and ticket information based on user roles and permissions.

### 5.2 Ticket Management

- **FR-004:** The system shall allow authenticated employees to create support tickets containing a title and description.
- **FR-005:** The system shall generate a unique identifier and creation timestamp for each ticket.
- **FR-006:** The system shall assign an initial status of OPEN to newly created tickets.
- **FR-007:** The system shall allow employees to view and track their own submitted tickets.
- **FR-008:** The system shall allow administrators to view all tickets and assign them to departments and IT engineers.
- **FR-009:** The system shall allow IT engineers to view tickets assigned to them.
- **FR-010:** The system shall allow authorized users to update ticket information and status according to defined permissions.
- **FR-011:** The system shall support the following ticket statuses: OPEN, IN_PROGRESS, RESOLVED and CLOSED.
- **FR-012:** The system shall support the following priority levels: LOW, MEDIUM, HIGH and CRITICAL.
- **FR-013:** The system shall allow authorized users to filter tickets by status, priority, category and department.

### 5.3 Artificial Intelligence and Automation

- **FR-014:** The system shall analyze ticket titles and descriptions using a machine learning service to recommend ticket categories.
- **FR-015:** The system shall recommend a priority level based on ticket information.
- **FR-016:** The system shall use predefined business rules to route tickets to appropriate departments.
- **FR-017:** The system shall allow authorized administrators and IT engineers to override AI-generated recommendations.
- **FR-018:** The system shall identify potentially duplicate tickets and present them as recommendations for human review.
- **FR-019:** The system shall allow tickets to be created and manually assigned when the AI service is unavailable.

### 5.4 API Integration

- **FR-020:** The system shall expose REST API endpoints for authorized ticket management operations.
- **FR-021:** The system shall support receiving ticket information from a simulated external system through a webhook.
- **FR-022:** The system shall validate incoming API and webhook requests before processing them.

### 5.5 Dashboard and Audit Logging

- **FR-023:** The system shall display ticket statistics, including ticket counts by status, priority and category.
- **FR-024:** The system shall record significant ticket changes, including assignments, status updates and AI recommendation overrides.
- **FR-025:** The system shall record the responsible user and timestamp for audited changes.

## 6. Non-Functional Requirements

### 6.1 Security

- **NFR-001:** The system shall store passwords using an appropriate password-hashing algorithm rather than plaintext.
- **NFR-002:** The system shall protect restricted API endpoints against unauthorized access.
- **NFR-003:** Sensitive configuration values, credentials and secrets shall not be stored in the source code repository.
- **NFR-004:** The deployed application shall use HTTPS for external communication.

### 6.2 Performance

- **NFR-005:** Standard ticket retrieval and creation API requests, excluding AI inference, should respond within two seconds for at least 95% of requests under a documented normal-load test scenario.

### 6.3 Reliability

- **NFR-006:** Core ticket management functionality shall remain available when the AI service is unavailable.
- **NFR-007:** Invalid requests shall produce appropriate HTTP status codes and consistent error responses without exposing internal implementation details.

### 6.4 Maintainability and Testability

- **NFR-008:** The application shall follow a modular architecture with clearly separated responsibilities.
- **NFR-009:** Critical business logic shall be covered by automated unit and integration tests.
- **NFR-010:** Automated tests shall execute through a continuous integration pipeline.

### 6.5 Usability

- **NFR-011:** The application shall provide a consistent web interface with clear navigation, validation messages and ticket status indicators.

### 6.6 Deployability and Documentation

- **NFR-012:** Application components shall support containerized deployment using Docker.
- **NFR-013:** REST API endpoints shall be documented using OpenAPI.
- **NFR-014:** The project repository shall contain instructions for local installation, configuration, testing and deployment.

## 7. User Stories

- **US-001:** As an employee, I want to create support tickets so that the IT department can investigate my technical issues.
- **US-002:** As an employee, I want to track the status of my tickets so that I can monitor the progress of my reported issues.
- **US-003:** As an administrator, I want to assign tickets to appropriate departments and engineers so that incidents reach the correct support teams.
- **US-004:** As an IT engineer, I want to view tickets assigned to me so that I can organize and prioritize my workload.
- **US-005:** As an IT engineer, I want to update ticket statuses and record resolutions so that employees and administrators can monitor progress.
- **US-006:** As an administrator, I want tickets to be automatically classified and routed so that repetitive administrative work is reduced.
- **US-007:** As an IT engineer, I want to override AI-generated recommendations so that incorrect classifications and priorities can be corrected.
- **US-008:** As an administrator, I want to view ticket statistics so that I can monitor the distribution and status of incidents.
- **US-009:** As an integration developer, I want to submit tickets through an API so that external systems can communicate with ResolveAI.
- **US-010:** As an administrator, I want to review ticket change history so that important actions remain traceable.

## 8. Project Scope

### 8.1 In Scope

- Web-based IT ticket management.
- User authentication and role-based authorization.
- Ticket creation, retrieval, updates and controlled closure.
- Department and engineer assignment.
- AI-powered ticket classification and priority recommendations.
- Potential duplicate ticket detection.
- Rule-based workflow automation.
- REST API and simulated webhook integrations.
- Basic dashboard and audit logging.
- Automated unit, integration and API testing.
- Docker containerisation.
- Continuous integration and deployment.
- Microsoft Azure deployment.
- Technical documentation.

### 8.2 Out of Scope

- Native mobile application development.
- Conversational AI chatbots.
- Integration with live employer systems.
- Automatic execution of real IT infrastructure changes.
- Enterprise billing and subscription management.
- Advanced multi-tenant architecture.
- Kubernetes orchestration.
- Large-scale distributed microservice architecture.

## 9. Assumptions and Constraints

### 9.1 Assumptions

- Users have access to a supported web browser.
- Users provide sufficient information when submitting tickets.
- Synthetic ticket data is available for model development and testing.
- Departments and ticket categories are predefined.
- Authorised IT engineers remain responsible for reviewing and resolving incidents.
- External system integrations can be simulated for development and demonstration purposes.

### 9.2 Constraints

- The project is developed independently by a single developer.
- The initial development timeframe is six to eight weeks.
- The application shall use synthetic data rather than confidential employer or customer information.
- Development shall prioritize essential MVP functionality.
- Cloud infrastructure and external services shall remain within a limited development budget.
- AI recommendations shall not perform unrestricted actions on real IT infrastructure.

## 10. Project Risks and Mitigation

| Risk | Mitigation |
|---|---|
| Development delays | Prioritise MVP functionality and maintain buffer time. |
| Inaccurate AI predictions | Evaluate model performance and provide manual override functionality. |
| AI service unavailability | Maintain manual ticket creation and assignment workflows. |
| Insufficient training data | Generate diverse synthetic ticket examples. |
| Security vulnerabilities | Apply secure development practices and automated security checks. |
| Excessive technical complexity | Introduce technologies incrementally and avoid unnecessary dependencies. |
| Unexpected cloud costs | Configure budget alerts and use appropriately sized cloud resources. |

## 11. MVP Acceptance Criteria

The MVP will be considered complete when:

- Users can authenticate and access functionality according to their assigned roles.
- Employees can create and track support tickets.
- Administrators can assign tickets to departments and engineers.
- IT engineers can update and resolve assigned tickets.
- The AI service can recommend ticket categories and priorities.
- Authorised users can override AI recommendations.
- Core ticket management remains functional when the AI service is unavailable.
- A simulated external system can submit tickets through an integration endpoint.
- Critical business workflows are covered by passing automated tests.
- The application can be deployed and demonstrated using synthetic data.
- Installation, architecture and API documentation are available in the project repository.