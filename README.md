PMBOK® Processes – BPMN 2.0 Models

APPLICATION OF BPMN FOR THE PMBOK STANDARD

Visual representations of the PMBOK® Guide (Fourth Edition – 42 processes, and Sixth Edition – 49 processes) modeled using Business Process Model and Notation (BPMN 2.0).

Overview

The PMBOK standard is an extensive compendium of project management knowledge. Translating its processes into executable and visual BPMN 2.0 models makes the methodology easier to navigate, inspect, and tailor (scale) to specific IT project sizes and complexities.

Repository Structure

1. PMBOK version 6/ — PMBOK® Guide Sixth Edition (49 Processes)

Modeled for Camunda 8 (Zeebe 8.6+) with zero linter warnings (0 errors, 0 warnings) and orthogonal (90°) routing:

Single-File All-in-One Model (PMBOK_6th_Edition_Camunda8_v5.bpmn):

Maps all 49 PMBOK 6th Edition processes across 10 horizontal Knowledge Area swimlanes (Sections 4–13) and 5 vertical Process Group columns (Initiating, Planning, Executing, Monitoring & Controlling, Closing) on a single diagram canvas.

Every process is modeled as an expanded <bpmn:subProcess> displaying its top PMBOK definition banner (<bpmn:textAnnotation>), primary Input Data Objects (<bpmn:dataInputAssociation>), process-specific Tools & Techniques User Tasks (<zeebe:userTask />), and primary Output Data Objects (<bpmn:dataOutputAssociation>).

Includes FEEL-based control-flow gateways for charter approval, plan baselines, integrated change control, and phase closure.

Modular Call-Activity & Sub-Process Models (Optional Split Layout):

A high-level master overview (PMBOK_6th_Edition_Master.bpmn) linked via <zeebe:calledElement> to 49 standalone process .bpmn files (4.1_Develop_Project_Charter.bpmn through 13.4_Monitor_Stakeholder_Engagement.bpmn).

2. PMBOK version 4/ — PMBOK® Guide Fourth Edition (42 Processes)

Overall Process Map: A high-level overview connecting the 42 PMBOK processes across the five process groups and nine knowledge areas.

Individual Process Diagrams: Detailed BPMN workflows for each of the 42 processes, breaking down internal activities, role interactions (swimlanes), tool/technique selection gateways, and feedback loops.

Artifact Mapping: Directed associations linking inputs and outputs (data objects/documents) to their respective processes and activities.

Modeling Conventions

Swimlanes: Represent Knowledge Areas (PMBOK 6th Edition) or distinct project roles such as Project Manager, Project Team, and Change Control Board (PMBOK 4th Edition).

Gateways: Exclusive (XOR) and parallel (AND) gateways model lifecycle synchronization, phase gates, change control loops, and optional PMBOK tools and techniques.

Data Objects & Annotations: Input and output artifacts (<bpmn:dataObjectReference>) and process definitions (<bpmn:textAnnotation>) are explicitly linked to the activities that consume or produce them.

Naming: Diagrams and sub-processes follow official PMBOK numbering and process names (e.g., 4.1 Develop Project Charter, 6.5 Develop Schedule).

How to View / Edit

Edit or Inspect Source Files: Open any .bpmn file using a BPMN 2.0-compatible modeling tool such as Camunda Modeler (version 5.x / Camunda 8.6+ recommended for PMBOK version 6).

Quick Canvas Navigation (6th Edition Single-File Model): Because all 49 sub-processes are expanded on one unified canvas, press Ctrl + F (or Cmd + F on macOS) inside Camunda Modeler and search by process number or name (e.g., 6.5 Develop Schedule) to jump directly to any process.

Static Previews: Browse exported image folders (.png / .svg), where available, to preview diagrams directly on GitHub.

References & Inspiration

The modeling structure and approach in this repository are inspired by the following academic work:

Krużel, T., & Werewka, J. Application of BPMN for the PMBOK Standard Modelling to Scale Project Management Efforts in IT Enterprises. AGH University of Science and Technology, Kraków.

https://www.researchgate.net/publication/261872800_Application_of_BPMN_for_the_PMBOK_standard_modelling_to_scale_project_management_efforts_in_IT_enterprises

Standards Referenced:

Project Management Institute (PMI), A Guide to the Project Management Body of Knowledge (PMBOK® Guide) – Sixth Edition (49 Processes, 10 Knowledge Areas).

Project Management Institute (PMI), A Guide to the Project Management Body of Knowledge (PMBOK® Guide) – Fourth Edition (42 Processes, 9 Knowledge Areas).

License

BPMN Diagrams & Repository Content: MIT License (or specify your preferred license, e.g., CC BY 4.0).

Note: PMBOK® is a registered trademark of the Project Management Institute, Inc. (PMI).
