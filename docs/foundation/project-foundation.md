# ASTU Employee Management System (EMS) — Project Foundation

## 1. Purpose of This Document

This document establishes the identity, purpose, scope, assumptions, and engineering principles of the ASTU Employee Management System (EMS) academic project.

It provides a shared foundation for requirements analysis, system modeling, and preparation of the final academic report.

This is a project guidance document. It does not replace the instructor-required academic report.

## 2. Project Identity

| Attribute               | Description                                              |
| ----------------------- | -------------------------------------------------------- |
| Project Name            | ASTU Employee Management System (EMS)                    |
| Institutional Context   | Adama Science and Technology University (ASTU), Ethiopia |
| Project Type            | Undergraduate Software Engineering Academic Project      |
| Academic Discipline     | Software Requirements Engineering                        |
| Team Size               | Four members                                             |
| Primary Deliverable     | Integrated academic report and UML system models         |
| Software Implementation | Out of scope                                             |

**Project Context — [USER-PROVIDED]**

The project analyzes and models a proposed Employee Management System within a hypothetical ASTU-related organizational scenario.

This is an academic project. It does not claim that ASTU has commissioned, approved, or currently operates the proposed system.

## 3. Project Purpose

The purpose of this project is to analyze a hypothetical employee-management environment, identify organizational problems and stakeholder needs, specify requirements for a proposed system, and develop appropriate system models.

The project focuses on:

- Understanding the organizational problem.
- Identifying stakeholder needs.
- Defining system requirements.
- Modeling system structure and behavior.
- Preparing a consistent academic report.

The project does not involve developing an operational software application.

## 4. Proposed System Concept

**[PROPOSED]**

The ASTU Employee Management System is a proposed information system intended to organize employee-related information and support selected administrative processes.

The system has six approved top-level functional modules:

1. Employee Management
2. Department Management
3. Position Management
4. Attendance Management
5. Leave Management
6. Reporting

These modules establish the initial system boundaries. Their detailed functions, permissions, business rules, and workflows will be determined through requirements analysis.

## 5. Project Scope

### 5.1 In Scope

The project includes:

- Analysis of the organizational context and assumed existing system.
- Identification of organizational problems and stakeholder needs.
- Definition of project objectives and system boundaries.
- Identification of system users and actors.
- Functional and non-functional requirements specification.
- Use Case Diagram and Use Case Descriptions.
- Development of the eight UML diagram types required by the instructor.
- Requirements consistency and validation.
- Preparation of the final academic report.

### 5.2 Out of Scope

The project excludes:

- Frontend and backend implementation.
- Database and API implementation.
- Programming language and framework selection for implementation.
- Operational software deployment.
- Payroll processing.
- Recruitment management.
- Biometric hardware integration.
- Full university ERP functionality.
- Additional functional modules not approved for the assignment.

**Scope clarification:** The Deployment Diagram is an academic system model. It does not mean that the team must implement or deploy the application.

## 6. Confirmed Functional Modules

The following six modules are the only currently approved top-level modules.

| Module                | Initial Responsibility                          |
| --------------------- | ----------------------------------------------- |
| Employee Management   | Employee-related information and records        |
| Department Management | Department-related information and organization |
| Position Management   | Position-related information and assignments    |
| Attendance Management | Attendance-related records and processes        |
| Leave Management      | Leave-related requests and processes            |
| Reporting             | Reports based on relevant EMS information       |

These descriptions define broad functional boundaries only. Detailed operations and business rules must be established through requirements analysis.

## 7. Evidence and Assumption Management

The project must distinguish verified information from hypothetical context and proposed system behavior.

Use the following classifications consistently:

| Classification          | Meaning                                                      |
| ----------------------- | ------------------------------------------------------------ |
| `[VERIFIED]`            | Supported by reliable evidence                               |
| `[USER-PROVIDED]`       | Supplied through project instructions or team information    |
| `[ASSUMPTION]`          | Hypothetical or not independently verified                   |
| `[PROPOSED]`            | Suggested system behavior or design decision                 |
| `[REQUIRES VALIDATION]` | Needs confirmation from an appropriate source or stakeholder |

Do not present hypothetical ASTU processes, policies, employee statistics, or administrative practices as verified facts.

When reliable institutional evidence is unavailable, clearly identify assumptions in the existing-system analysis.

## 8. Engineering Principles

The team will follow these principles:

1. **Instructor alignment:** Follow the instructor's required structure and deliverables.
2. **Evidence integrity:** Support factual claims with evidence and identify assumptions clearly.
3. **Scope control:** Do not introduce additional modules or major features without team review and necessary instructor approval.
4. **Requirements quality:** Keep requirements clear, uniquely identified, consistent, and verifiable.
5. **Separation of concerns:** Keep project foundation, requirements, system design, and validation documentation focused on their respective responsibilities.
6. **Model consistency:** Ensure UML diagrams reflect documented requirements and agreed design decisions.
7. **Traceability:** Maintain relationships between stakeholder needs, requirements, use cases, models, and validation checks.
8. **Incremental progress:** Complete and review each major phase before moving to the next.

### Diagramming Standard — Mermaid

Mermaid will be the primary diagramming tool. Editable diagram sources will use the `.mmd` extension and be maintained in the project repository.

Where Mermaid does not provide native UML notation for a required diagram type, use consistent UML-inspired conventions and document relevant notation limitations.

## 9. Project Authority and Change Control

The following principles govern project decisions:

1. **Assignment requirements:** The instructor's instructions determine the required academic structure and deliverables.
2. **Factual claims:** Reliable evidence determines whether institutional information can be presented as verified.
3. **Project decisions:** The team agrees on project scope, assumptions, requirements, and design decisions within the instructor's instructions.
4. **Proposed changes:** New features or changes affecting the six approved modules, project scope, or required deliverables must be reviewed by the team and, when necessary, confirmed with the instructor.

A proposed feature or design decision must not automatically become an approved requirement.

## 10. Academic Deliverable

The primary deliverable is one integrated academic report following the instructor's required structure:

### 1.0 Introduction

- 1.1 Background
- 1.2 Problem Statement
- 1.3 Objective
  - 1.3.1 General Objective
  - 1.3.2 Specific Objectives
- 1.4 Scope
- 1.5 Significance
- 1.6 Feasibility

### 2.0 Existing System

### 3.0 Proposed System

- 3.1 Functional Requirements
- 3.2 Non-Functional Requirements
- 3.3 System Users/Actors
- 3.4 Diagram/System Model
  - 3.4.1 Use Case Diagram
  - Use Case Description
  - 3.4.2 Class Diagram
  - 3.4.3 Sequence Diagram
  - 3.4.4 Component Diagram
  - 3.4.5 Collaboration Diagram
  - 3.4.6 Activity Diagram
  - 3.4.7 State Chart Diagram
  - 3.4.8 Deployment Diagram

Editable Mermaid source files will accompany the relevant diagrams.

This foundation document supports the project but does not replace any required report section.

---

**Document Status:** Initial foundation draft — awaiting team review.
