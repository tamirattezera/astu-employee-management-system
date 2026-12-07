# Functional Requirements

## 1. Introduction

This document specifies the functional requirements of the proposed ASTU Employee Management System (EMS). Functional requirements describe the services and operations that the system shall provide to its users.

The requirements are organized into six approved functional modules:

1. Employee Management
2. Department Management
3. Position Management
4. Attendance Management
5. Leave Management
6. Reporting

Each requirement has a unique identifier to support traceability, verification, and validation.

## 2. Employee Management Requirements

The Employee Management module supports the creation, viewing, updating, and searching of employee records while controlling access to employee information.

| ID         | Functional requirement                                                                                                |
| ---------- | --------------------------------------------------------------------------------------------------------------------- |
| FR-EMP-001 | The system shall allow authorized administrative staff to create employee records.                                    |
| FR-EMP-002 | The system shall allow authorized administrative staff to view employee records.                                      |
| FR-EMP-003 | The system shall allow authorized administrative staff to update employee records.                                    |
| FR-EMP-004 | The system shall allow authorized administrative staff to search employee records using Employee ID or employee name. |
| FR-EMP-005 | The system shall allow employees to view their own permitted personal and employment information.                     |
| FR-EMP-006 | The system shall restrict employee record management operations to users assigned the corresponding permissions.      |

## 3. Department Management Requirements

The Department Management module supports maintaining department records and employee-department associations.

| ID         | Functional requirement                                                                                                      |
| ---------- | --------------------------------------------------------------------------------------------------------------------------- |
| FR-DEP-001 | The system shall allow authorized administrative staff to create department records.                                        |
| FR-DEP-002 | The system shall allow authorized administrative staff to view department records.                                          |
| FR-DEP-003 | The system shall allow authorized administrative staff to update department records.                                        |
| FR-DEP-004 | The system shall allow authorized administrative staff to search department records using Department ID or department name. |
| FR-DEP-005 | The system shall allow authorized administrative staff to maintain associations between employees and departments.          |
| FR-DEP-006 | The system shall restrict department record management operations to users assigned the corresponding permissions.          |

## 4. Position Management Requirements

The Position Management module supports maintaining position records, employee-position associations, and information about employees assigned to positions.

| ID         | Functional requirement                                                                                                 |
| ---------- | ---------------------------------------------------------------------------------------------------------------------- |
| FR-POS-001 | The system shall allow authorized administrative staff to create position records.                                     |
| FR-POS-002 | The system shall allow authorized administrative staff to view position records.                                       |
| FR-POS-003 | The system shall allow authorized administrative staff to update position records.                                     |
| FR-POS-004 | The system shall allow authorized administrative staff to search position records using Position ID or position title. |
| FR-POS-005 | The system shall allow authorized administrative staff to maintain associations between employees and positions.       |
| FR-POS-006 | The system shall allow authorized administrative staff to view employees assigned to a selected position.              |
| FR-POS-007 | The system shall restrict position record management operations to users assigned the corresponding permissions.       |

## 5. Attendance Management Requirements

The Attendance Management module supports recording, viewing, correcting, and searching attendance records. It also supports employee access to personal attendance information and the generation of attendance summaries.

| ID         | Functional requirement                                                                                                                                      |
| ---------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| FR-ATT-001 | The system shall allow authorized administrative staff to record employee attendance.                                                                       |
| FR-ATT-002 | The system shall allow authorized administrative staff to view attendance records.                                                                          |
| FR-ATT-003 | The system shall allow administrative staff assigned attendance-correction permission to correct existing attendance records.                               |
| FR-ATT-004 | The system shall allow authorized administrative staff to search attendance records using Employee ID, employee name, attendance date, or reporting period. |
| FR-ATT-005 | The system shall allow employees to view their own attendance records.                                                                                      |
| FR-ATT-006 | The system shall allow authorized administrative staff to generate attendance summaries for a specified reporting period.                                   |
| FR-ATT-007 | The system shall restrict attendance operations to users assigned the corresponding permissions.                                                            |

**Attendance authorization constraint:** Employees shall not be permitted to modify their own attendance records. Administrative staff shall only correct existing attendance records when explicitly assigned attendance-correction permission. Authorized approvers shall not automatically receive attendance-correction permission.

## 6. Leave Management Requirements

The Leave Management module supports employee leave-request submission and tracking, authorized approval or rejection, and administrative retrieval of permitted leave records.

| ID         | Functional requirement                                                                                              |
| ---------- | ------------------------------------------------------------------------------------------------------------------- |
| FR-LEV-001 | The system shall allow employees to submit leave requests.                                                          |
| FR-LEV-002 | The system shall allow employees to view their own leave requests.                                                  |
| FR-LEV-003 | The system shall allow authorized approvers to view leave requests assigned to them.                                |
| FR-LEV-004 | The system shall allow authorized approvers to approve or reject leave requests assigned to them.                   |
| FR-LEV-005 | The system shall maintain the status of leave requests according to the recorded request-processing outcome.        |
| FR-LEV-006 | The system shall allow employees to track the status of their own leave requests.                                   |
| FR-LEV-007 | The system shall allow authorized administrative staff to retrieve leave records.                                   |
| FR-LEV-008 | The system shall restrict leave-request information and operations to users assigned the corresponding permissions. |

**Leave authorization constraint:** Employees may access their own leave requests. Approvers may access and process only requests assigned to them. Administrative staff may retrieve leave records according to their assigned permissions.

## 7. Reporting Requirements

The Reporting module supports generating and retrieving administrative reports using information maintained by the other functional modules.

| ID         | Functional requirement                                                                                         |
| ---------- | -------------------------------------------------------------------------------------------------------------- |
| FR-REP-001 | The system shall allow authorized users to generate employee information reports.                              |
| FR-REP-002 | The system shall allow authorized users to generate department reports.                                        |
| FR-REP-003 | The system shall allow authorized users to generate position assignment reports.                               |
| FR-REP-004 | The system shall allow authorized users to generate attendance reports for a specified reporting period.       |
| FR-REP-005 | The system shall allow authorized users to generate leave request reports.                                     |
| FR-REP-006 | The system shall retain successfully generated administrative reports for later retrieval by authorized users. |
| FR-REP-007 | The system shall restrict report generation and retrieval according to assigned reporting permissions.         |

**Reporting authorization constraint:** Administrative reports shall only be generated and retrieved by users assigned the corresponding reporting permissions. Employees shall not have default access to administrative reports unless explicitly authorized.

## 8. Shared Authentication Capability

Authentication is a shared system capability used by all four primary actors. It is not a seventh functional module.

| ID | Functional Requirement |
| --- | --- |
| FR-AUTH-001 | The system shall allow registered users to authenticate before accessing protected system functions. |
| FR-AUTH-002 | The system shall allow authenticated users to log out and terminate their authenticated access. |

These requirements establish the expected login and logout behavior without specifying account structure, credential design, authentication technology, or session-management rules.

## 9. General Authorization Rules

The following authorization rules apply across the functional modules:

1. Users shall only perform operations permitted by their assigned permissions.
2. Employees shall have access to their own permitted information and activities, not unrestricted access to other employees' records.
3. Administrative staff shall only perform protected administrative operations for which they have the required permissions.
4. Attendance correction requires explicitly assigned attendance-correction permission.
5. Authorized approvers shall only process leave requests assigned to them.
6. Management shall not automatically receive unrestricted access to individual employee records.
7. Reporting permissions shall be explicitly assigned and shall govern both report generation and retrieval.
8. A user may hold multiple permissions where authorized.

## 10. Requirements Summary

| Requirement group     | Requirement count |
| --------------------- | ----------------: |
| Employee Management   |                 6 |
| Department Management |                 6 |
| Position Management   |                 7 |
| Attendance Management |                 7 |
| Leave Management      |                 8 |
| Reporting             |                 7 |
| Shared Authentication |                 2 |
| **Total**             |            **43** |

## 11. Traceability

The functional requirements are linked to the approved use cases and the problems identified in the existing-system analysis.

The requirements traceability matrix is maintained in `docs/verification/requirements-traceability.md`.

The corresponding use-case descriptions are maintained in `docs/requirements/use-case-descriptions.md`.
