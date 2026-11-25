# 1.0 INTRODUCTION

**Document Purpose**

This report presents the requirements analysis and system modeling of a proposed Employee Management System (EMS) within a hypothetical organizational context associated with Adama Science and Technology University (ASTU), Ethiopia. It establishes the project context, examines the existing-system scenario, identifies system requirements, and develops models that describe the proposed system.

## 1.1 Background

Employee management is an important administrative function in organizations because employees contribute to achieving organizational objectives. It involves maintaining employee information and coordinating administrative activities throughout an employee's period of service. These activities may include managing employee records, assigning employees to departments and positions, recording attendance, processing leave requests, and preparing administrative reports. Effective employee management supports organized record-keeping, access to relevant information, and informed administrative decision-making.

As organizations operate and develop, employee-related information and administrative responsibilities become important aspects of organizational management. Maintaining accurate employee information and coordinating activities related to employees support the administration of organizational responsibilities. These functions provide an organizational basis for managing employee records, departmental structures, position assignments, attendance, leave, and related administrative information.

An Employee Management System (EMS) is an information system designed to support the management of employee-related information and administrative activities. It provides an organized approach to handling employee records and coordinating related administrative functions. Depending on the organization's operational needs and requirements, an EMS may include capabilities for managing employees, departments, positions, attendance, leave requests, and administrative reports. Such a system serves as an information-management tool that supports the organization and administration of employee-related activities.

In this project, an Employee Management System is proposed within a hypothetical organizational context associated with Adama Science and Technology University (ASTU), Ethiopia. The proposed system covers six functional areas: Employee Management, Department Management, Position Management, Attendance Management, Leave Management, and Reporting. The project focuses on identifying system requirements and developing appropriate system models to describe the proposed system's functions and interactions within the defined organizational context. As an academic Software Requirements Engineering project, it does not claim to represent ASTU's existing information systems, internal processes, or verified administrative procedures.

## 1.2 Problem Statement

In organizations, managing employee-related information and administrative activities requires coordination across several functional areas. In the hypothetical organizational context considered in this project, there is a need for an organized approach to managing employee records, departmental information, position assignments, attendance, leave requests, and administrative reporting. Without a clearly coordinated approach to these activities, managing employee-related information and administrative responsibilities may become challenging.

One potential area of concern is the management of employee, department, and position information. Maintaining these records requires accurate and consistent information about employees, their departmental assignments, and their positions within the organizational structure. If these information areas are not properly coordinated, difficulties may arise in maintaining up-to-date records, tracking employee assignments, and retrieving relevant information when required.

Another area of concern involves the coordination of attendance and leave administration, as well as the preparation of administrative reports. These activities require appropriate recording, monitoring, and organization of employee-related information. Inadequate coordination may create difficulties in maintaining attendance records, tracking leave requests and their approval status, and consolidating information for administrative reporting. Such difficulties may limit the availability of organized information needed to support administrative activities and decision-making.

Therefore, the hypothetical organizational context considered in this project requires a proposed Employee Management System that provides an organized and coordinated approach to these employee-related administrative functions. The system is intended to address the identified requirements through six functional areas: Employee Management, Department Management, Position Management, Attendance Management, Leave Management, and Reporting. The project focuses on analyzing these requirements and developing system models that describe how the proposed system can support the management and coordination of these activities.

## 1.3 Objective

### 1.3.1 General Objective

The general objective of this project is to analyze, specify, and model the requirements of a proposed Employee Management System (EMS) within the defined hypothetical organizational context associated with Adama Science and Technology University (ASTU), Ethiopia.

### 1.3.2 Specific Objectives

The specific objectives of this project are:

1. To examine the existing organizational scenario and identify potential challenges related to employee information management and administrative activities.
2. To identify the stakeholders and define their roles and interactions with the proposed Employee Management System.
3. To analyze and document the functional and non-functional requirements of the proposed system.
4. To define the system scope, boundaries, and relationships among the six approved functional modules.
5. To develop use case descriptions that explain how system actors interact with the proposed system.
6. To develop the required UML models to represent the proposed system's structure, behavior, interactions, and deployment view.
7. To validate the consistency, completeness, and traceability of the documented requirements and system models.

## 1.4 Scope

The proposed Employee Management System (EMS) is intended to support the management and coordination of employee-related information and administrative activities within the defined hypothetical organizational context associated with Adama Science and Technology University (ASTU), Ethiopia. The system scope covers six functional modules: Employee Management, Department Management, Position Management, Attendance Management, Leave Management, and Reporting.

**Employee Management:** The system will support the creation, maintenance, updating, retrieval, and management of employee records. Employees will be able to access and view their own relevant information, subject to their authorized access.

**Department Management:** The system will support the management of department information and the organization of departments within the defined organizational structure.

**Position Management:** The system will support the management of position information and the association of employees with their respective positions.

**Attendance Management:** The system will support the recording, management, retrieval, and monitoring of employee attendance information. It will not require biometric devices or other specialized attendance-recording hardware.

**Leave Management:** The system will support the submission and management of employee leave requests, including reviewing requests, recording approval decisions, and tracking request status. Employees will be able to submit leave requests and monitor their status.

**Reporting:** The system will support the generation and retrieval of administrative reports using relevant information maintained across the six functional modules. Its reporting capabilities will focus on administrative information needs rather than advanced predictive analytics or business intelligence.

The project scope is limited to requirements analysis, specification, and system modeling. It includes examining the hypothetical existing organizational scenario, identifying stakeholders and system requirements, defining system actors and use cases, developing the required UML models, and validating the consistency and completeness of the documented requirements and models.

The proposed system does not include payroll or salary processing, recruitment and applicant management, biometric hardware integration, or full enterprise resource planning (ERP) functionality. The academic project also excludes software programming and implementation, database implementation, API development, and actual system deployment. Any organizational processes or policies that have not been independently verified will be treated as assumptions requiring validation rather than established ASTU practices.

## 1.5 Significance

The proposed Employee Management System (EMS) is expected to provide several benefits by supporting the organized management and coordination of employee-related information and administrative activities. Its significance extends to the organization, management and decision-makers, administrative staff, employees, and the academic team involved in the project.

**Organization:** The proposed system is expected to provide a coordinated approach to managing employee records, department information, position assignments, attendance, and leave administration. By organizing information across these functional areas, the system may support improved administrative coordination, information accessibility, and consistency in employee-related record management.

**Management and Decision-Makers:** The system is expected to provide access to organized administrative reports generated from relevant employee-related information. These reports may help management review employee-related administrative activities, monitor relevant information, and support informed administrative decision-making.

**Administrative Staff:** The proposed system is expected to assist administrative staff in creating, updating, retrieving, and maintaining employee-related records. It may also support the coordination of department and position information, attendance records, leave requests, and administrative reporting, thereby helping organize routine employee-management activities.

**Employees:** The system is expected to provide employees with convenient access to their own relevant information and attendance records. It will also support the submission of leave requests and allow employees to monitor the status of their requests, improving access to relevant employee-related services and information.

**Academic Team:** This project provides the team with an opportunity to apply Software Requirements Engineering concepts to a practical, hypothetical organizational scenario. Through examining the existing-system scenario, identifying stakeholders, analyzing requirements, preparing use case descriptions, and developing UML models, team members can strengthen their skills in requirements analysis, system specification, modeling, documentation, and collaborative problem-solving.

Overall, the proposed EMS is intended to demonstrate how a structured information system can support the coordination and management of employee-related administrative activities. The expected benefits provide the justification for analyzing its requirements and developing appropriate system models within the defined project scope.

## 1.6 Feasibility

Feasibility analysis examines whether the proposed Employee Management System (EMS) is practical and reasonable to pursue within the defined organizational context. It considers the technical, economic, operational, schedule, and legal and ethical aspects of the proposed system. Since this project is based on a hypothetical organizational scenario associated with Adama Science and Technology University (ASTU), Ethiopia, organizational resources, infrastructure, policies, and operational conditions that have not been independently verified are treated as assumptions requiring further validation.

**Technical Feasibility:** The proposed EMS is considered technically feasible at the requirements-analysis level because its six functional modules involve common information-management activities, including maintaining employee records, managing department and position information, recording attendance, processing leave requests, and generating administrative reports. These functions can reasonably be supported by established information-system technologies. However, the availability of suitable infrastructure, technical resources, and personnel within the hypothetical organizational context would need to be assessed before actual implementation.

**Economic Feasibility:** The proposed system may provide economic value by supporting organized record management, reducing potential administrative inefficiencies, and improving access to employee-related information. However, actual development, implementation, training, maintenance, and operational costs have not been estimated because software implementation is outside the scope of this academic project. A detailed cost-benefit analysis would therefore be necessary before any implementation decision.

**Operational Feasibility:** The proposed EMS is intended to support employee-related administrative activities through six coordinated functional modules. Its employee self-service capabilities, including viewing personal information, accessing attendance records, and submitting and tracking leave requests, are intended to support employee access to relevant services. Administrative functions are intended to assist authorized staff in managing employee information and related activities. Actual operational suitability would depend on stakeholder needs, organizational workflows, user acceptance, and applicable administrative procedures, which would require validation.

**Schedule Feasibility:** The academic project is considered feasible within the team's available working period, provided that tasks are properly planned and distributed among the four team members. The project activities include examining the hypothetical existing-system scenario, identifying stakeholders, analyzing requirements, preparing use case descriptions, developing the required UML diagrams, and reviewing the consistency and completeness of the final documentation. Successful completion will depend on effective teamwork, coordination, task allocation, and adherence to the academic submission schedule.

**Legal and Ethical Feasibility:** The proposed EMS is expected to handle employee-related information responsibly by considering privacy, confidentiality, data protection, and authorized access. Employees should only access their own permitted information, while administrative users should access information according to their assigned responsibilities. Any future implementation would need to comply with applicable laws, regulations, and organizational policies governing employee information and its processing. The specific legal and institutional requirements would need to be identified and verified before implementation.

Overall, the proposed EMS appears feasible as a requirements-analysis and system-modeling project within the defined academic scope. Its actual development and operation would require further assessment of organizational resources, infrastructure, costs, workflows, stakeholder acceptance, and applicable legal and institutional requirements.
