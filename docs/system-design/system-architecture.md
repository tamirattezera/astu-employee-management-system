# System Architecture — Conceptual View

## 1. Purpose

This document describes the conceptual architecture of the proposed ASTU Employee Management System (EMS).

It explains how the primary actors, functional modules, and information entities are organized and related. It provides a high-level structural reference for developing the remaining system models.

This architecture is conceptual and does not prescribe software implementation or deployment technologies.

## 2. Architecture Principles

The proposed architecture follows these principles:

1. **Requirements alignment:** The architecture must reflect the approved functional and non-functional requirements.
2. **Modular organization:** Each functional module has a defined responsibility.
3. **Separation of concerns:** User access, functional responsibilities, and information organization are considered separately.
4. **Permission-based access:** Users interact with system functions according to assigned permissions.
5. **Information consistency:** Related modules use consistent employee and organizational information.
6. **Scope control:** The architecture retains six approved business modules and treats shared authentication as a cross-cutting system capability, not an additional module.
7. **Uncertainty management:** Unresolved business rules and relationships remain open until validated.

## 3. Conceptual Architecture Overview

The proposed EMS is organized into four conceptual concerns:

- **User interaction:** Represents the four primary actors and their permitted interactions with the system.
- **Shared authentication:** Supports Log In and Log Out for all four primary actors before and after protected access.
- **Functional organization:** Represents the six modules responsible for the system's administrative activities.
- **Information organization:** Represents the six principal entities identified in the conceptual data model.

The actors use the shared authentication capability to establish and terminate authenticated access. They interact with the relevant functional modules according to their assigned permissions. The modules manage or use information represented by the conceptual entities.

Authentication is a cross-cutting capability, not a seventh functional module or an additional conceptual information entity.

### 3.1 Conceptual Architecture Diagram

```mermaid
flowchart TB
    subgraph ACTORS["Primary Actors"]
        EMP["Employee"]
        ADM["Administrative Staff"]
        APR["Authorized Approver"]
        MGT["Management"]
    end

    subgraph EMS["Proposed Employee Management System"]
        subgraph AUTH["Shared Authentication Capability"]
            AUTHCAP["Log In / Log Out"]
        end

        subgraph MODULES["Functional Modules"]
            EM["Employee Management"]
            DM["Department Management"]
            PM["Position Management"]
            AM["Attendance Management"]
            LM["Leave Management"]
            RM["Reporting"]
        end

        subgraph INFORMATION["Conceptual Information Entities"]
            E["Employee"]
            D["Department"]
            P["Position"]
            A["Attendance Record"]
            L["Leave Request"]
            R["Generated Report"]
        end
    end

    EMP -->|"Log In / Log Out"| AUTHCAP
    ADM -->|"Log In / Log Out"| AUTHCAP
    APR -->|"Log In / Log Out"| AUTHCAP
    MGT -->|"Log In / Log Out"| AUTHCAP

    EMP -->|"Own information"| EM
    EMP -->|"Own records"| AM
    EMP -->|"Own requests"| LM

    ADM -->|"Administrative permissions"| EM
    ADM -->|"Administrative permissions"| DM
    ADM -->|"Administrative permissions"| PM
    ADM -->|"Record/view/search; correction if permitted"| AM
    ADM -->|"Permitted retrieval"| LM
    ADM -.->|"If reporting permission assigned"| RM

    APR -->|"Assigned requests only"| LM
    APR -.->|"If reporting permission assigned"| RM

    MGT -.->|"If reporting permission assigned"| RM

    EM -. "manages" .-> E
    DM -. "manages" .-> D
    PM -. "manages" .-> P
    AM -. "manages" .-> A
    LM -. "manages" .-> L

    EM -. "employee information" .-> DM
    EM -. "employee information" .-> PM
    EM -. "employee information" .-> AM
    EM -. "employee information" .-> LM

    EM -. "relevant source information" .-> RM
    DM -. "relevant source information" .-> RM
    PM -. "relevant source information" .-> RM
    AM -. "relevant source information" .-> RM
    LM -. "relevant source information" .-> RM

    RM -. "retains" .-> R
```

**Diagram interpretation:** Solid arrows from actors to the shared authentication capability represent Log In and Log Out interactions. Other solid arrows represent actor-to-module access, with labels identifying the permitted scope. Dashed arrows represent conditional reporting access or conceptual information relationships. They do not represent technical interfaces or execution sequences.

The diagram is a high-level functional representation. It does not establish database structures, implementation components, or unresolved relationship cardinalities.

## 4. System Actors and Access

The architecture recognizes four primary actors. All four use the shared authentication capability to log in and log out. Successful authentication establishes identity but does not grant permissions beyond those assigned to the user.

| Actor                | Architectural Responsibility                                                                          |
| -------------------- | ----------------------------------------------------------------------------------------------------- |
| Employee             | Access own permitted employee information, attendance records, and leave-request functions            |
| Administrative Staff | Perform authorized employee, department, position, attendance, leave-record, and reporting activities |
| Authorized Approver  | Access assigned leave requests and process approval or rejection decisions                            |
| Management           | Generate and retrieve reports when assigned the corresponding permissions                             |

Access is governed by assigned permissions rather than job titles alone.

Important restrictions include:

- Employees cannot modify their own attendance records.
- Attendance correction requires explicitly assigned permission.
- Approvers can process leave requests assigned to them.
- Reporting requires the corresponding assigned permission.
- Management does not automatically receive unrestricted access to individual employee records.

A user may hold multiple permissions where authorized.

## 5. Functional Module Organization

The architecture contains six functional modules.

| Module                | Architectural Responsibility                                                |
| --------------------- | --------------------------------------------------------------------------- |
| Employee Management   | Maintains employee records and supports permitted employee self-view        |
| Department Management | Maintains department records and employee-department associations           |
| Position Management   | Maintains position records and employee-position associations               |
| Attendance Management | Manages attendance records, corrections, searches, and attendance summaries |
| Leave Management      | Manages leave requests and their approval or rejection processes            |
| Reporting             | Generates and retains reports using relevant information from other modules |

Each module has a distinct functional responsibility. Their relationships support coordinated employee-related administrative activities without introducing additional top-level modules.

## 6. Information Organization

The conceptual architecture uses six principal information entities.

| Entity            | Architectural Responsibility                                                |
| ----------------- | --------------------------------------------------------------------------- |
| Employee          | Represents employee information                                             |
| Department        | Represents department information                                           |
| Position          | Represents position information                                             |
| Attendance Record | Represents attendance information associated with employees                 |
| Leave Request     | Represents employee leave requests and their processing outcomes            |
| Generated Report  | Represents successfully generated reports retained for authorized retrieval |

The entities and their supported relationships are defined in `conceptual-data-model.md`.

Their detailed attributes, constraints, and cardinalities remain subject to validation where the approved requirements do not establish them.

## 7. Module Relationships and Information Flow

The modules are related through employee information, organizational associations, administrative activities, and reporting needs.

### 7.1 Employee and Organizational Information

Employee Management provides employee information used by Department Management, Position Management, Attendance Management, and Leave Management.

Department Management and Position Management maintain their respective organizational records and associations with employees.

The exact department and position assignment cardinalities remain unresolved.

### 7.2 Attendance and Leave Activities

Attendance Management manages employee attendance information and supports attendance summaries for specified reporting periods.

Leave Management manages employee leave requests and their processing by assigned approvers.

The detailed attendance information rules, leave-request fields, and approval workflow rules remain subject to validation.

### 7.3 Reporting Relationships

Reporting uses relevant information from Employee Management, Department Management, Position Management, Attendance Management, and Leave Management.

It supports the generation and authorized retrieval of employee, department, position assignment, attendance, and leave reports.

The Reporting module does not replace the source-record responsibilities of the other modules. Successfully generated reports are retained for later retrieval by authorized users.

The distinction between attendance summaries and attendance reports remains unresolved.

## 8. System Boundaries

The conceptual architecture includes six approved functional modules and a shared authentication capability. Authentication is cross-cutting and is not a seventh module.

The account structure, credential design, and authentication technology have not been specified. The question of whether system user accounts should be separate from employee records remains open under CD-05.

The following areas remain outside the project scope:

- Payroll processing.
- Recruitment management.
- Biometric hardware integration.
- Full university ERP functionality.
- Frontend and backend implementation.
- Database and API implementation.
- Selection of specific programming languages, frameworks, or infrastructure technologies.

The architecture describes the proposed system's conceptual organization, not an implemented application.

## 9. Architecture Constraints and Open Decisions

The architecture must remain consistent with the approved project requirements and design decisions.

The following unresolved conceptual decisions may affect future refinements:

- CD-01: Employee-department assignment cardinality.
- CD-02: Employee-position assignment cardinality.
- CD-03: Leave-request approver cardinality.
- CD-04: Whether approval decisions require a separate conceptual entity.
- CD-05: Whether system user accounts should be separate from employee records.
- CD-06: Report information and metadata retention requirements.
- CD-07: Whether attendance summaries and attendance reports are distinct outputs.

The six open non-functional decisions concerning performance, availability, recovery, compatibility, accessibility, and usability evaluation also remain applicable.

No unresolved decision is treated as an established architectural constraint.

## 10. Architecture Status

**Status:** Initial conceptual architecture prepared from the approved requirements, including the shared authentication capability, conceptual data model, system design overview, and design decisions register.

**Pending:** Validation of unresolved design decisions and development of the remaining required system models, including the Class, Sequence, Component, Communication, Activity, State Chart, and Deployment Diagrams.
