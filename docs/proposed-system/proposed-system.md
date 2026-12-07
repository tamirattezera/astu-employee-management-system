# 3.0 PROPOSED SYSTEM

The proposed Employee Management System (EMS) is intended to improve the organization and coordination of employee-related administrative activities within the defined project context. It provides a centralized approach to managing employee information and supporting department management, position management, attendance management, leave management, and reporting.

The proposed system addresses the limitations identified in the existing-system analysis, particularly difficulties in retrieving records, maintaining consistent information, handling attendance records, tracking leave requests, coordinating administrative activities, and preparing reports.

The system defines interactions between employees, administrative staff, authorized approvers, and management according to their assigned permissions. Its requirements and models describe the expected system behavior and boundaries without prescribing a particular programming language, framework, database, or implementation technology.

## 3.1 Functional Requirements

The proposed Employee Management System shall provide functional capabilities through six integrated modules. Each module addresses specific employee-administration activities identified in the existing-system analysis.

The functional requirements are organized as follows:

### 3.1.1 Employee Management

The Employee Management module shall allow authorized administrative staff to create, view, update, and search employee records. Employees shall be able to view their own permitted personal and employment information.

### 3.1.2 Department Management

The Department Management module shall allow authorized administrative staff to create, view, update, and search department records. It shall also support maintaining associations between employees and departments.

### 3.1.3 Position Management

The Position Management module shall allow authorized administrative staff to create, view, update, and search position records. It shall support maintaining employee-position associations and viewing employees assigned to a selected position.

### 3.1.4 Attendance Management

The Attendance Management module shall support recording, viewing, correcting, and searching attendance records. Employees shall be able to view their own attendance records, while authorized administrative staff shall be able to generate attendance summaries for specified reporting periods.

Existing attendance records may only be corrected by administrative staff explicitly assigned attendance-correction permission.

### 3.1.5 Leave Management

The Leave Management module shall allow employees to submit leave requests and view and track their own requests. Authorized approvers shall be able to view assigned requests and process them by approving or rejecting them. Administrative staff shall be able to retrieve leave records according to their assigned permissions.

### 3.1.6 Reporting

The Reporting module shall support generating reports covering employee information, departments, position assignments, attendance, and leave requests. Successfully generated administrative reports shall be retained for later retrieval by authorized users.

### 3.1.7 Shared Authentication Capability

Authentication is a shared system capability supporting all four primary actors: Employee, Administrative Staff, Authorized Approver, and Management.

The system shall allow registered users to log in before accessing protected functions and allow authenticated users to log out and terminate their authenticated access. Authentication establishes the user's identity; it does not grant permissions beyond those assigned to the user.

This capability is cross-cutting and is not a seventh functional module. Account structure, credential design, and authentication technology remain outside the decisions established by this requirements baseline.

All functional capabilities shall operate subject to the approved role-permission rules. Access to protected information and operations shall be limited to users with the corresponding assigned permissions.

Detailed functional requirements will be documented separately in `docs/requirements/functional-requirements.md`.

## 3.2 Non-Functional Requirements

The proposed Employee Management System shall satisfy non-functional requirements to ensure that its functions are secure, usable, reliable, consistent, maintainable, compatible, and accessible.

The non-functional requirements are organized into the following categories:

### 3.2.1 Security and Privacy

The system shall restrict protected functions and information according to assigned permissions, require authentication before accessing protected functions, and protect confidential employee and leave information from unauthorized access.

### 3.2.2 Usability

The system shall provide consistent navigation and terminology, communicate successful and unsuccessful operations, and clearly identify missing or invalid information.

### 3.2.3 Reliability

The system shall preserve saved employee information, recorded or corrected attendance records, leave decisions and statuses, and successfully generated reports. It shall provide appropriate failure feedback and shall not communicate false success when an operation fails.

### 3.2.4 Data Integrity

The system shall maintain consistent employee information, validate required information, prevent assignments to nonexistent departments or positions, maintain consistent leave decisions and statuses, and ensure that reports accurately reflect their source records and selection criteria.

### 3.2.5 Maintainability

The system shall be organized around the six approved functional modules. It shall maintain consistent terminology, support traceability between requirements and system models, and prevent unintended changes across functional areas.

### 3.2.6 Compatibility

The system shall support operation in approved computing environments while maintaining equivalent information and functionality across those environments.

### 3.2.7 Accessibility

The system shall provide meaningful text labels, avoid using color as the only means of communicating information, maintain readable interface content, and support keyboard operation of essential functions.

Detailed non-functional requirements will be documented separately in `docs/requirements/non-functional-requirements.md`.

Specific performance targets, availability levels, recovery expectations, supported platforms, accessibility conformance standards, and usability evaluation measurements remain subject to further validation. No unsupported numerical targets or technical implementation constraints are assumed.

## 3.3 System Users / Actors

The proposed Employee Management System shall support four primary actors. Each actor interacts with the system according to their assigned responsibilities and permissions.

### 3.3.1 Employee

The Employee actor represents an individual whose information is managed by the system.

The employee shall be able to:

- View permitted personal and employment information.
- View their own attendance records.
- Submit leave requests.
- View their own leave requests.
- Track the status of their own leave requests.

Employees shall not have default permission to manage employee records, modify their own attendance records, or access administrative reports.

### 3.3.2 Administrative Staff

The Administrative Staff actor represents personnel responsible for employee-related administrative activities.

Administrative staff shall be able to:

- Create, view, update, and search employee records.
- Create, view, update, and search department records.
- Maintain employee-department associations.
- Create, view, update, and search position records.
- Maintain employee-position associations.
- Record, view, and search attendance records.
- Correct existing attendance records when explicitly assigned attendance-correction permission.
- Retrieve permitted leave records.
- Generate reports when assigned the corresponding reporting permissions.

### 3.3.3 Authorized Approver

The Authorized Approver actor represents a person assigned responsibility for processing specific leave requests.

The authorized approver shall be able to:

- View leave requests assigned to them.
- Approve assigned leave requests.
- Reject assigned leave requests.

An approver shall not automatically receive attendance-correction permission or unrestricted access to employee records and administrative reports.

### 3.3.4 Management

The Management actor represents personnel who require authorized reports to support administrative oversight and decision-making.

Management shall be able to generate and retrieve reports when the corresponding reporting permissions are explicitly assigned.

Management shall not automatically receive unrestricted permission to create, update, or manage individual employee records.

### 3.3.5 Role and Permission Control

The system shall restrict access to protected functions and information according to assigned permissions.

The four actors represent primary categories of system interaction rather than necessarily distinct organizational job titles. A user may hold multiple permissions where authorized.

All four actors use the shared Log In and Log Out capabilities. Successful authentication does not bypass the permissions assigned to the user.

Detailed actor responsibilities and use-case associations will be documented in `docs/requirements/system-users-and-actors.md`.

## 3.4 Diagrams / System Models

System models will provide visual representations of the proposed system's structure, behavior, interactions, and operational organization. They complement the functional and non-functional requirements by illustrating how the system is expected to behave and how its elements relate to one another.

The project maintains one overall conceptual use-case overview and four detailed formal UML Use Case diagrams. The detailed diagrams cover Employee, Department, and Position Management; Attendance and Leave Management; Reporting; and shared Authentication. The remaining required system models are planned for development according to the instructor's required structure.

### 3.4.1 Use Case Diagram and Use Case Descriptions

The overall conceptual overview summarizes actor access to the six business modules. Four detailed formal UML Use Case diagrams represent the interactions between the four primary actors and the proposed EMS:

- Employee, Department, and Position Management.
- Attendance and Leave Management.
- Reporting.
- Shared Authentication, covering Log In and Log Out.

The approved use-case inventory contains 36 unique use cases: 34 module use cases and two shared authentication use cases. The authentication use cases are counted once each, although all four primary actors participate in them.

Detailed descriptions specify preconditions, main success scenarios, alternative flows, postconditions, verification criteria, and related functional requirements.

The editable diagram sources are maintained in `diagrams/use-case/`, while detailed use-case descriptions are documented in `docs/requirements/use-case-descriptions.md`.

**Modeling note:** The overall conceptual overview uses Mermaid flowchart notation. The four detailed diagrams use formal UML Use Case notation.

### 3.4.2 Class Diagram

The Class Diagram will represent the conceptual classes of the proposed system, their important attributes, operations where applicable, and relationships.

It provides a structural view of the system's principal information entities and their associations.

### 3.4.3 Sequence Diagram

The Sequence Diagram will illustrate interactions between actors and system elements over time to complete selected operations.

It represents the order of messages and activities involved in selected system scenarios.

### 3.4.4 Component Diagram

The Component Diagram will illustrate the major logical components of the proposed EMS and the relationships or dependencies between them.

It provides a high-level view of the system's functional organization without prescribing a specific software framework or implementation technology.

### 3.4.5 Collaboration Diagram

The Collaboration Diagram will illustrate how participating objects or system elements interact to accomplish a selected operation.

It emphasizes the relationships and communication between participating elements. In modern UML terminology, this diagram is also known as a Communication Diagram.

### 3.4.6 Activity Diagram

The Activity Diagram will represent the workflow of selected system processes, including activities, decisions, alternative paths, and completion points.

It helps explain the sequence and flow of activities within important administrative operations.

### 3.4.7 State Chart Diagram

The State Chart Diagram will represent the possible states of a selected system entity and the events or conditions that cause transitions between those states.

It illustrates the lifecycle behavior of entities whose status changes during system operations.

### 3.4.8 Deployment Diagram

The Deployment Diagram will provide a conceptual representation of the proposed system's execution environment, deployment nodes, and communication relationships.

It describes the intended deployment organization at a conceptual level without committing the project to a particular infrastructure or technology implementation.
