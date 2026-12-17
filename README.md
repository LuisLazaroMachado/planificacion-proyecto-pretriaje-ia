
# AI Pre-Triage Platform — Project Planning

[English](README.md) | [Español](README.es.md)

Project planning for a technology solution that incorporates a microservices architecture, web/mobile modules, and an artificial intelligence-based pre-triage engine.

This repository documents the planning process using **Microsoft Project**, including task scheduling, dependencies, resource allocation, cost estimation, and project execution phases.

## Project Overview

The project covers the planning of a technology platform with an AI-based pre-triage component. Its scope includes project management, software architecture, development, AI integration, quality assurance, deployment, and project closure.

### Main Objectives

- Define project activities and their dependencies.
- Develop a project schedule using Microsoft Project.
- Allocate human and material resources.
- Estimate and organize project costs.
- Plan the development and integration of web/mobile modules and an AI engine.
- Organize testing, deployment, and post-production support activities.

## Project Information

| Indicator | Value |
|---|---|
| Main activities | 21 |
| Planned duration | 80 days |
| Start date | October 19, 2026 |
| End date | February 5, 2027 |
| Total estimated budget | S/ 208,760.00 |
| Project planning tool | Microsoft Project |
| Proposed architecture | Microservices |
| AI component | Pre-triage engine |

## Project Screenshots

The following screenshots show different sections of the project schedule developed in Microsoft Project.

### 1. General Project Schedule

![General Project Schedule](assets/screenshots/cronograma-general.png)

### 2. Development and Testing

![Development and Testing](assets/screenshots/desarrollo-y-pruebas.png)

### 3. Project Milestones and Closure

![Project Milestones and Closure](assets/screenshots/hitos-y-cierre.png)

## Project Phases

The project is organized into eight main phases:

1. Project initiation and planning.
2. Software architecture and design.
3. Cloud development environment configuration.
4. Web/mobile module and AI engine development.
5. AI model training and system integration.
6. System testing and quality assurance.
7. User acceptance and production deployment.
8. Post-production support and project closure.

### Project Workflow

```mermaid
flowchart TD
    A[Project Initiation] --> B[Planning]
    B --> C[Architecture and Design]
    C --> D[Development Environment]
    D --> E[Web and Mobile Development]
    D --> F[AI Engine Development]
    F --> G[AI Model Training]
    E --> H[System Integration]
    G --> H
    H --> I[System Testing]
    I --> J[Quality Assurance]
    J --> K[User Acceptance Testing]
    K --> L[Production Deployment]
    L --> M[Post-Production Support]
    M --> N[Project Closure]
```

## Technologies and Tools

| Technology / Tool | Application | Purpose |
|---|---|---|
| Microsoft Project | Project planning | Schedule, dependencies, resources, and costs |
| Enterprise Architect | Architecture design | Planned software architecture modeling |
| AWS Cloud | Development infrastructure | Planned cloud environment |
| SonarQube | Quality assurance | Planned code quality analysis |
| IDE License | Software development | Development environment |
| GitHub | Repository management | Project documentation and version control |
| Markdown | Documentation | Technical and project documentation |
| Mermaid | Diagrams | Visual representation of project workflows |

## Repository Structure

```text
planificacion-proyecto-pretriaje-ia/
│
├── README.md
├── README.es.md
├── .gitignore
│
├── project/
│   └── planificacion-pretriaje-ia.mpp
│
├── docs/
│   ├── alcance-del-proyecto.md
│   ├── cronograma.md
│   └── recursos-y-costos.md
│
└── assets/
    └── screenshots/
        ├── cronograma-general.png
        ├── desarrollo-y-pruebas.png
        └── hitos-y-cierre.png
```

## Project Documentation

Additional documentation is available in the `docs/` directory.

| Document | Description |
|---|---|
| [Project Scope](docs/alcance-del-proyecto.md) | Project description, objectives, components, and limitations |
| [Project Schedule](docs/cronograma.md) | Activities, durations, dependencies, and project workflow |
| [Resources and Costs](docs/recursos-y-costos.md) | Human resources, material resources, and estimated costs |

## Project File

The original Microsoft Project file is available in:

`project/planificacion-pretriaje-ia.mpp`

It contains the project planning information used as the basis for this repository.

## Project Scope and Limitations

This repository focuses on project planning and documentation using Microsoft Project.

It documents the proposed implementation of a technology solution, including its architecture, AI component, development activities, resource allocation, schedule, and estimated costs.

**This repository does not contain a functional software application, implemented microservices, functional APIs, a trained AI model, or a production deployment.**

The architecture and AI engine are part of the planned solution, not implemented components.

## Skills Demonstrated

- **Project Management:** project scheduling, task dependencies, resource allocation, and cost estimation.
- **Software Engineering:** microservices architecture planning and API design planning.
- **Artificial Intelligence:** AI development lifecycle and model training planning.
- **Quality Assurance:** testing and quality control planning.
- **Project Documentation:** technical documentation and workflow diagrams.
- **Tools:** Microsoft Project, GitHub, Markdown, and Mermaid.

## Purpose

Academic project focused on demonstrating the use of Microsoft Project for planning and organizing a technology project involving software engineering and artificial intelligence.
