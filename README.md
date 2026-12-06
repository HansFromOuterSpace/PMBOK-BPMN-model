# PMBOK® Processes – BPMN Models

APPLICATION OF BPMN FOR THE PMBOK STANDARD

A visual representation of all processes from the *PMBOK® Guide* (**Fourth Edition** – 42 processes, and **Sixth Edition** – 49 processes) modeled using **Business Process Model and Notation (BPMN)**

## Overview

The PMBOK standard is an extensive compendium of project management knowledge. Translating its processes into BPMN makes the methodology easier to navigate, visualize, and tailor (scale) to specific IT project sizes and complexities.

### What's Included
* **PMBOK version 6 (Sixth Edition – 49 Processes):** A Camunda 8 (Zeebe 8.6+) single-file BPMN 2.0 model mapping all 49 processes across 10 Knowledge Area swimlanes and 5 Process Group columns, featuring expanded sub-processes with ITTO data objects, process-specific user tasks, definition annotations, and FEEL control-flow gateways.
* **PMBOK version 4 (Fourth Edition – 42 Processes):** A high-level overall process map connecting the 42 PMBOK processes across five process groups and nine knowledge areas, alongside individual detailed BPMN workflows for each process.
* **Artifact Mapping:** Directed associations linking inputs and outputs (data objects/documents) to their respective processes and activities.

## Modeling Conventions

* **Swimlanes:** Represent Knowledge Areas (PMBOK 6th Edition) or distinct project roles such as Project Manager, Project Team, and Change Control Board (PMBOK 4th Edition).
* **Gateways:** Exclusive/parallel/inclusive logic gates illustrate lifecycle synchronization, phase gates, change control loops, and optional PMBOK tools and techniques.
* **Data Objects:** Input and output artifacts are explicitly linked to the activities that consume or produce them.
* **Naming:** Diagrams follow the original PMBOK numbering and process names (e.g., `4.1 Develop Project Charter`).

## How to View / Edit

1. **Quick Preview:** Browse the `/exports` folder to view static images (`.png` / `.svg`) directly on GitHub.
2. **Edit Source Files:** Open the `.bpmn` files using any BPMN 2.0-compatible modeling tool, such as:
   * [Camunda Modeler](https://camunda.com) *(use `Ctrl + F` in the 6th Edition single-file diagram to jump directly to any process by number or name)*

## References & Inspiration

The modeling structure and approach in this repository are inspired by the following academic work:

> Krużel, T., & Werewka, J. *Application of BPMN for the PMBOK Standard Modelling to Scale Project Management Efforts in IT Enterprises*. AGH University of Science and Technology, Kraków.
> https://www.researchgate.net/publication/261872800_Application_of_BPMN_for_the_PMBOK_standard_modelling_to_scale_project_management_efforts_in_IT_enterprises

* **Standards Referenced:** Project Management Institute (PMI), *A Guide to the Project Management Body of Knowledge (PMBOK® Guide)* – Fourth Edition & Sixth Edition.

## License

* **BPMN Diagrams & Repository Content:** [MIT License](LICENSE) *(or specify your preferred license, e.g., CC BY 4.0)*.
* *Note: PMBOK® is a registered trademark of the Project Management Institute, Inc. (PMI).*
