# System Design Overview

## 1. Purpose

This document provides a high-level overview of the proposed ASTU Employee Management System (EMS). It describes the system's conceptual organization, primary actors, functional modules, information entities, and relationships.

It establishes a common reference for developing the remaining system models. It does not define software implementation or database architecture.

## 2. Design Principles

The proposed system design follows these principles:

1. **Requirements alignment:** System models must reflect the approved functional and non-functional requirements.
2. **Separation of concerns:** Each functional module has a defined responsibility.
3. **Consistency:** System elements and relationships must use consistent terminology.
4. **Permission-based access:** Users access functions and information according to assigned permissions.
5. **Scope control:** The design retains six approved business modules and treats shared authentication as a cross-cutting capability, not an additional module.
6. **Traceability:** System models must be traceable to approved requirements and use cases.
7. **Uncertainty management:** Unresolved business rules must remain open until validated.

## 3. System Overview

The ASTU Employee Management System is a proposed information system for organizing employee-related information and supporting selected administrative activities within a hypothetical ASTU-associated organizational context.

The system consists of six integrated functional modules:

- Employee Management
- Department Management
- Position Management
- Attendance Management
- Leave Management
- Reporting

The modules support related administrative activities while maintaining their individual responsibilities.

A shared authentication capability supports Log In and Log Out for all four primary actors. Authentication establishes identity before protected access but does not grant permissions beyond those assigned to the user. It is not a seventh functional module.

The proposed system is an academic analysis and modeling project. Software implementation is outside the project scope.

## 4. System Actors

The system has four primary actors.

| Actor                | Main Responsibility                                                                        |
| -------------------- | ------------------------------------------------------------------------------------------ |
| Employee             | View own permitted information and attendance records; submit and track own leave requests |
| Administrative Staff | Manage authorized employee, department, position, attendance, and leave-record operations  |
| Authorized Approver  | View assigned leave requests and approve or reject them                                    |
| Management           | Generate and retrieve reports with assigned reporting permissions                          |

All four actors use the shared Log In and Log Out capability. Authentication establishes the user's identity but does not grant access beyond assigned permissions.

Access is controlled by assigned permissions rather than job titles alone. A user may hold multiple permissions where authorized.

Employees cannot modify their own attendance records. Attendance correction requires explicitly assigned permission. Approvers do not automatically receive attendance-correction permission or unrestricted reporting access.

## 5. Functional Organization

The proposed system is organized into six functional modules.

| Module                | Main Responsibilities                                                                                      |
| --------------------- | ---------------------------------------------------------------------------------------------------------- |
| Employee Management   | Create, view, update, and search employee records; support permitted employee self-view                    |
| Department Management | Maintain department records and employee-department associations                                           |
| Position Management   | Maintain position records, employee-position assignments, and assigned-employee information                |
| Attendance Management | Record, view, correct, and search attendance records; support employee self-view and attendance summaries  |
| Leave Management      | Submit, view, track, approve, reject, and retrieve leave requests according to assigned permissions        |
| Reporting             | Generate and retain employee, department, position, attendance, and leave reports for authorized retrieval |

Each module is responsible for its own functional activities. The modules are related through shared employee information, organizational associations, administrative processes, and reporting needs.

## 6. Information Organization

The conceptual data model identifies six principal information entities.

| Entity            | Main Responsibility                                                            |
| ----------------- | ------------------------------------------------------------------------------ |
| Employee          | Represents employee information managed by the system                          |
| Department        | Represents organizational department information                               |
| Position          | Represents position information and employee assignments                       |
| Attendance Record | Represents attendance information associated with employees                    |
| Leave Request     | Represents leave requests submitted by employees and their processing outcomes |
| Generated Report  | Represents successfully generated reports retained for authorized retrieval    |

The entities are connected through relationships identified in `conceptual-data-model.md`.

The detailed attributes, constraints, and cardinalities remain subject to validation where the approved requirements do not establish them.

## 7. Module Relationships

The six modules work together through related information and administrative activities.

- Employee Management provides employee information used by attendance, leave, and reporting activities.
- Department Management maintains department information and employee-department associations.
- Position Management maintains position information and employee-position associations.
- Attendance Management manages employee attendance records and supports attendance-related reporting.
- Leave Management manages employee leave requests and their approval or rejection processes.
- Reporting uses relevant information from the other functional modules to generate administrative reports.

The Reporting module does not replace or independently manage the source records maintained by the other modules.

The distinction between attendance summaries and attendance reports remains open for validation.

## 8. Authentication, Authorization and Access Control

The proposed system provides shared authentication and permission-based authorization.

All four primary actors shall be able to log in before accessing protected functions and log out to terminate authenticated access. Authentication establishes identity; authorization determines which operations and information the user may access.

The proposed system applies permission-based access control.

- Employees access their own permitted information and leave requests.
- Administrative Staff perform authorized record-management activities.
- Attendance correction is restricted to administrative staff with explicitly assigned correction permission.
- Authorized Approvers process leave requests assigned to them.
- Management accesses reports according to assigned reporting permissions.
- A user may hold multiple permissions where authorized.

These access rules apply across the relevant functional modules. Detailed responsibilities and restrictions are defined in the approved actor and functional-requirements documents.

## 9. Design Boundaries and Open Decisions

The system design retains six approved functional modules and includes shared authentication as a cross-cutting capability, not an additional module.

The account structure, credential design, and authentication technology remain unspecified. CD-05, concerning whether system user accounts should be separate from employee records, remains open.

The following areas are outside the current design scope:

- Payroll processing
- Recruitment management
- Biometric hardware integration
- Full university ERP functionality
- Frontend and backend implementation
- Database and API implementation
- Selection of specific implementation technologies

The following conceptual decisions remain unresolved:

| ID    | Open Decision                                                            |
| ----- | ------------------------------------------------------------------------ |
| CD-01 | Whether an employee can belong to multiple departments                   |
| CD-02 | Whether an employee can hold multiple positions                          |
| CD-03 | Whether a leave request can have multiple approvers                      |
| CD-04 | Whether approval decisions should be separate from leave requests        |
| CD-05 | Whether system user accounts should be separate from employee records    |
| CD-06 | What report information and metadata must be retained                    |
| CD-07 | Whether attendance summaries and attendance reports are distinct outputs |

These decisions must be validated before they become approved design constraints.

## 10. Model Status

**Status:** Initial system design overview prepared based on the approved requirements and conceptual data model.

**Pending:** Development and validation of the remaining required system models, including the Class, Sequence, Component, Communication, Activity, State Chart, and Deployment Diagrams.
