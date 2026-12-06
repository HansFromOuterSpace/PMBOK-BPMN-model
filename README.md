# PMBOK-BPMN-model
APPLICATION OF BPMN FOR THE PMBOK STANDARD

# PMBOK® 42 Processes – BPMN Models

A visual representation of all **42 processes** from the *PMBOK® Guide* (Fourth Edition) modeled using **Business Process Model and Notation (BPMN)**

## Overview

The PMBOK standard is an extensive compendium of project management knowledge. Translating its processes into BPMN makes the methodology easier to navigate, visualize, and tailor (scale) to specific IT project sizes and complexities.

### What's Included
* **Overall Process Map:** A high-level overview connecting the 42 PMBOK processes across the five process groups and nine knowledge areas.
* **Individual Process Diagrams:** Detailed BPMN workflows for each of the 42 processes, breaking down internal activities, role interactions (swimlanes), tool/technique selection gateways, and feedback loops.
* **Artifact Mapping:** Directed associations linking inputs and outputs (data objects/documents) to their respective processes and activities.

## Repository Structure

```text
├── diagrams/
│   ├── 00 PMBOK.bpmn                     # High-level overview of all 42 processes
│   ├── 04-integration/                   # Knowledge Area process models
│   ├── 05-scope/
│   └── ...
├── exports/                              # PNG / SVG exports for quick viewing
└── README.md
```

## Modeling Conventions

* **Gateways:** Inclusive/exclusive logic gates illustrate optional PMBOK tools and techniques.
* **Data Objects:** Input and output artifacts are explicitly linked to the activities that consume or produce them.
* **Naming:** Diagrams follow the original PMBOK numbering and process names (e.g., `4.1 Develop Project Charter`).

## How to View / Edit

1. **Quick Preview:** Browse the `/exports` folder to view static images (`.png` / `.svg`) directly on GitHub.
2. **Edit Source Files:** Open the `.bpmn` files using any BPMN 2.0-compatible modeling tool, such as:
   * [Camunda Modeler](https://camunda.com)
   * [bpmn.io](https://bpmn.io)
   * [Bizagi Modeler](https://bizagi.com)

## References & Inspiration

The modeling structure and approach in this repository are inspired by the following academic work:

> Krużel, T., & Werewka, J. *Application of BPMN for the PMBOK Standard Modelling to Scale Project Management Efforts in IT Enterprises*. AGH University of Science and Technology, Kraków.
> https://www.researchgate.net/publication/261872800_Application_of_BPMN_for_the_PMBOK_standard_modelling_to_scale_project_management_efforts_in_IT_enterprises

* **Standard Referenced:** Project Management Institute (PMI), *A Guide to the Project Management Body of Knowledge (PMBOK® Guide)* – Fourth Edition.

## License

* **BPMN Diagrams & Repository Content:** [MIT License](LICENSE) *(or specify your preferred license, e.g., CC BY 4.0)*.
* *Note: PMBOK® is a registered trademark of the Project Management Institute, Inc. (PMI).*
