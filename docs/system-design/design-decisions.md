# Design Decisions Register

## 1. Purpose

This document records approved design decisions and unresolved design questions for the ASTU Employee Management System (EMS).

It provides a reference for maintaining consistency across requirements and system models. It does not replace the detailed requirements or conceptual data model.

## 2. Decision Recording Principles

- Record decisions supported by approved project documents.
- Preserve existing identifiers for traceability.
- Distinguish approved decisions from unresolved questions.
- Do not treat assumptions as confirmed institutional policies.
- Record the source and rationale for each decision.
- Update decisions only after appropriate review and approval.
- Keep unresolved questions open until validated.

## 3. Approved Design Decisions

| ID     | Decision                                                                                                                                                                  | Rationale                                                                                 | Source                                           | Status   |
| ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ------------------------------------------------ | -------- |
| DD-001 | The system shall contain six functional modules: Employee Management, Department Management, Position Management, Attendance Management, Leave Management, and Reporting. | Establishes the approved functional scope.                                                | Project Foundation; Requirements Overview        | Approved |
| DD-002 | The system shall have four primary actors: Employee, Administrative Staff, Authorized Approver, and Management. Access shall be controlled by assigned permissions.       | Establishes the approved actor and permission model.                                      | System Users and Actors; Requirements Overview   | Approved |
| DD-003 | The conceptual data model shall begin with six principal entities: Employee, Department, Position, Attendance Record, Leave Request, and Generated Report.                | Establishes the approved initial conceptual entity baseline.                              | Conceptual Data Model                            | Approved |
| DD-004 | The conceptual data model shall describe information entities and relationships without prescribing database implementation.                                              | Maintains the distinction between conceptual analysis and implementation design.          | Conceptual Data Model                            | Approved |
| DD-005 | Attendance correction shall require explicitly assigned attendance-correction permission.                                                                                 | Protects attendance information from unauthorized modification.                           | Functional Requirements; System Users and Actors | Approved |
| DD-006 | Successfully generated reports shall be retained for later retrieval by authorized users.                                                                                 | Establishes the approved report-retention behavior without assuming a retention duration. | FR-REP-006; NFR-REL-004                          | Approved |
| DD-007 | The Reporting module shall use relevant information from other functional modules without replacing ownership of their source records.                                    | Maintains separation of functional responsibilities.                                      | System Design Overview; Conceptual Data Model    | Approved |
| DD-008 | Authentication shall be a shared system capability supporting Log In and Log Out for all four primary actors; it is not a seventh functional module. Account structure, credential design, and authentication technology remain unspecified. | Establishes common authenticated access while preserving permission-based authorization and the six-module scope. | FR-AUTH-001; FR-AUTH-002; UC-AUTH-001; UC-AUTH-002 | Approved |

These decisions establish the current design baseline. They do not resolve the open questions listed below.

## 4. Open Conceptual Design Decisions

The following questions remain unresolved and require validation.

| ID    | Decision Requiring Validation                                        | Information Required                                                                           | Status |
| ----- | -------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ------ |
| CD-01 | Can an employee belong to multiple departments?                      | Confirm department assignment rules and cardinality.                                           | Open   |
| CD-02 | Can an employee hold multiple positions?                             | Confirm position assignment rules and cardinality.                                             | Open   |
| CD-03 | Can a leave request have multiple approvers?                         | Confirm approver assignment and approval workflow rules.                                       | Open   |
| CD-04 | Should approval decisions be modeled separately from leave requests? | Determine whether approval decisions require independent information and lifecycle management. | Open   |
| CD-05 | Should system user accounts be separate from employee records?       | Clarify account attributes, ownership, and lifecycle requirements.                             | Open   |
| CD-06 | What report information and metadata must be retained?               | Confirm report content, metadata, and retention requirements.                                  | Open   |
| CD-07 | Are attendance summaries and attendance reports distinct outputs?    | Clarify their purposes and expected information.                                               | Open   |

No answers or additional entities are assumed for these questions.

## 5. Open Non-Functional Decisions

The following decisions remain open in the non-functional requirements baseline.

| ID          | Open Decision            | Information Required                                                              | Status |
| ----------- | ------------------------ | --------------------------------------------------------------------------------- | ------ |
| OPEN-NFR-01 | Performance and workload | Expected number of users, workload, and acceptable response-time targets.         | Open   |
| OPEN-NFR-02 | Availability             | Expected operating hours and acceptable availability expectations.                | Open   |
| OPEN-NFR-03 | Recovery                 | Expected recovery behavior and acceptable recovery objectives following failures. | Open   |
| OPEN-NFR-04 | Compatibility            | Supported browsers, operating systems, and device categories.                     | Open   |
| OPEN-NFR-05 | Accessibility            | Applicable accessibility standard and required conformance level.                 | Open   |
| OPEN-NFR-06 | Usability evaluation     | Evaluation tasks, participant groups, and agreed usability evaluation criteria.   | Open   |

These decisions require stakeholder clarification before measurable acceptance targets or design constraints are finalized.

## 6. Decision Review and Change Control

Design decisions shall be reviewed when:

- New stakeholder information becomes available.
- An unresolved business rule is validated.
- A requirements change affects the approved design baseline.
- A system model introduces a conflict with an existing decision.

Any approved change shall include its updated rationale, source, and status. Existing identifiers shall be retained when updating an existing decision. New identifiers shall be assigned only to genuinely new decisions.

Changes must remain consistent with the approved project scope and requirements.

## 7. Document Status

**Approved decisions:** 8

**Open conceptual decisions:** 7

**Open non-functional decisions:** 6

**Total recorded decisions and questions:** 21

**Status:** Initial design decisions register prepared from the approved requirements and conceptual design baseline.

**Pending:** Validation of all open decisions before they are incorporated into detailed system models.
