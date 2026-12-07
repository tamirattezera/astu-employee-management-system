# Conceptual Data Model

## 1. Purpose

This document defines the conceptual data model for the ASTU Employee Management System (EMS), based on approved functional requirements.

It identifies the main information entities and their relationships. It is a conceptual model, not a database or implementation design.

## 2. Modeling Principles

- Include only entities supported by approved requirements.
- Use confirmed information and relationships.
- Do not invent cardinalities or business rules.
- Preserve unresolved decisions for later validation.
- Exclude implementation details.

## 3. Conceptual Entities

| Entity            | Supported Information                                                   | Unresolved Details                                                |
| ----------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------- |
| Employee          | Employee ID, name, personal and employment information                  | Required fields and constraints                                   |
| Department        | Department ID and name                                                  | Additional attributes and relationship constraints                |
| Position          | Position ID and title                                                   | Additional attributes and assignment constraints                  |
| Attendance Record | Employee association, attendance date and reporting-period context      | Statuses, date/time details and recording responsibility          |
| Leave Request     | Submitting employee, request information, status and processing outcome | Request fields, categories, approval rules and status transitions |
| Generated Report  | Report category, generated content and successful generation/retention  | Format, metadata, retention duration and retrieval criteria       |

## 4. Conceptual Relationships

| Relationship                        | Requirement Basis                             | Status                                                                     |
| ----------------------------------- | --------------------------------------------- | -------------------------------------------------------------------------- |
| Employee — Department               | Employee-department association               | Supported; cardinality unresolved                                          |
| Employee — Position                 | Employee-position assignment                  | Supported; cardinality unresolved                                          |
| Employee — Attendance Record        | Attendance records belong to employees        | One employee may have multiple records; detailed constraints unresolved    |
| Employee — Leave Request            | Employees submit and track their own requests | One employee may submit multiple requests; detailed constraints unresolved |
| Authorized Approver — Leave Request | Approvers process assigned requests           | Assignment cardinality and rules unresolved                                |
| Generated Report — EMS Information  | Reports use information from EMS modules      | Source relationships depend on report category                             |

## 5. Conceptual Model Diagram

The diagram shows the six approved entities. Multiplicities are omitted where requirements do not establish them.

```mermaid
classDiagram
    class Employee {
        Employee ID
        Name
        Personal information
        Employment information
    }

    class Department {
        Department ID
        Name
    }

    class Position {
        Position ID
        Title
    }

    class AttendanceRecord {
        Attendance date
        Reporting period
    }

    class LeaveRequest {
        Request information
        Status
        Processing outcome
    }

    class GeneratedReport {
        Report category
        Generated content
        Generation and retention information
    }

    Employee -- Department : associated with
    Employee -- Position : assigned to
    Employee -- AttendanceRecord : has records
    Employee -- LeaveRequest : submits

    GeneratedReport ..> Employee : may use information from
    GeneratedReport ..> Department : may use information from
    GeneratedReport ..> Position : may use information from
    GeneratedReport ..> AttendanceRecord : may use information from
    GeneratedReport ..> LeaveRequest : may use information from
```

**Approver note:** An authorized approver processes assigned leave requests. The approver is a system role, not an additional entity in the six-entity baseline. Its assignment rules require further validation.

## 6. Authorization Considerations

- Employees access their own permitted information and leave requests.
- Employees can view their own attendance records but cannot edit them.
- Authorized approvers process leave requests assigned to them.
- Attendance correction requires explicitly assigned permission.
- Report generation and retrieval require the relevant reporting permission.
- One user may hold multiple permissions.

## 7. Open Design Decisions

| ID    | Decision Requiring Validation                                        |
| ----- | -------------------------------------------------------------------- |
| CD-01 | Can an employee belong to multiple departments?                      |
| CD-02 | Can an employee hold multiple positions?                             |
| CD-03 | Can a leave request have multiple approvers?                         |
| CD-04 | Should approval decisions be modeled separately from leave requests? |
| CD-05 | Should system user accounts be separate from employee records?       |
| CD-06 | What report information and metadata must be retained?               |
| CD-07 | Are attendance summaries and attendance reports distinct outputs?    |

No answers are assumed for these questions.

## 8. Requirements Traceability

| Entity            | Related Requirements and Use Cases             |
| ----------------- | ---------------------------------------------- |
| Employee          | FR-EMP-001–006; UC-EMP-001–005                 |
| Department        | FR-DEP-001–006; UC-DEP-001–005                 |
| Position          | FR-POS-001–007; UC-POS-001–006                 |
| Attendance Record | FR-ATT-001–007; UC-ATT-001–006                 |
| Leave Request     | FR-LEV-001–008; UC-LEV-001–004, UC-LEV-006–007 |
| Generated Report  | FR-REP-001–007; UC-REP-001–006                 |

## 9. Model Status

**Status:** Initial six-entity conceptual baseline approved.

**Pending:** Validation of the seven open design decisions before detailed system modeling.
