# ASTU EMS Use Case Diagrams

## Diagram Inventory

| File | Description |
|---|---|
| `use-case-diagram.mmd` | High-level conceptual overview of actors and six business modules |
| `employee-department-position.puml` | Formal UML Use Case diagram for employee, department, and position management |
| `attendance-leave.puml` | Formal UML Use Case diagram for attendance and leave management |
| `reporting.puml` | Formal UML Use Case diagram for reporting |
| `authentication.puml` | Formal UML Use Case diagram for shared login and logout |

The Mermaid overview is a conceptual actor-to-module view, not a detailed UML Use Case diagram. The four `.puml` files use PlantUML UML Use Case notation.

## Rendering

Check PlantUML syntax:

    plantuml -checkonly diagrams/use-case/*.puml

Render all formal UML diagrams as SVG:

    mkdir -p /tmp/astu-ems-plantuml-review
    plantuml -tsvg -o /tmp/astu-ems-plantuml-review diagrams/use-case/*.puml

Rendered review files should remain outside the project repository unless explicitly required.
