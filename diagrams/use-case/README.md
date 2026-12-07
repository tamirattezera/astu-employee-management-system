# ASTU EMS Use Case Diagrams

This directory contains the conceptual overview and four detailed formal UML
Use Case diagrams.

## Diagram Index

| Diagram | Description | View |
|---|---|---|
| Conceptual Overview | Actors and six business modules | [Mermaid source](use-case-diagram.mmd) |
| Employee, Department and Position | Employee and organizational management | [View diagram](view/employee-department-position.md) |
| Attendance and Leave | Attendance and leave workflows | [View diagram](view/attendance-leave.md) |
| Reporting | Authorized reporting functions | [View diagram](view/reporting.md) |
| Authentication | Shared Log In and Log Out capability | [View diagram](view/authentication.md) |

## Formal UML Sources

The four detailed diagrams use PlantUML UML Use Case notation.

| Diagram | PlantUML source |
|---|---|
| Employee, Department and Position | [employee-department-position.puml](employee-department-position.puml) |
| Attendance and Leave | [attendance-leave.puml](attendance-leave.puml) |
| Reporting | [reporting.puml](reporting.puml) |
| Authentication | [authentication.puml](authentication.puml) |

## Rendering and Validation

Check PlantUML syntax:

    plantuml -checkonly diagrams/use-case/*.puml

Render all formal diagrams:

    plantuml -tsvg -o /tmp/astu-ems-plantuml-review diagrams/use-case/*.puml

The SVG exports in `images/` are provided for direct viewing on GitHub.
The `.puml` files remain the editable source of truth.
