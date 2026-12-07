# Use Case Descriptions

## 1. Introduction

This document describes the approved use cases of the ASTU Employee Management System (EMS). Each use case explains how an actor interacts with the proposed system to achieve a specific goal.

The descriptions support functional requirements analysis, use-case modeling, system design, and validation.

Each use case includes:

- Use-case identifier and name
- Primary actor
- Preconditions
- Main success scenario
- Alternative flows
- Postconditions
- Verification criteria
- Related functional requirements

## 2. Employee Management Use Cases

### UC-EMP-001 — Create Employee Record

**Primary Actor:** Administrative Staff

**Preconditions:**

- The administrative user is authenticated.
- The user has permission to create employee records.

**Main Success Scenario:**

1. The administrative user selects the employee-management function.
2. The system presents the employee-record creation function.
3. The user enters the required employee information.
4. The user submits the information.
5. The system validates the submitted information.
6. The system creates the employee record.
7. The system confirms successful creation.

**Alternative Flows:**

- A1: Required information is missing or invalid. The system identifies the problem and requests correction.
- A2: The user does not have the required permission. The system denies the operation.
- A3: The record cannot be created because an operation fails. The system reports failure and does not indicate successful creation.

**Postconditions:**

- Success: The employee record is created and available for authorized operations.
- Failure: No successfully created record is reported.

**Verification Criteria:**

- An authorized administrative user can create an employee record using valid required information.
- The system rejects missing or invalid required information.
- A user without the required permission cannot create an employee record.

**Related Functional Requirements:** FR-EMP-001, FR-EMP-006

### UC-EMP-002 — View Employee Record

**Primary Actor:** Administrative Staff

**Preconditions:**

- The administrative user is authenticated.
- The user has permission to view employee records.

**Main Success Scenario:**

1. The administrative user selects employee management.
2. The user requests to view an employee record.
3. The system presents the available employee records permitted for the user.
4. The user selects an employee record.
5. The system displays the permitted information.
6. The user reviews the employee record.

**Alternative Flows:**

- A1: The requested employee record does not exist. The system informs the user.
- A2: The user does not have permission to view the record. The system denies access.
- A3: The record cannot be retrieved. The system reports the failure.

**Postconditions:**

- Success: The permitted employee information is displayed.
- Failure: No unauthorized employee information is disclosed.

**Verification Criteria:**

- An authorized administrative user can view an existing employee record.
- The system informs the user when the requested record does not exist.
- A user without the required permission cannot view restricted employee information.

**Related Functional Requirements:** FR-EMP-002, FR-EMP-006

### UC-EMP-003 — Update Employee Record

**Primary Actor:** Administrative Staff

**Preconditions:**

- The administrative user is authenticated.
- The user has permission to update employee records.
- The employee record exists.

**Main Success Scenario:**

1. The administrative user selects employee management.
2. The user locates and selects an employee record.
3. The system displays the permitted employee information.
4. The user modifies the information that needs updating.
5. The user submits the changes.
6. The system validates the updated information.
7. The system saves the changes.
8. The system confirms successful updating.

**Alternative Flows:**

- A1: The submitted information is missing required values or is invalid. The system identifies the problem and requests correction.
- A2: The selected employee record does not exist or cannot be retrieved. The system informs the user.
- A3: The user does not have the required permission. The system denies the operation.
- A4: The update fails. The system reports failure and does not indicate that the changes were saved.

**Postconditions:**

- Success: The employee record contains the successfully updated information.
- Failure: The system does not report an unsuccessful update as successful.

**Verification Criteria:**

- An authorized administrative user can update an existing employee record using valid information.
- Invalid or incomplete required information is rejected.
- A user without the required permission cannot update an employee record.
- The system reports whether the update succeeded or failed.

**Related Functional Requirements:** FR-EMP-003, FR-EMP-006

### UC-EMP-004 — Search Employee Records

**Primary Actor:** Administrative Staff

**Preconditions:**

- The administrative user is authenticated.
- The user has permission to search employee records.

**Main Success Scenario:**

1. The administrative user selects employee management.
2. The user opens the employee-record search function.
3. The user enters an Employee ID or employee name.
4. The user submits the search criteria.
5. The system searches the permitted employee records.
6. The system displays matching records.
7. The user selects a result if further review is required.

**Alternative Flows:**

- A1: No matching employee record is found. The system informs the user.
- A2: The search criteria are missing or invalid. The system requests valid criteria.
- A3: The user does not have the required permission. The system denies the search.
- A4: The search operation fails. The system reports the failure.

**Postconditions:**

- Success: Matching permitted employee records are displayed.
- No match: The system communicates that no matching record was found.
- Failure: The system does not present an unsuccessful search as successful.

**Verification Criteria:**

- An authorized administrative user can search using Employee ID.
- An authorized administrative user can search using employee name.
- The system displays matching permitted records.
- The system handles searches with no matching results.
- Users without search permission cannot perform the protected search.

**Related Functional Requirements:** FR-EMP-004, FR-EMP-006

### UC-EMP-005 — View Own Employee Information

**Primary Actor:** Employee

**Preconditions:**

- The employee is authenticated.
- The employee has an associated employee record.

**Main Success Scenario:**

1. The employee accesses the employee-information function.
2. The system identifies the authenticated employee.
3. The system retrieves the employee's own permitted information.
4. The system displays the information.
5. The employee reviews the displayed information.

**Alternative Flows:**

- A1: No employee record is associated with the authenticated user. The system informs the user that the information is unavailable.
- A2: The requested information cannot be retrieved. The system reports the failure.
- A3: The employee attempts to access another employee's restricted information. The system denies access unless the user has explicit authorization.

**Postconditions:**

- Success: The employee's own permitted information is displayed.
- Failure: Restricted information belonging to another employee is not disclosed.

**Verification Criteria:**

- An authenticated employee can view their own permitted employee information.
- The system does not disclose another employee's restricted information to an unauthorized employee.
- The system provides appropriate feedback when the employee record is unavailable.

**Related Functional Requirements:** FR-EMP-005, FR-EMP-006

## 3. Department Management Use Cases

### UC-DEP-001 — Create Department Record

**Primary Actor:** Administrative Staff

**Preconditions:**

- The administrative user is authenticated.
- The user has permission to create department records.

**Main Success Scenario:**

1. The administrative user selects department management.
2. The user requests to create a department record.
3. The system presents the department-record creation function.
4. The user enters the required department information.
5. The user submits the information.
6. The system validates the submitted information.
7. The system creates the department record.
8. The system confirms successful creation.

**Alternative Flows:**

- A1: Required information is missing or invalid. The system identifies the problem and requests correction.
- A2: The user does not have the required permission. The system denies the operation.
- A3: The creation operation fails. The system reports failure and does not indicate successful creation.

**Postconditions:**

- Success: The department record is created and available for authorized operations.
- Failure: The system does not report an unsuccessful creation as successful.

**Verification Criteria:**

- An authorized administrative user can create a department record using valid required information.
- The system rejects missing or invalid required information.
- A user without the required permission cannot create a department record.

**Related Functional Requirements:** FR-DEP-001, FR-DEP-006

### UC-DEP-002 — View Department Record

**Primary Actor:** Administrative Staff

**Preconditions:**

- The administrative user is authenticated.
- The user has permission to view department records.

**Main Success Scenario:**

1. The administrative user selects department management.
2. The user requests to view a department record.
3. The system presents available department records permitted for the user.
4. The user selects a department record.
5. The system displays the permitted department information.
6. The user reviews the department record.

**Alternative Flows:**

- A1: The requested department record does not exist. The system informs the user.
- A2: The user does not have permission to view the record. The system denies access.
- A3: The department record cannot be retrieved. The system reports the failure.

**Postconditions:**

- Success: The permitted department information is displayed.
- Failure: No unauthorized department information is disclosed.

**Verification Criteria:**

- An authorized administrative user can view an existing department record.
- The system informs the user when the requested department record does not exist.
- A user without the required permission cannot view restricted department information.

**Related Functional Requirements:** FR-DEP-002, FR-DEP-006

### UC-DEP-003 — Update Department Record

**Primary Actor:** Administrative Staff

**Preconditions:**

- The administrative user is authenticated.
- The user has permission to update department records.
- The department record exists.

**Main Success Scenario:**

1. The administrative user selects department management.
2. The user locates and selects a department record.
3. The system displays the permitted department information.
4. The user modifies the information that needs updating.
5. The user submits the changes.
6. The system validates the updated information.
7. The system saves the changes.
8. The system confirms successful updating.

**Alternative Flows:**

- A1: Required information is missing or invalid. The system identifies the problem and requests correction.
- A2: The selected department record does not exist or cannot be retrieved. The system informs the user.
- A3: The user does not have the required permission. The system denies the operation.
- A4: The update operation fails. The system reports failure and does not indicate that the changes were saved.

**Postconditions:**

- Success: The department record contains the successfully updated information.
- Failure: The system does not report an unsuccessful update as successful.

**Verification Criteria:**

- An authorized administrative user can update an existing department record using valid information.
- The system rejects invalid or incomplete required information.
- A user without the required permission cannot update a department record.
- The system reports whether the update succeeded or failed.

**Related Functional Requirements:** FR-DEP-003, FR-DEP-006

### UC-DEP-004 — Search Department Records

**Primary Actor:** Administrative Staff

**Preconditions:**

- The administrative user is authenticated.
- The user has permission to search department records.

**Main Success Scenario:**

1. The administrative user selects department management.
2. The user opens the department-record search function.
3. The user enters a Department ID or department name.
4. The user submits the search criteria.
5. The system searches the permitted department records.
6. The system displays matching records.
7. The user selects a result if further review is required.

**Alternative Flows:**

- A1: No matching department record is found. The system informs the user.
- A2: The search criteria are missing or invalid. The system requests valid criteria.
- A3: The user does not have the required permission. The system denies the search.
- A4: The search operation fails. The system reports the failure.

**Postconditions:**

- Success: Matching permitted department records are displayed.
- No match: The system communicates that no matching department record was found.
- Failure: The system does not present an unsuccessful search as successful.

**Verification Criteria:**

- An authorized administrative user can search using Department ID.
- An authorized administrative user can search using department name.
- The system displays matching permitted records.
- The system handles searches with no matching results.
- Users without search permission cannot perform the protected search.

**Related Functional Requirements:** FR-DEP-004, FR-DEP-006

### UC-DEP-005 — Associate Employee with Department

**Primary Actor:** Administrative Staff

**Preconditions:**

- The administrative user is authenticated.
- The user has permission to maintain employee-department associations.
- The employee record exists.
- The department record exists.

**Main Success Scenario:**

1. The administrative user selects department management.
2. The user requests to associate an employee with a department.
3. The system provides the employee and department records available for the operation.
4. The user selects the employee.
5. The user selects the department.
6. The user submits the association.
7. The system validates that the selected employee and department records exist.
8. The system records the employee-department association.
9. The system confirms successful association.

**Alternative Flows:**

- A1: The selected employee record does not exist. The system informs the user and does not create the association.
- A2: The selected department record does not exist. The system informs the user and does not create the association.
- A3: Required information is missing or invalid. The system requests correction.
- A4: The user does not have the required permission. The system denies the operation.
- A5: The association operation fails. The system reports failure and does not indicate successful association.

**Postconditions:**

- Success: The employee-department association is recorded.
- Failure: No invalid or unsuccessful association is reported as successfully recorded.

**Verification Criteria:**

- An authorized administrative user can associate an existing employee with an existing department.
- The system prevents an association from referencing a nonexistent employee or department.
- A user without the required permission cannot maintain employee-department associations.
- The system reports whether the association succeeded or failed.

**Related Functional Requirements:** FR-DEP-005, FR-DEP-006

## 4. Position Management Use Cases

### UC-POS-001 — Create Position Record

**Primary Actor:** Administrative Staff

**Preconditions:**

- The administrative user is authenticated.
- The user has permission to create position records.

**Main Success Scenario:**

1. The administrative user selects position management.
2. The user requests to create a position record.
3. The system presents the position-record creation function.
4. The user enters the required position information.
5. The user submits the information.
6. The system validates the submitted information.
7. The system creates the position record.
8. The system confirms successful creation.

**Alternative Flows:**

- A1: Required information is missing or invalid. The system identifies the problem and requests correction.
- A2: The user does not have the required permission. The system denies the operation.
- A3: The creation operation fails. The system reports failure and does not indicate successful creation.

**Postconditions:**

- Success: The position record is created and available for authorized operations.
- Failure: The system does not report an unsuccessful creation as successful.

**Verification Criteria:**

- An authorized administrative user can create a position record using valid required information.
- The system rejects missing or invalid required information.
- A user without the required permission cannot create a position record.

**Related Functional Requirements:** FR-POS-001, FR-POS-007

### UC-POS-002 — View Position Record

**Primary Actor:** Administrative Staff

**Preconditions:**

- The administrative user is authenticated.
- The user has permission to view position records.

**Main Success Scenario:**

1. The administrative user selects position management.
2. The user requests to view a position record.
3. The system presents available position records permitted for the user.
4. The user selects a position record.
5. The system displays the permitted position information.
6. The user reviews the position record.

**Alternative Flows:**

- A1: The requested position record does not exist. The system informs the user.
- A2: The user does not have permission to view the record. The system denies access.
- A3: The position record cannot be retrieved. The system reports the failure.

**Postconditions:**

- Success: The permitted position information is displayed.
- Failure: No unauthorized position information is disclosed.

**Verification Criteria:**

- An authorized administrative user can view an existing position record.
- The system informs the user when the requested position record does not exist.
- A user without the required permission cannot view restricted position information.

**Related Functional Requirements:** FR-POS-002, FR-POS-007

### UC-POS-003 — Update Position Record

**Primary Actor:** Administrative Staff

**Preconditions:**

- The administrative user is authenticated.
- The user has permission to update position records.
- The position record exists.

**Main Success Scenario:**

1. The administrative user selects position management.
2. The user locates and selects a position record.
3. The system displays the permitted position information.
4. The user modifies the information that needs updating.
5. The user submits the changes.
6. The system validates the updated information.
7. The system saves the changes.
8. The system confirms successful updating.

**Alternative Flows:**

- A1: Required information is missing or invalid. The system identifies the problem and requests correction.
- A2: The selected position record does not exist or cannot be retrieved. The system informs the user.
- A3: The user does not have the required permission. The system denies the operation.
- A4: The update operation fails. The system reports failure and does not indicate that the changes were saved.

**Postconditions:**

- Success: The position record contains the successfully updated information.
- Failure: The system does not report an unsuccessful update as successful.

**Verification Criteria:**

- An authorized administrative user can update an existing position record using valid information.
- The system rejects invalid or incomplete required information.
- A user without the required permission cannot update a position record.
- The system reports whether the update succeeded or failed.

**Related Functional Requirements:** FR-POS-003, FR-POS-007

### UC-POS-004 — Search Position Records

**Primary Actor:** Administrative Staff

**Preconditions:**

- The administrative user is authenticated.
- The user has permission to search position records.

**Main Success Scenario:**

1. The administrative user selects position management.
2. The user opens the position-record search function.
3. The user enters a Position ID or position title.
4. The user submits the search criteria.
5. The system searches the permitted position records.
6. The system displays matching records.
7. The user selects a result if further review is required.

**Alternative Flows:**

- A1: No matching position record is found. The system informs the user.
- A2: The search criteria are missing or invalid. The system requests valid criteria.
- A3: The user does not have the required permission. The system denies the search.
- A4: The search operation fails. The system reports the failure.

**Postconditions:**

- Success: Matching permitted position records are displayed.
- No match: The system communicates that no matching position record was found.
- Failure: The system does not present an unsuccessful search as successful.

**Verification Criteria:**

- An authorized administrative user can search using Position ID.
- An authorized administrative user can search using position title.
- The system displays matching permitted records.
- The system handles searches with no matching results.
- Users without search permission cannot perform the protected search.

**Related Functional Requirements:** FR-POS-004, FR-POS-007

### UC-POS-005 — Assign Position to Employee

**Primary Actor:** Administrative Staff

**Preconditions:**

- The administrative user is authenticated.
- The user has permission to maintain employee-position associations.
- The employee record exists.
- The position record exists.

**Main Success Scenario:**

1. The administrative user selects position management.
2. The user requests to assign a position to an employee.
3. The system provides the employee and position records available for the operation.
4. The user selects the employee.
5. The user selects the position.
6. The user submits the assignment.
7. The system validates that the selected employee and position records exist.
8. The system records the employee-position association.
9. The system confirms successful assignment.

**Alternative Flows:**

- A1: The selected employee record does not exist. The system informs the user and does not create the association.
- A2: The selected position record does not exist. The system informs the user and does not create the association.
- A3: Required information is missing or invalid. The system requests correction.
- A4: The user does not have the required permission. The system denies the operation.
- A5: The assignment operation fails. The system reports failure and does not indicate successful assignment.

**Postconditions:**

- Success: The employee-position association is recorded.
- Failure: No invalid or unsuccessful association is reported as successfully recorded.

**Verification Criteria:**

- An authorized administrative user can assign an existing position to an existing employee.
- The system prevents an association from referencing a nonexistent employee or position.
- A user without the required permission cannot maintain employee-position associations.
- The system reports whether the assignment succeeded or failed.

**Related Functional Requirements:** FR-POS-005, FR-POS-007

### UC-POS-006 — View Employees Assigned to Position

**Primary Actor:** Administrative Staff

**Preconditions:**

- The administrative user is authenticated.
- The user has permission to view employees assigned to positions.
- The selected position record exists.

**Main Success Scenario:**

1. The administrative user selects position management.
2. The user requests to view employees assigned to a position.
3. The system presents available position records permitted for the user.
4. The user selects a position.
5. The system retrieves employee records associated with the selected position.
6. The system displays the permitted employee information.
7. The user reviews the results.

**Alternative Flows:**

- A1: The selected position record does not exist. The system informs the user.
- A2: No employees are associated with the selected position. The system communicates that no associated employee records were found.
- A3: The user does not have the required permission. The system denies the operation.
- A4: The employee-position associations cannot be retrieved. The system reports the failure.

**Postconditions:**

- Success: The permitted employee information associated with the selected position is displayed.
- No associated employees: The system communicates that no associated employee records were found.
- Failure: The system does not disclose unauthorized employee information.

**Verification Criteria:**

- An authorized administrative user can view employees associated with an existing position.
- The system identifies when no employees are associated with the selected position.
- A user without the required permission cannot perform the operation.
- The system displays only permitted employee information.

**Related Functional Requirements:** FR-POS-006, FR-POS-007

## 5. Attendance Management Use Cases

### UC-ATT-001 — Record Employee Attendance

**Primary Actor:** Administrative Staff

**Preconditions:**

- The administrative user is authenticated.
- The user has permission to record attendance.
- The relevant employee record exists.

**Main Success Scenario:**

1. The administrative user selects attendance management.
2. The user requests to record employee attendance.
3. The system presents the attendance-recording function.
4. The user selects the employee.
5. The user enters the required attendance information.
6. The user submits the information.
7. The system validates the submitted information.
8. The system records the attendance information.
9. The system confirms successful recording.

**Alternative Flows:**

- A1: The selected employee record does not exist. The system informs the user and does not record attendance for that employee.
- A2: Required information is missing or invalid. The system identifies the problem and requests correction.
- A3: The user does not have the required permission. The system denies the operation.
- A4: The recording operation fails. The system reports failure and does not indicate successful recording.

**Postconditions:**

- Success: The attendance record is recorded and available for authorized operations.
- Failure: The system does not report an unsuccessful recording as successful.

**Verification Criteria:**

- An authorized administrative user can record attendance for an existing employee.
- The system rejects missing or invalid required information.
- The system prevents recording attendance against a nonexistent employee.
- A user without the required permission cannot record attendance.

**Related Functional Requirements:** FR-ATT-001, FR-ATT-007

### UC-ATT-002 — View Attendance Records

**Primary Actor:** Administrative Staff

**Preconditions:**

- The administrative user is authenticated.
- The user has permission to view attendance records.

**Main Success Scenario:**

1. The administrative user selects attendance management.
2. The user requests to view attendance records.
3. The system presents available attendance records permitted for the user.
4. The user selects an attendance record.
5. The system displays the permitted attendance information.
6. The user reviews the record.

**Alternative Flows:**

- A1: The requested attendance record does not exist. The system informs the user.
- A2: The user does not have permission to view the record. The system denies access.
- A3: The attendance record cannot be retrieved. The system reports the failure.

**Postconditions:**

- Success: The permitted attendance information is displayed.
- Failure: No unauthorized attendance information is disclosed.

**Verification Criteria:**

- An authorized administrative user can view an existing attendance record.
- The system informs the user when the requested record does not exist.
- A user without the required permission cannot view restricted attendance information.

**Related Functional Requirements:** FR-ATT-002, FR-ATT-007

### UC-ATT-003 — Correct Attendance Record

**Primary Actor:** Administrative Staff with explicitly assigned attendance-correction permission

**Preconditions:**

- The administrative user is authenticated.
- The user has explicitly assigned attendance-correction permission.
- The attendance record to be corrected exists.

**Main Success Scenario:**

1. The administrative user selects attendance management.
2. The user requests to correct an existing attendance record.
3. The system presents the available attendance records permitted for the user.
4. The user selects the existing attendance record.
5. The system displays the permitted attendance information.
6. The user enters the corrected information.
7. The user submits the correction.
8. The system validates the corrected information.
9. The system saves the correction.
10. The system confirms successful correction.

**Alternative Flows:**

- A1: The selected attendance record does not exist. The system informs the user and does not perform the correction.
- A2: Required information is missing or invalid. The system identifies the problem and requests correction.
- A3: The user does not have explicitly assigned attendance-correction permission. The system denies the operation.
- A4: The correction operation fails. The system reports failure and does not indicate that the correction was saved.

**Postconditions:**

- Success: The existing attendance record contains the successfully corrected information.
- Failure: The system does not report an unsuccessful correction as successful.

**Verification Criteria:**

- An administrative user with explicitly assigned attendance-correction permission can correct an existing attendance record.
- An administrative user without that permission cannot correct attendance.
- Employees cannot correct their own attendance records.
- Authorized approvers do not automatically receive attendance-correction permission.
- The system rejects missing or invalid required correction information.
- The system reports whether the correction succeeded or failed.

**Related Functional Requirements:** FR-ATT-003, FR-ATT-007

### UC-ATT-004 — Search Attendance Records

**Primary Actor:** Administrative Staff

**Preconditions:**

- The administrative user is authenticated.
- The user has permission to search attendance records.

**Main Success Scenario:**

1. The administrative user selects attendance management.
2. The user opens the attendance-record search function.
3. The user enters one or more supported search criteria: Employee ID, employee name, attendance date, or reporting period.
4. The user submits the search criteria.
5. The system searches the permitted attendance records.
6. The system displays matching records.
7. The user selects a result if further review is required.

**Alternative Flows:**

- A1: No matching attendance record is found. The system informs the user.
- A2: The search criteria are missing or invalid. The system requests valid criteria.
- A3: The user does not have the required permission. The system denies the search.
- A4: The search operation fails. The system reports the failure.

**Postconditions:**

- Success: Matching permitted attendance records are displayed.
- No match: The system communicates that no matching attendance records were found.
- Failure: The system does not present an unsuccessful search as successful.

**Verification Criteria:**

- An authorized administrative user can search attendance records using Employee ID.
- An authorized administrative user can search using employee name.
- An authorized administrative user can search using attendance date.
- An authorized administrative user can search using a reporting period.
- The system handles searches with no matching results.
- Users without search permission cannot perform the protected search.

**Related Functional Requirements:** FR-ATT-004, FR-ATT-007

### UC-ATT-005 — View Own Attendance

**Primary Actor:** Employee

**Preconditions:**

- The employee is authenticated.
- The employee has an associated employee record.

**Main Success Scenario:**

1. The employee accesses the attendance-management function.
2. The system identifies the authenticated employee.
3. The system retrieves the employee's own attendance records.
4. The system displays the permitted attendance information.
5. The employee reviews the displayed records.

**Alternative Flows:**

- A1: No employee record is associated with the authenticated user. The system informs the user that the information is unavailable.
- A2: No attendance records are available for the employee. The system communicates that no records were found.
- A3: The attendance records cannot be retrieved. The system reports the failure.
- A4: The employee attempts to access another employee's restricted attendance information. The system denies access unless explicitly authorized.

**Postconditions:**

- Success: The employee's own permitted attendance information is displayed.
- Failure: Restricted attendance information belonging to another employee is not disclosed.

**Verification Criteria:**

- An authenticated employee can view their own attendance records.
- The system does not disclose another employee's restricted attendance information to an unauthorized employee.
- The system provides appropriate feedback when no attendance records are available.
- Employees cannot modify their own attendance records through this use case.

**Related Functional Requirements:** FR-ATT-005, FR-ATT-007

### UC-ATT-006 — Generate Attendance Summary

**Primary Actor:** Administrative Staff

**Preconditions:**

- The administrative user is authenticated.
- The user has permission to generate attendance summaries.

**Main Success Scenario:**

1. The administrative user selects attendance management.
2. The user requests to generate an attendance summary.
3. The system presents the attendance-summary function.
4. The user specifies the reporting period.
5. The user submits the reporting criteria.
6. The system validates the specified reporting period.
7. The system retrieves the relevant permitted attendance records.
8. The system generates the attendance summary.
9. The system presents the generated summary to the user.

**Alternative Flows:**

- A1: The reporting period is missing or invalid. The system requests valid criteria.
- A2: No attendance records are available for the specified period. The system informs the user that no matching records were found.
- A3: The user does not have the required permission. The system denies the operation.
- A4: The summary-generation operation fails. The system reports the failure and does not indicate successful generation.

**Postconditions:**

- Success: An attendance summary for the specified reporting period is generated and presented.
- No matching records: The system communicates that no matching attendance records were found.
- Failure: The system does not report an unsuccessful generation as successful.

**Verification Criteria:**

- An authorized administrative user can generate an attendance summary for a specified reporting period.
- The system uses attendance records relevant to the specified period.
- The system handles periods with no matching attendance records.
- A user without the required permission cannot generate an attendance summary.
- The system reports whether summary generation succeeded or failed.

**Related Functional Requirements:** FR-ATT-006, FR-ATT-007

## 6. Leave Management Use Cases

UC-LEV-005 was retired during requirements review. Its identifier is intentionally unused and has not been reassigned.

### UC-LEV-001 — Submit Leave Request

**Primary Actor:** Employee

**Preconditions:**

- The employee is authenticated.
- The employee has an associated employee record.
- The employee has permission to submit leave requests.

**Main Success Scenario:**

1. The employee selects leave management.
2. The employee requests to submit a leave request.
3. The system presents the leave-request submission function.
4. The employee enters the required request information.
5. The employee submits the request.
6. The system validates the submitted information.
7. The system records the leave request.
8. The system confirms successful submission.

**Alternative Flows:**

- A1: Required information is missing or invalid. The system identifies the problem and requests correction.
- A2: The employee does not have the required permission. The system denies the operation.
- A3: The submission operation fails. The system reports failure and does not indicate successful submission.

**Postconditions:**

- Success: The leave request is recorded and available for authorized processing.
- Failure: The system does not report an unsuccessful submission as successful.

**Verification Criteria:**

- An authenticated employee can submit a leave request using valid required information.
- The system rejects missing or invalid required information.
- A user without the required permission cannot submit a leave request.
- The system reports whether submission succeeded or failed.

**Related Functional Requirements:** FR-LEV-001, FR-LEV-008

### UC-LEV-002 — View Own Leave Requests

**Primary Actor:** Employee

**Preconditions:**

- The employee is authenticated.
- The employee has an associated employee record.
- The employee has permission to view their own leave requests.

**Main Success Scenario:**

1. The employee selects leave management.
2. The employee requests to view their leave requests.
3. The system identifies the authenticated employee.
4. The system retrieves the employee's own leave requests.
5. The system displays the permitted request information.
6. The employee reviews the displayed requests.

**Alternative Flows:**

- A1: The employee has no recorded leave requests. The system communicates that no requests were found.
- A2: The employee does not have the required permission. The system denies access.
- A3: The leave requests cannot be retrieved. The system reports the failure.

**Postconditions:**

- Success: The employee's own permitted leave-request information is displayed.
- Failure: Leave-request information belonging to other employees is not disclosed without authorization.

**Verification Criteria:**

- An authenticated employee can view their own leave requests.
- The system communicates when no leave requests are available.
- The system prevents unauthorized access to another employee's leave requests.

**Related Functional Requirements:** FR-LEV-002, FR-LEV-008

### UC-LEV-003 — View Assigned Leave Requests

**Primary Actor:** Authorized Approver

**Preconditions:**

- The approver is authenticated.
- The approver has permission to view assigned leave requests.


**Main Success Scenario:**

1. The authorized approver selects leave management.
2. The approver requests to view assigned leave requests.
3. The system identifies the authenticated approver.
4. The system retrieves leave requests assigned to that approver.
5. The system displays the permitted request information.
6. The approver reviews the displayed requests.

**Alternative Flows:**

- A1: No leave requests are assigned to the approver. The system communicates that no assigned requests were found.
- A2: The approver does not have the required permission. The system denies access.
- A3: The assigned requests cannot be retrieved. The system reports the failure.
- A4: The approver attempts to access a request not assigned to them. The system denies access unless the user has explicit authorization.

**Postconditions:**

- Success: The approver's assigned leave requests are displayed.
- Failure: Requests outside the approver's authorization are not disclosed.

**Verification Criteria:**

- An authorized approver can view leave requests assigned to them.
- The system does not expose unassigned requests to an unauthorized approver.
- The system communicates when no assigned requests are available.
- A user without the required permission cannot access assigned leave requests.

**Related Functional Requirements:** FR-LEV-003, FR-LEV-008

### UC-LEV-004 — Process Leave Request

**Primary Actor:** Authorized Approver

**Preconditions:**

- The approver is authenticated.
- The approver has permission to process leave requests.
- The leave request exists and is assigned to the approver.
- The request is available for processing under the system's approved rules.

**Main Success Scenario:**

1. The authorized approver selects leave management.
2. The approver views assigned leave requests.
3. The approver selects a leave request.
4. The system displays the permitted request information.
5. The approver reviews the request.
6. The approver chooses to approve or reject the request.
7. The approver submits the decision.
8. The system validates the approver's authorization and the request's eligibility for processing.
9. The system records the decision.
10. The system updates the request status according to the recorded decision.
11. The system confirms successful processing.

**Alternative Flows:**

- A1: The request does not exist or cannot be retrieved. The system informs the approver.
- A2: The request is not assigned to the approver. The system denies the operation.
- A3: The approver does not have the required permission. The system denies the operation.
- A4: The request is not available for processing under the approved rules. The system informs the approver and does not record a new decision.
- A5: The approver does not submit a decision. The system does not process the request.
- A6: The processing operation fails. The system reports failure and does not indicate successful processing.

**Postconditions:**

- Success: The approval or rejection decision is recorded, and the request status reflects the recorded outcome.
- Failure: The system does not report an unsuccessful processing operation as successful.

**Verification Criteria:**

- An authorized approver can approve an assigned leave request.
- An authorized approver can reject an assigned leave request.
- An approver cannot process a request that is not assigned to them unless explicitly authorized.
- The system records the decision and maintains a consistent request status.
- The system reports whether processing succeeded or failed.

**Related Functional Requirements:** FR-LEV-003, FR-LEV-004, FR-LEV-005, FR-LEV-008

### UC-LEV-006 — Track Leave Request Status

**Primary Actor:** Employee

**Preconditions:**

- The employee is authenticated.
- The employee has an associated employee record.
- The employee has permission to track their own leave requests.

**Main Success Scenario:**

1. The employee selects leave management.
2. The employee requests to track a leave request.
3. The system identifies the authenticated employee.
4. The system retrieves the employee's own leave requests.
5. The employee selects a leave request.
6. The system displays the permitted request information and its current recorded status.
7. The employee reviews the status.

**Alternative Flows:**

- A1: The selected leave request does not exist or does not belong to the employee. The system denies access or informs the employee that the request is unavailable.
- A2: No leave requests are available. The system communicates that no requests were found.
- A3: The status information cannot be retrieved. The system reports the failure.
- A4: The employee attempts to track another employee's request. The system denies access unless explicitly authorized.

**Postconditions:**

- Success: The employee's own permitted leave-request status is displayed.
- Failure: Unauthorized leave-request information is not disclosed.

**Verification Criteria:**

- An employee can track the recorded status of their own leave requests.
- The system displays the status associated with the selected request.
- The system prevents unauthorized tracking of another employee's leave request.
- The system communicates when the request or status is unavailable.

**Related Functional Requirements:** FR-LEV-005, FR-LEV-006, FR-LEV-008

### UC-LEV-007 — Retrieve Leave Records

**Primary Actor:** Administrative Staff

**Preconditions:**

- The administrative user is authenticated.
- The user has permission to retrieve leave records.

**Main Success Scenario:**

1. The administrative user selects leave management.
2. The user requests to retrieve leave records.
3. The system presents the permitted leave-record retrieval function.
4. The user specifies the available retrieval criteria, where applicable.
5. The user submits the request.
6. The system retrieves leave records permitted for the user.
7. The system displays the retrieved information.
8. The administrative user reviews the records.

**Alternative Flows:**

- A1: No matching leave records are found. The system informs the user.
- A2: The submitted retrieval criteria are missing or invalid. The system requests valid criteria.
- A3: The user does not have the required permission. The system denies access.
- A4: The leave records cannot be retrieved. The system reports the failure.

**Postconditions:**

- Success: The permitted leave records are retrieved and displayed.
- No match: The system communicates that no matching records were found.
- Failure: The system does not present an unsuccessful retrieval as successful.

**Verification Criteria:**

- An authorized administrative user can retrieve permitted leave records.
- The system handles requests with no matching records.
- A user without the required permission cannot retrieve restricted leave records.
- The system reports whether retrieval succeeded or failed.

**Related Functional Requirements:** FR-LEV-007, FR-LEV-008

## 7. Reporting Use Cases

### UC-REP-001 — Generate Employee Information Report

**Primary Actor:** Authorized User (Administrative Staff, Authorized Approver, or Management with the corresponding reporting permission)

**Preconditions:**

- The user is authenticated.
- The user has permission to generate employee information reports.

**Main Success Scenario:**

1. The authorized user selects the reporting function.
2. The user requests to generate an employee information report.
3. The system presents the employee information report function.
4. The user provides the available report criteria, where applicable.
5. The user submits the report request.
6. The system validates the submitted criteria.
7. The system retrieves the relevant employee information permitted for the user.
8. The system generates the employee information report.
9. The system retains the successfully generated report.
10. The system presents the report to the user.

**Alternative Flows:**

- A1: The submitted criteria are missing or invalid. The system identifies the problem and requests correction.
- A2: No matching employee information is available. The system informs the user.
- A3: The user does not have the required reporting permission. The system denies the operation.
- A4: The report-generation operation fails. The system reports failure and does not indicate successful generation.

**Postconditions:**

- Success: The employee information report is generated, retained, and presented to the authorized user.
- Failure: The system does not report an unsuccessful generation as successful.

**Verification Criteria:**

- An authorized user with employee-report permission can generate an employee information report.
- The report reflects the relevant permitted employee information.
- The system denies report generation to users without the required permission.
- A successfully generated report is retained for later authorized retrieval.
- The system reports whether generation succeeded or failed.

**Related Functional Requirements:** FR-REP-001, FR-REP-006, FR-REP-007

### UC-REP-002 — Generate Department Report

**Primary Actor:** Authorized User (Administrative Staff, Authorized Approver, or Management with the corresponding reporting permission)

**Preconditions:**

- The user is authenticated.
- The user has permission to generate department reports.

**Main Success Scenario:**

1. The authorized user selects the reporting function.
2. The user requests to generate a department report.
3. The system presents the department report function.
4. The user provides the available report criteria, where applicable.
5. The user submits the report request.
6. The system validates the submitted criteria.
7. The system retrieves the relevant department information permitted for the user.
8. The system generates the department report.
9. The system retains the successfully generated report.
10. The system presents the report to the user.

**Alternative Flows:**

- A1: The submitted criteria are missing or invalid. The system identifies the problem and requests correction.
- A2: No matching department information is available. The system informs the user.
- A3: The user does not have the required reporting permission. The system denies the operation.
- A4: The report-generation operation fails. The system reports failure and does not indicate successful generation.

**Postconditions:**

- Success: The department report is generated, retained, and presented to the authorized user.
- Failure: The system does not report an unsuccessful generation as successful.

**Verification Criteria:**

- An authorized user with department-report permission can generate a department report.
- The report reflects the relevant department information.
- The system denies report generation to users without the required permission.
- A successfully generated report is retained for later authorized retrieval.
- The system reports whether generation succeeded or failed.

**Related Functional Requirements:** FR-REP-002, FR-REP-006, FR-REP-007

### UC-REP-003 — Generate Position Assignment Report

**Primary Actor:** Authorized User (Administrative Staff, Authorized Approver, or Management with the corresponding reporting permission)

**Preconditions:**

- The user is authenticated.
- The user has permission to generate position assignment reports.

**Main Success Scenario:**

1. The authorized user selects the reporting function.
2. The user requests to generate a position assignment report.
3. The system presents the position assignment report function.
4. The user provides the available report criteria, where applicable.
5. The user submits the report request.
6. The system validates the submitted criteria.
7. The system retrieves the relevant position assignment information permitted for the user.
8. The system generates the position assignment report.
9. The system retains the successfully generated report.
10. The system presents the report to the user.

**Alternative Flows:**

- A1: The submitted criteria are missing or invalid. The system identifies the problem and requests correction.
- A2: No matching position assignment information is available. The system informs the user.
- A3: The user does not have the required reporting permission. The system denies the operation.
- A4: The report-generation operation fails. The system reports failure and does not indicate successful generation.

**Postconditions:**

- Success: The position assignment report is generated, retained, and presented to the authorized user.
- Failure: The system does not report an unsuccessful generation as successful.

**Verification Criteria:**

- An authorized user with position assignment reporting permission can generate a position assignment report.
- The report reflects the relevant employee-position association information.
- The system denies report generation to users without the required permission.
- A successfully generated report is retained for later authorized retrieval.
- The system reports whether generation succeeded or failed.

**Related Functional Requirements:** FR-REP-003, FR-REP-006, FR-REP-007

### UC-REP-004 — Generate Attendance Report

**Primary Actor:** Authorized User (Administrative Staff, Authorized Approver, or Management with the corresponding reporting permission)

**Preconditions:**

- The user is authenticated.
- The user has permission to generate attendance reports.

**Main Success Scenario:**

1. The authorized user selects the reporting function.
2. The user requests to generate an attendance report.
3. The system presents the attendance report function.
4. The user specifies the reporting period.
5. The user submits the report request.
6. The system validates the specified reporting period.
7. The system retrieves the relevant attendance information permitted for the user.
8. The system generates the attendance report for the specified period.
9. The system retains the successfully generated report.
10. The system presents the report to the user.

**Alternative Flows:**

- A1: The reporting period is missing or invalid. The system identifies the problem and requests correction.
- A2: No matching attendance information is available for the specified period. The system informs the user.
- A3: The user does not have the required reporting permission. The system denies the operation.
- A4: The report-generation operation fails. The system reports failure and does not indicate successful generation.

**Postconditions:**

- Success: The attendance report for the specified period is generated, retained, and presented to the authorized user.
- Failure: The system does not report an unsuccessful generation as successful.

**Verification Criteria:**

- An authorized user with attendance-report permission can generate an attendance report for a specified reporting period.
- The report reflects attendance information relevant to the specified period.
- The system handles periods with no matching attendance information.
- The system denies report generation to users without the required permission.
- A successfully generated report is retained for later authorized retrieval.

**Related Functional Requirements:** FR-REP-004, FR-REP-006, FR-REP-007

### UC-REP-005 — Generate Leave Request Report

**Primary Actor:** Authorized User (Administrative Staff, Authorized Approver, or Management with the corresponding reporting permission)

**Preconditions:**

- The user is authenticated.
- The user has permission to generate leave request reports.

**Main Success Scenario:**

1. The authorized user selects the reporting function.
2. The user requests to generate a leave request report.
3. The system presents the leave request report function.
4. The user provides the available report criteria, where applicable.
5. The user submits the report request.
6. The system validates the submitted criteria.
7. The system retrieves the relevant leave request information permitted for the user.
8. The system generates the leave request report.
9. The system retains the successfully generated report.
10. The system presents the report to the user.

**Alternative Flows:**

- A1: The submitted criteria are missing or invalid. The system identifies the problem and requests correction.
- A2: No matching leave request information is available. The system informs the user.
- A3: The user does not have the required reporting permission. The system denies the operation.
- A4: The report-generation operation fails. The system reports failure and does not indicate successful generation.

**Postconditions:**

- Success: The leave request report is generated, retained, and presented to the authorized user.
- Failure: The system does not report an unsuccessful generation as successful.

**Verification Criteria:**

- An authorized user with leave-report permission can generate a leave request report.
- The report reflects the relevant permitted leave request information.
- The system denies report generation to users without the required permission.
- A successfully generated report is retained for later authorized retrieval.
- The system reports whether generation succeeded or failed.

**Related Functional Requirements:** FR-REP-005, FR-REP-006, FR-REP-007

### UC-REP-006 — Retrieve Previously Generated Report

**Primary Actor:** Authorized User (Administrative Staff, Authorized Approver, or Management with the corresponding reporting permission)

**Preconditions:**

- The user is authenticated.
- The user has permission to retrieve the requested administrative report.
- The requested report was successfully generated and retained by the system.

**Main Success Scenario:**

1. The authorized user selects the reporting function.
2. The user requests to retrieve a previously generated report.
3. The system presents the reports available for retrieval by that user.
4. The user selects a retained report.
5. The system validates the user's permission to access the selected report.
6. The system retrieves the selected report.
7. The system presents the report to the user.

**Alternative Flows:**

- A1: No previously generated reports are available for the user. The system informs the user.
- A2: The selected report does not exist or is no longer available. The system informs the user.
- A3: The user does not have permission to retrieve the selected report. The system denies access.
- A4: The retrieval operation fails. The system reports failure and does not indicate successful retrieval.

**Postconditions:**

- Success: The previously generated report is retrieved and presented to the authorized user.
- Failure: The system does not disclose reports to unauthorized users or report an unsuccessful retrieval as successful.

**Verification Criteria:**

- An authorized user can retrieve a previously generated and retained administrative report.
- The retrieved report is the same successfully generated report selected by the user.
- The system prevents users without the corresponding reporting permission from retrieving restricted reports.
- The system informs the user when a report is unavailable.
- The system reports whether retrieval succeeded or failed.

**Related Functional Requirements:** FR-REP-006, FR-REP-007

## 8. Shared Authentication Use Cases

The following use cases describe authentication behavior shared by all four primary actors: Employee, Administrative Staff, Authorized Approver, and Management. They are counted once each and do not introduce an additional actor or functional module.

### UC-AUTH-001 — Log In

**Primary Actor:** Registered User (Employee, Administrative Staff, Authorized Approver, or Management)

**Preconditions:**

- The person has a registered user account.
- The person is not currently authenticated.

**Main Success Scenario:**

1. The user requests access to the EMS.
2. The system presents the authentication function.
3. The user provides the required authentication information.
4. The user submits the information.
5. The system validates the supplied information.
6. The system establishes authenticated access for the user.
7. The system makes the functions permitted by the user's assigned permissions available.

**Alternative Flows:**

- A1: The supplied authentication information is missing or invalid. The system denies authentication and informs the user.
- A2: The authentication operation cannot be completed. The system reports that authentication was unsuccessful and does not grant protected access.

**Postconditions:**

- Success: The user is authenticated and can access functions permitted by their assigned permissions.
- Failure: The user is not granted authenticated access to protected functions.

**Verification Criteria:**

- A registered user with valid authentication information can log in.
- The system denies login when the supplied authentication information is invalid.
- An unauthenticated user cannot access protected functions.
- After successful authentication, the user can access only functions permitted by their assigned permissions.

**Related Functional Requirements:** FR-AUTH-001

### UC-AUTH-002 — Log Out

**Primary Actor:** Authenticated User (Employee, Administrative Staff, Authorized Approver, or Management)

**Preconditions:**

- The user is authenticated and has access to the EMS.

**Main Success Scenario:**

1. The user requests to log out.
2. The system processes the logout request.
3. The system terminates the user's authenticated access.
4. The system confirms that the user has logged out.

**Alternative Flows:**

- A1: The logout operation cannot be completed. The system informs the user that logout was unsuccessful and does not report successful termination.

**Postconditions:**

- Success: The user's authenticated access is terminated.
- Failure: The system does not report successful logout when authenticated access has not been terminated.

**Verification Criteria:**

- An authenticated user can log out.
- After successful logout, the user cannot continue accessing protected functions through the terminated authenticated access.
- The system confirms successful logout only when authenticated access has been terminated.

**Related Functional Requirements:** FR-AUTH-002
