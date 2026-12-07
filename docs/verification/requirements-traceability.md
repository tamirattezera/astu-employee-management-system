# Requirements Traceability

## 1. Purpose and Approach

This document links the problems identified in the existing-system analysis to the proposed requirements, use cases, actors, system models, and validation activities.

**Traceability chain:** Problem → Stakeholder Need → Requirement → Use Case → System Model → Validation Check

Principles:
- Use approved identifiers consistently.
- Keep requirements, actors, and permissions consistent.
- Link requirements to relevant use cases and models.
- Treat coverage as demonstrated only when supporting evidence exists.
- Keep unresolved assumptions and decisions visible.

### Traceability Sources

- `docs/existing-system/existing-system.md`
- `docs/requirements/functional-requirements.md`
- `docs/requirements/non-functional-requirements.md`
- `docs/requirements/system-users-and-actors.md`
- `docs/requirements/use-case-descriptions.md`
- `docs/requirements/requirements-overview.md`
- `docs/proposed-system/proposed-system.md`
- `diagrams/`

Test scenarios and the validation plan remain related verification artifacts. Their actual contents must be inspected before they are treated as completed evidence.

## 2. Problem-to-Requirement Mapping

| Problem | Identified Problem | Related Functional Requirements |
| --- | --- | --- |
| P-01 | Difficulty retrieving employee, department, position, and attendance records | FR-EMP-004, FR-DEP-004, FR-POS-004, FR-ATT-004 |
| P-02 | Inconsistent or outdated employee, department, and position information | FR-EMP-001–003, FR-DEP-001–003, FR-POS-001–003 |
| P-03 | Errors and missing entries in attendance records | FR-ATT-001, FR-ATT-002, FR-ATT-003 |
| P-04 | Administrative delays in leave-request processing | FR-LEV-001, FR-LEV-003, FR-LEV-004 |
| P-05 | Difficulty tracking leave-request status | FR-LEV-002, FR-LEV-005, FR-LEV-006 |
| P-06 | Time-consuming manual preparation of reports | FR-ATT-006, FR-REP-001–006 |
| P-07 | Challenges maintaining confidentiality and controlling access | FR-EMP-006, FR-ATT-007, FR-LEV-008, FR-REP-007 |
| P-08 | Manual coordination between employee-management activities | FR-DEP-005, FR-POS-005, FR-POS-006, FR-REP-001–005 |

These mappings describe intended relationships. They do not independently prove that the proposed system has eliminated the identified problems. Institutional practices and proposed requirements remain subject to validation.

## 3. Functional Requirement-to-Use-Case Mapping

| Functional Requirement | Related Use Cases |
| --- | --- |
| FR-EMP-001 | UC-EMP-001 |
| FR-EMP-002 | UC-EMP-002 |
| FR-EMP-003 | UC-EMP-003 |
| FR-EMP-004 | UC-EMP-004 |
| FR-EMP-005 | UC-EMP-005 |
| FR-EMP-006 | UC-EMP-001–005 |
| FR-DEP-001 | UC-DEP-001 |
| FR-DEP-002 | UC-DEP-002 |
| FR-DEP-003 | UC-DEP-003 |
| FR-DEP-004 | UC-DEP-004 |
| FR-DEP-005 | UC-DEP-005 |
| FR-DEP-006 | UC-DEP-001–005 |
| FR-POS-001 | UC-POS-001 |
| FR-POS-002 | UC-POS-002 |
| FR-POS-003 | UC-POS-003 |
| FR-POS-004 | UC-POS-004 |
| FR-POS-005 | UC-POS-005 |
| FR-POS-006 | UC-POS-006 |
| FR-POS-007 | UC-POS-001–006 |
| FR-ATT-001 | UC-ATT-001 |
| FR-ATT-002 | UC-ATT-002 |
| FR-ATT-003 | UC-ATT-003 |
| FR-ATT-004 | UC-ATT-004 |
| FR-ATT-005 | UC-ATT-005 |
| FR-ATT-006 | UC-ATT-006 |
| FR-ATT-007 | UC-ATT-001–006 |
| FR-LEV-001 | UC-LEV-001 |
| FR-LEV-002 | UC-LEV-002 |
| FR-LEV-003 | UC-LEV-003, UC-LEV-004 |
| FR-LEV-004 | UC-LEV-004 |
| FR-LEV-005 | UC-LEV-004, UC-LEV-006 |
| FR-LEV-006 | UC-LEV-006 |
| FR-LEV-007 | UC-LEV-007 |
| FR-LEV-008 | UC-LEV-001–004, UC-LEV-006–007 |
| FR-REP-001 | UC-REP-001 |
| FR-REP-002 | UC-REP-002 |
| FR-REP-003 | UC-REP-003 |
| FR-REP-004 | UC-REP-004 |
| FR-REP-005 | UC-REP-005 |
| FR-REP-006 | UC-REP-001–006 |
| FR-REP-007 | UC-REP-001–006 |

### Coverage Summary

| Module | Functional Requirements | Use Cases |
| --- | ---: | ---: |
| Employee Management | 6 | 5 |
| Department Management | 6 | 5 |
| Position Management | 7 | 6 |
| Attendance Management | 7 | 6 |
| Leave Management | 8 | 6 |
| Reporting | 7 | 6 |
| **Total** | **41** | **34** |

Each functional requirement is represented by at least one use case. Permission requirements are associated with the protected use cases they constrain.

## 4. Use-Case-to-Actor Mapping

| Primary Actor / Permission Category | Use Cases |
| --- | --- |
| Employee | UC-EMP-005, UC-ATT-005, UC-LEV-001, UC-LEV-002, UC-LEV-006 |
| Administrative Staff | UC-EMP-001–004, UC-DEP-001–005, UC-POS-001–006, UC-ATT-001, UC-ATT-002, UC-ATT-004, UC-ATT-006, UC-LEV-007 |
| Administrative Staff with attendance-correction permission | UC-ATT-003 |
| Authorized Approver | UC-LEV-003, UC-LEV-004 |
| Authorized User with reporting permission | UC-REP-001–006 |

Actor conditions:

- There are four primary actors: Employee, Administrative Staff, Authorized Approver, and Management.
- UC-ATT-003 requires explicitly assigned attendance-correction permission.
- Approvers may process only assigned leave requests.
- UC-REP-001–006 are available to Administrative Staff, Authorized Approvers, and Management only when corresponding reporting permission is assigned.
- Authorized User is a permission-based designation, not an additional primary actor.
- Employees do not receive administrative reporting access by default.

The 34 use cases are unique system use cases. Reporting use cases are shared across eligible actors and must not be counted repeatedly.

## 5. Requirement-to-Model Mapping and Status

| Required Model | Related Requirements / Areas | Source Location | Recorded Status |
| --- | --- | --- | --- |
| Use Case Diagram | Six functional modules and authorized actors | `diagrams/use-case/` | Four source diagrams created, rendered, and visually reviewed |
| Class Diagram | Employee, Department, Position, Attendance, Leave Request, Report, and relationships | `diagrams/class/class-diagram.mmd` | Pending development and validation |
| Sequence Diagram | Employee, attendance, leave, and reporting interactions | `diagrams/sequence/` | Pending development and validation |
| Component Diagram | Six approved functional modules and dependencies | `diagrams/component/component-diagram.mmd` | Pending development and validation |
| Collaboration Diagram | Selected employee, attendance, leave, and reporting interactions | `diagrams/collaboration/collaboration-diagram.mmd` | Pending development and validation |
| Activity Diagram | Employee, attendance, leave, and reporting workflows | `diagrams/activity/` | Pending development and validation |
| State Chart Diagram | Leave-request lifecycle and transitions | `diagrams/state-chart/leave-request-state.mmd` | Pending development and validation |
| Deployment Diagram | Proposed conceptual execution environment | `diagrams/deployment/deployment-diagram.mmd` | Pending development and validation |

The four reviewed use-case sources are:

1. `use-case-diagram.mmd` — overall EMS overview.
2. `employee-department-position.mmd` — employee, department, and position.
3. `attendance-leave.mmd` — attendance and leave.
4. `reporting.mmd` — reporting.

The use-case sources use Mermaid flowchart-based, UML-inspired conventions. They are not native UML use-case notation. Remaining model statuses must be updated only after their actual sources have been inspected and validated. A filename alone does not establish completion.

### Non-Functional Modeling Considerations

| NFR Category | Modeling Considerations |
| --- | --- |
| Security and Privacy | Actor permissions and access restrictions |
| Usability | Consistent functions and understandable interactions |
| Reliability | Expected success and failure behavior |
| Data Integrity | Record relationships and consistency |
| Maintainability | Separation of the six functional modules |
| Compatibility | Intended operating environments |
| Accessibility | Accessible interactions and essential functions |

A diagram alone does not prove NFR compliance.

## 6. Open Decisions

### 6.1 Non-Functional Decisions

| Decision ID | Area | Unresolved Decision |
| --- | --- | --- |
| OPEN-NFR-01 | Performance | Expected workload and acceptable response-time targets |
| OPEN-NFR-02 | Availability | Required availability level and operating hours |
| OPEN-NFR-03 | Reliability and Recovery | Expected recovery behavior and acceptable recovery time |
| OPEN-NFR-04 | Compatibility | Supported browsers, operating systems, and devices |
| OPEN-NFR-05 | Accessibility | Applicable accessibility standard and conformance level |
| OPEN-NFR-06 | Usability | Evaluation tasks, participants, and acceptance criteria |

### 6.2 Functional and Business Decisions

| Area | Unresolved Decision |
| --- | --- |
| Employee Management | Required employee information fields and record constraints |
| Department Management | Department attributes and employee-to-department relationship constraints |
| Position Management | Position attributes and employee-to-position assignment constraints |
| Attendance Management | Attendance statuses, date/time granularity, and recording responsibility |
| Attendance Management | Additional attendance-correction rules beyond the approved permission restriction |
| Leave Management | Leave-request fields and applicable leave categories |
| Leave Management | Approver assignment and approval responsibility |
| Leave Management | Request cancellation and handling of decisions after submission |
| Leave Management | Whether leave balances or related calculations are within scope |
| Leave Management | Final request statuses and permitted transitions |
| Reporting | Required report formats and generation criteria |
| Reporting | Report retention duration and applicable policy |
| Reporting | Detailed permissions for each report category |

These are unresolved decisions, not additional approved requirements. Any scope change requires review and approval.

## 7. Validation Checks

| Check ID | Validation Check | Expected Result |
| --- | --- | --- |
| TV-001 | Problem-to-requirement coverage | All eight problems P-01–P-08 have documented mappings |
| TV-002 | Functional requirement coverage | All 41 functional requirements appear in the mapping |
| TV-003 | Use-case inventory | All 34 use cases are represented |
| TV-004 | Requirement-to-use-case validity | Every functional requirement has at least one valid use case |
| TV-005 | Actor coverage | All 34 use cases have an appropriate primary actor |
| TV-006 | Permission consistency | Actor associations respect the approved permission model |
| TV-007 | UML model inventory | All eight instructor-required model types have a source location and status |
| TV-008 | Model consistency | Models agree with approved requirements and scope |
| TV-009 | NFR coverage | All 31 NFRs and six open NFR decisions are accounted for |
| TV-010 | Validation artifacts | Test scenarios and validation plan provide appropriate planned coverage |
| TV-011 | Identifier consistency | No invalid or inconsistent problem, requirement, actor, or use-case identifiers |
| TV-012 | Open-decision visibility | Unresolved assumptions and business decisions remain documented |

Validation methods include document inspection, identifier checks, cross-document review, diagram inspection, validation-scenario review, and open-decision review.

### Current Baseline

| Item | Count / Status |
| --- | ---: |
| Existing-system problems | 8 |
| Functional requirements | 41 |
| Non-functional requirements | 31 |
| Open NFR decisions | 6 |
| Primary actors | 4 |
| Detailed use cases | 34 |
| Required UML model types | 8 |
| Reviewed use-case diagram sources | 4 |

The functional requirements and use-case descriptions have been audited. Corrected mappings require post-change verification. Seven other required model types remain recorded as pending development and validation.

Traceability is complete only when all required mappings are valid, models have been reviewed, validation evidence is available, and unresolved decisions remain clearly documented.

Update this document whenever an approved change affects a problem, requirement, actor, use case, model, or validation activity.
