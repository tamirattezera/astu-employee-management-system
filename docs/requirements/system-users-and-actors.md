# System Users and Actors

## 1. Introduction

This document identifies the users who interact with the proposed ASTU Employee Management System (EMS), describes their responsibilities, and defines their permitted interactions with the system.

The proposed system has four primary actors:

1. Employee
2. Administrative Staff
3. Authorized Approver
4. Management

An actor represents a role that interacts with the system. A role defines the permissions and responsibilities assigned to a user. One user may hold multiple permissions where authorized.

## 2. Primary Actors

### 2.1 Employee

**Description:** An employee is an individual whose employment-related information is maintained by the system.

**Responsibilities and permitted interactions:**

- View their own permitted personal and employment information.
- View their own attendance records.
- Submit leave requests.
- View and track the status of their own leave requests.

**Restrictions:**

- Cannot create, update, or manage employee records.
- Cannot manage department or position records.
- Cannot modify their own attendance records.
- Cannot access other employees' restricted information without explicit authorization.
- Cannot access administrative reports by default.

**Related use cases:**

- UC-EMP-005 — View Own Employee Information
- UC-ATT-005 — View Own Attendance
- UC-LEV-001 — Submit Leave Request
- UC-LEV-002 — View Own Leave Requests
- UC-LEV-006 — Track Leave Request Status
- UC-AUTH-001 — Log In
- UC-AUTH-002 — Log Out

### 2.2 Administrative Staff

**Description:** Administrative staff are users responsible for authorized employee and organizational record-management activities.

**Responsibilities and permitted interactions:**

- Create, view, update, and search employee records.
- Create, view, update, and search department records.
- Maintain employee-department associations.
- Create, view, update, and search position records.
- Maintain employee-position associations.
- View employees assigned to a selected position.
- Record and view attendance records.
- Search attendance records.
- Correct existing attendance records only when explicitly assigned attendance-correction permission.
- Generate attendance summaries when authorized.
- Retrieve leave records according to assigned permissions.
- Generate and retrieve administrative reports when assigned the corresponding reporting permissions.

**Restrictions:**

- Cannot perform protected operations without the corresponding permission.
- Attendance correction is not automatically granted to every administrative user.
- Access to leave records and reports is restricted according to assigned permissions.

**Related use cases:**

- UC-EMP-001 to UC-EMP-004
- UC-DEP-001 to UC-DEP-005
- UC-POS-001 to UC-POS-006
- UC-ATT-001 to UC-ATT-004
- UC-ATT-006
- UC-LEV-007
- UC-REP-001 to UC-REP-006, when reporting permission is assigned
- UC-AUTH-001 — Log In
- UC-AUTH-002 — Log Out

### 2.3 Authorized Approver

**Description:** An authorized approver is a user assigned permission to review and process specific leave requests.

**Responsibilities and permitted interactions:**

- View leave requests assigned to them.
- Approve or reject leave requests assigned to them.

**Restrictions:**

- Cannot process leave requests that are not assigned to them.
- Does not automatically receive attendance-correction permission.
- Does not automatically receive administrative record-management permissions.
- May generate or retrieve reports only when explicitly assigned the corresponding reporting permission.

**Related use cases:**

- UC-LEV-003 — View Assigned Leave Requests
- UC-LEV-004 — Process Leave Request
- UC-REP-001 to UC-REP-006, only when corresponding reporting permission is assigned
- UC-AUTH-001 — Log In
- UC-AUTH-002 — Log Out

### 2.4 Management

**Description:** Management represents users who may access authorized administrative reports for organizational information and oversight.

**Responsibilities and permitted interactions:**

- Generate authorized employee information reports.
- Generate authorized department reports.
- Generate authorized position assignment reports.
- Generate authorized attendance reports.
- Generate authorized leave request reports.
- Retrieve previously generated reports when authorized.

**Restrictions:**

- Report access requires explicitly assigned reporting permissions.
- Management does not automatically receive unrestricted access to individual employee records.
- Management does not automatically receive employee, department, position, attendance, or leave record-management permissions.

**Related use cases:**

- UC-REP-001 — Generate Employee Information Report
- UC-REP-002 — Generate Department Report
- UC-REP-003 — Generate Position Assignment Report
- UC-REP-004 — Generate Attendance Report
- UC-REP-005 — Generate Leave Request Report
- UC-REP-006 — Retrieve Previously Generated Report
- UC-AUTH-001 — Log In
- UC-AUTH-002 — Log Out

### 2.5 Shared Authentication Capability

All four primary actor categories must use the shared authentication capability:

- UC-AUTH-001 — Log In
- UC-AUTH-002 — Log Out

These use cases describe common system access behavior. They are shared by the four actors and counted once each in the overall use-case inventory. Authentication establishes the user's identity; it does not grant access beyond the user's assigned permissions.

Authentication is not a functional module and is therefore not an additional row in the actor-to-module access matrix.

## 3. Actor-to-Module Access Matrix

The following matrix summarizes the default actor interactions with the six functional modules.

| Functional module     | Employee                                | Administrative Staff                                   | Authorized Approver                         | Management                              |
| --------------------- | --------------------------------------- | ------------------------------------------------------ | ------------------------------------------- | --------------------------------------- |
| Employee Management   | View own permitted information          | Manage records when authorized                         | Only if separately authorized               | Only if separately authorized           |
| Department Management | No default access                       | Manage records when authorized                         | Only if separately authorized               | Only if separately authorized           |
| Position Management   | No default access                       | Manage records when authorized                         | Only if separately authorized               | Only if separately authorized           |
| Attendance Management | View own records                        | Record and view; correct only with explicit permission | No default access                           | Only if separately authorized           |
| Leave Management      | Submit and track own requests           | Retrieve permitted records                             | View and process assigned requests          | Only if separately authorized           |
| Reporting             | No default administrative report access | Generate and retrieve permitted reports                | Generate and retrieve reports if authorized | Generate and retrieve permitted reports |

**Matrix interpretation:**

- "Manage records" includes authorized create, view, update, and search operations where those functions are defined.
- "Only if separately authorized" means that access requires an explicitly assigned permission; it is not automatic.
- "No default access" describes the approved default role model and does not prevent a future, explicitly approved permission change.
- Employee access to own information is limited to the information and operations permitted by the requirements.

## 4. Role and Permission Control

The proposed system shall enforce the following role and permission principles:

1. Users shall only perform operations permitted by their assigned permissions.
2. A user's role or job title alone shall not imply unrestricted access to all system functions.
3. One user may hold multiple permissions where authorized.
4. Administrative operations shall require their corresponding permissions.
5. Attendance correction shall require explicitly assigned attendance-correction permission.
6. Authorized approvers shall only process leave requests assigned to them.
7. Reporting access shall require the corresponding reporting permission.
8. Employees shall only access their own permitted information and activities unless additional access is explicitly authorized.
9. Management shall not automatically receive unrestricted access to individual employee records.

## 5. Actor and Use-Case Traceability

The following table separates ordinary use cases from conditional reporting access.

| Actor / Permission Category | Primary Non-Reporting Use Cases | Conditional Reporting Use Cases |
| --- | ---: | ---: |
| Employee | 5 | — |
| Administrative Staff | 20 ordinary + 1 correction-gated | 6 |
| Authorized Approver | 2 | 6 |
| Management | — | 6 |

**Use-case count interpretation:**

- UC-ATT-003 is available only to administrative staff with explicitly assigned attendance-correction permission.
- UC-REP-001 through UC-REP-006 are shared use cases available to eligible users with the corresponding reporting permission.
- Reporting use cases are not separate use cases for each actor.
- The project contains 36 unique use cases: 34 across the six approved modules and 2 shared authentication use cases.
- UC-AUTH-001 and UC-AUTH-002 are available to all four primary actors and are counted once each, not once per actor.
- There are four primary actors; Authorized User is a permission-based reporting designation, not a fifth actor.

## 6. Scope and Assumptions

- The four actors represent the approved primary user categories.
- Permissions are assigned according to authorized responsibilities.
- A user may have more than one permission.
- The project does not assume specific institutional job titles, approval hierarchies, or organizational policies that have not been validated.
- Additional actors or permissions require stakeholder review and approval.

## 7. Traceability References

- Functional requirements: `docs/requirements/functional-requirements.md`
- Non-functional requirements: `docs/requirements/non-functional-requirements.md`
- Use-case descriptions: `docs/requirements/use-case-descriptions.md`
- Proposed System, Section 3.3: `docs/proposed-system/proposed-system.md`
- Use-case diagrams: `diagrams/use-case/`
