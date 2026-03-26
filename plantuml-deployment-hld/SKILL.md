---
name: plantuml-deployment-hld
description: 'Convert HLD, HLD diagram, Architecture Diagram, system architecture, and deployment architecture requirements into PlantUML Deployment Diagrams. Use when the conversation contains keywords such as HLD, HLD diagram, or Architecture Diagram. Supports reading a specified file or parsing user-pasted text; outputs PlantUML code ready for rendering along with a checklist.'
argument-hint: 'Provide a file path or paste the architecture description text'
user-invocable: true
---

# PlantUML Deployment Diagram Converter

## Objective
Convert high-level architecture descriptions into PlantUML Deployment Diagrams while preserving nodes, deployment relationships, component placements, and data flows.

## When to Use
- When the conversation or request contains keywords: HLD, HLD diagram, Architecture Diagram
- When the user provides system architecture text and needs a quick, maintainable deployment diagram
- When the user supplies one or more documents and requests a conversion to a diagram

## Source and Syntax Basis
- Prefer generating according to the official PlantUML Deployment Diagram syntax
- Common elements: node, artifact, component, database, cloud, queue, storage, actor, interface, package
- Common relationships: --, .., -->, <--, ==, ~~ (with readable labels)
- Use different arrow colors for different origins; arrow label color should match the arrow

## Input Mode Determination
1. If the user provides a readable file path: read the file first.
2. If the user pastes text directly: parse the pasted text.
3. If both are provided: decide priority based on the current request; if unclear, ask for clarification.
4. If information is insufficient: ask for the minimum required fields (nodes, connections, protocol or direction) before generating the diagram.

## Conversion Process
1. Extract deployment nodes
- Identify runtime environments and infrastructure (e.g., VMs, Kubernetes, cloud services, databases, message queues, external systems).

2. Extract workloads and deployment units
- Identify services, modules, executables, and container images, mapping them to artifacts or components.

3. Build node nesting structure
- Place nodes/cloud/databases as containers according to physical or logical tiers; use multi-layer nesting where needed.

4. Create connections and annotations
- Create relationship lines according to communication direction and annotate with protocols or semantic labels (e.g., HTTPS, gRPC, AMQP, ETL).

5. Gap identification
- If key deployment information is missing, ask clarifying questions before generating the diagram.

6. Output PlantUML
- Produce a complete block from @startuml to @enduml.
- Keep naming consistent and avoid duplicate aliases.

7. Perform quality checks
- Each major service should have at least one deployment location.
- Every critical data flow must have a direction or label.
- No core nodes should be isolated in the diagram.
- Diagram syntax must be renderable by PlantUML.

## Output Format
1. Short summary
- Provide 3 to 6 lines describing the diagram's logical layers and primary data flows.

2. PlantUML code
- Provide ready-to-use Deployment Diagram code and output a file (for example: HLD_diagram.puml).

3. Missing information and assumptions
- List information that could not be inferred from the input and state current assumptions.

## Standard Code Template
@startuml
left to right direction
skinparam componentStyle rectangle

' Place node/cloud/database and artifact/component elements here
' Place connections and labels here

@enduml

## Follow-up Questions (only when necessary)
- On which nodes are these services deployed (VMs, K8s, hosts, cloud services)?
- What are the communication directions and protocols between services?
- Which systems are external and which belong to the internal platform?
