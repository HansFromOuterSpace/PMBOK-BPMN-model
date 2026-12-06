# PMBOK® Processes & Performance Domains – BPMN Models

APPLICATION OF BPMN FOR THE PMBOK STANDARD

A visual and executable representation of the *PMBOK® Guide* (**Fourth Edition** – 42 processes, **Sixth Edition** – 49 processes, and **Seventh Edition** – 8 Performance Domains & 12 Principles) modeled using **Business Process Model and Notation (BPMN 2.0)**

## Overview

The PMBOK standard is an extensive compendium of project management knowledge. Translating its processes, principles, and performance domains into BPMN makes the methodology easier to navigate, visualize, and tailor (scale) to specific IT project sizes and complexities.

### What's Included
* **PMBOK version 7 (Seventh Edition – 8 Performance Domains & 12 Principles):** A Camunda 8 (Zeebe 8.6+) single-file BPMN 2.0 model organizing the Value Delivery System, PMI's 4-step Tailoring Process, and all 8 Project Performance Domains across 9 horizontal swimlanes with 12 expanded sub-processes, principle/outcome banners, domain inputs/artifacts, and iterative cadence loops.
* **PMBOK version 6 (Sixth Edition – 49 Processes):** A Camunda 8 (Zeebe 8.6+) single-file BPMN 2.0 model mapping all 49 processes across 10 Knowledge Area swimlanes and 5 Process Group columns, featuring expanded sub-processes with ITTO data objects, process-specific user tasks, definition annotations, and FEEL control-flow gateways.
* **PMBOK version 4 (Fourth Edition – 42 Processes):** A high-level overall process map connecting the 42 PMBOK processes across five process groups and nine knowledge areas, alongside individual detailed BPMN workflows for each process.
* **Artifact Mapping:** Directed associations linking inputs and outputs (data objects/documents/artifacts) to their respective processes, domains, and activities.

## Modeling Conventions

* **Swimlanes:** Represent the Value Delivery System & Performance Domains (PMBOK 7th Edition), Knowledge Areas (PMBOK 6th Edition), or distinct project roles such as Project Manager, Project Team, and Change Control Board (PMBOK 4th Edition).
* **Gateways:** Exclusive/parallel/inclusive logic gates illustrate concurrent domain execution, lifecycle synchronization, phase gates, tailoring/change control loops, and optional PMBOK tools and techniques.
* **Data Objects:** Input and output artifacts are explicitly linked to the activities that consume or produce them.
* **Naming:** Diagrams follow the original PMBOK numbering, domain, and process names (e.g., `4.1 Develop Project Charter`, `2.4 Planning Performance Domain`).

## How to View / Edit

1. **Quick Preview:** Browse the `/exports` folder to view static images (`.png` / `.svg`) directly on GitHub.
2. **Edit Source Files:** Open the `.bpmn` files using any BPMN 2.0-compatible modeling tool, such as:
   * [Camunda Modeler](https://camunda.com) *(use `Ctrl + F` in the 6th and 7th Edition single-file diagrams to jump directly to any process or performance domain by number or name)*

## References & Inspiration

The modeling structure and approach in this repository are inspired by the following academic work:

> Krużel, T., & Werewka, J. *Application of BPMN for the PMBOK Standard Modelling to Scale Project Management Efforts in IT Enterprises*. AGH University of Science and Technology, Kraków.
> https://www.researchgate.net/publication/261872800_Application_of_BPMN_for_the_PMBOK_standard_modelling_to_scale_project_management_efforts_in_IT_enterprises

* **Standards Referenced:** Project Management Institute (PMI), *A Guide to the Project Management Body of Knowledge (PMBOK® Guide)* – Fourth Edition, Sixth Edition, & Seventh Edition.

## License

* **BPMN Diagrams & Repository Content:** [MIT License](LICENSE) *(or specify your preferred license, e.g., CC BY 4.0)*.
* *Note: PMBOK® is a registered trademark of the Project Management Institute, Inc. (PMI).*
