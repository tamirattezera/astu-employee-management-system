# Non-Functional Requirements

## 1. Introduction

This document specifies the non-functional requirements of the proposed ASTU Employee Management System (EMS).

Non-functional requirements describe the quality attributes, operational constraints, and expected behavior of the system. They complement the functional requirements by defining how the system should operate and the conditions under which its functions should be provided.

The requirements are organized into seven categories:

1. Security and Privacy
2. Usability
3. Reliability
4. Data Integrity
5. Maintainability
6. Compatibility
7. Accessibility

Each requirement has a unique identifier to support traceability and verification.

## 2. Security and Privacy Requirements

These requirements address authentication, authorization, and the protection of employee and administrative information.

| ID          | Non-functional requirement                                                                                                                   |
| ----------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| NFR-SEC-001 | The system shall allow protected operations only to users assigned the corresponding permissions.                                            |
| NFR-SEC-002 | The system shall prevent employees from viewing other employees' restricted personal or employment information unless explicitly authorized. |
| NFR-SEC-003 | The system shall restrict access to administrative reports according to assigned reporting permissions.                                      |
| NFR-SEC-004 | The system shall require users to authenticate before accessing protected system functions.                                                  |
| NFR-SEC-005 | The system shall restrict access to leave-request information according to assigned permissions.                                             |

## 3. Usability Requirements

These requirements address consistency, feedback, and the clarity of system interactions.

| ID          | Non-functional requirement                                                                                              |
| ----------- | ----------------------------------------------------------------------------------------------------------------------- |
| NFR-USA-001 | The system shall provide consistent navigation across the six approved functional modules, subject to user permissions. |
| NFR-USA-002 | The system shall use consistent terminology and labels across its functional modules.                                   |
| NFR-USA-003 | The system shall provide users with feedback indicating whether an operation has succeeded or failed.                   |
| NFR-USA-004 | The system shall identify invalid or missing required information when users submit information.                        |
| NFR-USA-005 | The system shall present functions and information according to the permissions assigned to each user.                  |

## 4. Reliability Requirements

These requirements address the preservation of information and the correctness of operation outcomes.

| ID          | Non-functional requirement                                                                      |
| ----------- | ----------------------------------------------------------------------------------------------- |
| NFR-REL-001 | The system shall preserve successfully saved employee information.                              |
| NFR-REL-002 | The system shall preserve recorded and corrected attendance information.                        |
| NFR-REL-003 | The system shall preserve recorded leave-request decisions and status information.              |
| NFR-REL-004 | The system shall retain successfully generated reports for later retrieval by authorized users. |
| NFR-REL-005 | The system shall not indicate that an operation succeeded when the operation has failed.        |

## 5. Data Integrity Requirements

These requirements address the consistency, validity, and accuracy of information maintained by the system.

| ID          | Non-functional requirement                                                                                               |
| ----------- | ------------------------------------------------------------------------------------------------------------------------ |
| NFR-DAT-001 | The system shall maintain consistent employee information across relevant system functions.                              |
| NFR-DAT-002 | The system shall reject information that is missing required values or contains invalid data.                            |
| NFR-DAT-003 | The system shall prevent employee-department associations from referencing nonexistent department records.               |
| NFR-DAT-004 | The system shall prevent employee-position associations from referencing nonexistent position records.                   |
| NFR-DAT-005 | The system shall maintain consistency between leave-request decisions and their recorded status.                         |
| NFR-DAT-006 | The system shall ensure that generated reports accurately reflect the source records and criteria used to generate them. |

## 6. Maintainability Requirements

These requirements address the organization and consistency of the proposed system specification and its functional areas.

| ID          | Non-functional requirement                                                                                                    |
| ----------- | ----------------------------------------------------------------------------------------------------------------------------- |
| NFR-MAI-001 | The system shall organize its functions according to the six approved functional modules.                                     |
| NFR-MAI-002 | The system specification shall use consistent terminology across requirements and system models.                              |
| NFR-MAI-003 | The system documentation shall maintain traceability among requirements, use cases, system models, and validation activities. |
| NFR-MAI-004 | Changes to one functional area shall not unintentionally alter the behavior of other functional areas.                        |

## 7. Compatibility Requirements

These requirements address the ability of the proposed system to operate consistently in its approved computing environments.

| ID          | Non-functional requirement                                                                                     |
| ----------- | -------------------------------------------------------------------------------------------------------------- |
| NFR-COM-001 | The system shall operate in the computing environments approved for the project.                               |
| NFR-COM-002 | The system shall provide equivalent information and core functions across its approved computing environments. |

## 8. Accessibility Requirements

These requirements address the accessibility and usability of system information and interactions.

| ID          | Non-functional requirement                                                                         |
| ----------- | -------------------------------------------------------------------------------------------------- |
| NFR-ACC-001 | The system shall provide meaningful text labels for relevant interface controls and information.   |
| NFR-ACC-002 | The system shall not use color as the sole means of communicating important information or status. |
| NFR-ACC-003 | The system shall present readable text and distinguishable interface elements.                     |
| NFR-ACC-004 | The system shall support keyboard operation of its essential functions.                            |

## 9. Open Non-Functional Requirement Decisions

The following decisions require further stakeholder clarification or agreement. No unsupported quantitative targets or environmental assumptions are introduced at this stage.

| ID          | Open decision            | Information required                                                              |
| ----------- | ------------------------ | --------------------------------------------------------------------------------- |
| OPEN-NFR-01 | Performance and workload | Expected number of users, workload, and acceptable response-time targets.         |
| OPEN-NFR-02 | Availability             | Expected operating hours and acceptable availability expectations.                |
| OPEN-NFR-03 | Recovery                 | Expected recovery behavior and acceptable recovery objectives following failures. |
| OPEN-NFR-04 | Compatibility            | Supported browsers, operating systems, and device categories.                     |
| OPEN-NFR-05 | Accessibility            | Applicable accessibility standard and required conformance level.                 |
| OPEN-NFR-06 | Usability evaluation     | Evaluation tasks, participant groups, and agreed usability evaluation criteria.   |

These decisions should be resolved through stakeholder validation before measurable acceptance targets are finalized.

## 10. Requirements Summary

| Category             | Requirement count |
| -------------------- | ----------------: |
| Security and Privacy |                 5 |
| Usability            |                 5 |
| Reliability          |                 5 |
| Data Integrity       |                 6 |
| Maintainability      |                 4 |
| Compatibility        |                 2 |
| Accessibility        |                 4 |
| **Total**            |            **31** |

## 11. Traceability

The non-functional requirements complement the functional requirements and apply across the relevant system modules.

Their relationships with system requirements, use cases, and validation activities are maintained in `docs/verification/requirements-traceability.md`.
