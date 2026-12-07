# Requirements Overview

## 1. Purpose

This document provides an overview of the requirements baseline for the proposed ASTU Employee Management System (EMS). It summarizes the system's functional scope, quality requirements, primary actors, use-case coverage, and requirements organization.

It serves as a navigation and reference document. The detailed requirement statements and use-case descriptions are maintained in their respective documents to avoid duplication.

## 2. Requirements Scope

The requirements baseline covers six approved functional modules:

| ID        | Functional Module     | Functional Requirements |
| --------- | --------------------- | ----------------------: |
| EMP       | Employee Management   |                       6 |
| DEP       | Department Management |                       6 |
| POS       | Position Management   |                       7 |
| ATT       | Attendance Management |                       7 |
| LEV       | Leave Management      |                       8 |
| REP       | Reporting             |                       7 |
| **Total** | **6 modules**         |                  **41** |

The requirements address employee records, organizational records, attendance, leave requests, and administrative reporting.

In addition to the six business modules, the system has a shared authentication capability represented by two functional requirements (FR-AUTH-001 and FR-AUTH-002). Authentication is cross-cutting and is not counted as a seventh module.

The system is specified at the requirements and conceptual-design level. Software implementation, database implementation, APIs, payroll, recruitment, biometric hardware, and full ERP functionality are outside the approved project scope.

## 3. Functional Requirements

The functional requirements define the services and operations the proposed system shall provide.

The six functional modules cover:

- **Employee Management:** Creating, viewing, updating, and searching employee records, including employees viewing their own permitted information.
- **Department Management:** Maintaining department records and employee-department associations.
- **Position Management:** Maintaining position records, employee-position associations, and assigned-employee information.
- **Attendance Management:** Recording, viewing, correcting, and searching attendance records, employee self-view, and attendance summaries.
- **Leave Management:** Submitting and tracking leave requests, viewing assigned requests, processing approval or rejection decisions, and retrieving permitted leave records.
- **Reporting:** Generating employee, department, position assignment, attendance, and leave reports, and retrieving previously generated reports.

Authentication is a shared capability used by all four primary actors to log in and log out. It does not add another business module.

The complete, individually identified functional requirements are maintained in `functional-requirements.md`.

## 4. Non-Functional Requirements

The non-functional requirements define quality attributes and constraints that apply across the proposed system.

| ID Prefix | Category             | Requirements |
| --------- | -------------------- | -----------: |
| SEC       | Security and Privacy |            5 |
| USA       | Usability            |            5 |
| REL       | Reliability          |            5 |
| DAT       | Data Integrity       |            6 |
| MAI       | Maintainability      |            4 |
| COM       | Compatibility        |            2 |
| ACC       | Accessibility        |            4 |
| **Total** | **7 categories**     |       **31** |

These requirements address permission enforcement, protection of information, consistent interactions, preservation of records, data correctness, maintainability, compatibility, and accessibility.

Six non-functional decisions remain open and are documented in `non-functional-requirements.md`. They concern performance targets, availability, recovery expectations, supported environments, accessibility conformance, and usability evaluation.

## 5. System Users and Actors

The proposed system has four primary actors:

| Actor ID | Actor                | Main Responsibilities                                                                                                           |
| -------- | -------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| A-01     | Employee             | View own permitted information and attendance; submit and track own leave requests.                                             |
| A-02     | Administrative Staff | Perform authorized employee and organizational record operations, attendance activities, leave-record retrieval, and reporting. |
| A-03     | Authorized Approver  | View assigned leave requests and approve or reject them.                                                                        |
| A-04     | Management           | Generate and retrieve administrative reports when assigned the corresponding permissions.                                       |

Access is controlled by assigned permissions rather than job titles alone. A user may hold multiple permissions where authorized.

All four actor categories use the shared Log In (UC-AUTH-001) and Log Out (UC-AUTH-002) use cases. Authentication does not grant permissions beyond those assigned to the user.

Important restrictions include:

- Employees cannot modify their own attendance records.
- Attendance correction requires explicitly assigned attendance-correction permission.
- Approvers may process only leave requests assigned to them unless separately authorized.
- Administrative reporting requires the corresponding reporting permission.
- Management does not automatically receive unrestricted access to individual employee records.

The actor responsibilities and access matrix are detailed in `system-users-and-actors.md`.

## 6. Use-Case Coverage

The approved use-case inventory contains 34 module use cases and two shared authentication use cases, for 36 unique use cases.

| Module                | Use Cases |
| --------------------- | --------: |
| Employee Management   |         5 |
| Department Management |         5 |
| Position Management   |         6 |
| Attendance Management |         6 |
| Leave Management      |         6 |
| Reporting             |         6 |
| Shared Authentication |         2 |
| **Total**             |    **36** |

The use cases describe the interactions between the primary actors and the proposed system. Each description includes preconditions, a main success scenario, alternative flows, postconditions, verification criteria, and related functional requirements.

The use-case descriptions are maintained in `use-case-descriptions.md`.

## 7. Requirements Identification and Traceability

Unique identifiers are used to organize and reference requirements and use cases.

| Identifier Pattern | Meaning                                      |
| ------------------ | -------------------------------------------- |
| FR-EMP-###         | Employee Management functional requirement   |
| FR-DEP-###         | Department Management functional requirement |
| FR-POS-###         | Position Management functional requirement   |
| FR-ATT-###         | Attendance Management functional requirement |
| FR-LEV-###         | Leave Management functional requirement      |
| FR-REP-###         | Reporting functional requirement             |
| FR-AUTH-###        | Shared authentication functional requirement |
| NFR-SEC-###        | Security and Privacy requirement             |
| NFR-USA-###        | Usability requirement                        |
| NFR-REL-###        | Reliability requirement                      |
| NFR-DAT-###        | Data Integrity requirement                   |
| NFR-MAI-###        | Maintainability requirement                  |
| NFR-COM-###        | Compatibility requirement                    |
| NFR-ACC-###        | Accessibility requirement                    |
| UC-XXX-###         | Use case belonging to a functional module    |
| UC-AUTH-###        | Shared authentication use case               |

The requirements follow this traceability relationship:

**Problem → Stakeholder Need → Functional Requirement → Use Case → System Model → Validation Check**

Each use case references the functional requirements it supports. The requirements and models are intended to remain consistent as the project progresses.

The current requirements audit confirms:

- 43 unique functional requirement IDs: 41 across six modules and 2 for shared authentication.
- All 43 functional requirements are referenced by use cases.
- No unreferenced functional requirements were identified.
- No invalid functional requirement references were identified.
- All 36 approved use cases are represented in the use-case descriptions: 34 module use cases and 2 shared authentication use cases.

## 8. Assumptions and Open Decisions

The project uses a hypothetical ASTU-associated organizational context. Institutional workflows, policies, statistics, and practices that have not been independently verified are treated as assumptions rather than established institutional facts.

Some business rules remain unresolved and must not be invented during modeling. These include:

- Department and position assignment cardinalities and reassignment rules.
- Attendance information fields, date/time granularity, and duplicate-record rules.
- Leave-request information, leave types, approver assignment rules, and permitted status transitions.
- Reporting criteria, output formats, and report-retention duration.
- The six open non-functional decisions identified in the non-functional requirements document.

These decisions require validation or explicit approval before they become binding requirements.

## 9. Requirements Document Organization

The requirements baseline is organized into the following detailed documents:

| Document                         | Purpose                                                                                |
| -------------------------------- | -------------------------------------------------------------------------------------- |
| `functional-requirements.md`     | Defines 43 functional requirements: 41 across six modules and 2 shared authentication requirements.                             |
| `non-functional-requirements.md` | Defines the 31 non-functional requirements and records open quality-related decisions. |
| `system-users-and-actors.md`     | Defines the four primary actors, their responsibilities, and permission model.         |
| `use-case-descriptions.md`       | Provides detailed descriptions of 36 use cases: 34 module use cases and 2 shared authentication use cases.                           |

This overview summarizes those documents and does not replace them.

## 10. Requirements Baseline Status

The functional requirements, non-functional requirements, primary actors, and use-case descriptions have been documented and reviewed as the current requirements baseline.

The baseline remains subject to refinement when unresolved business rules are validated and when subsequent system models are checked against the approved requirements.

**Document Status:** Requirements overview — prepared for repository review.
