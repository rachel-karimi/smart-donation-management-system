# AidLink — Smart Donation Management System

[![Live Demo](https://img.shields.io/badge/Live_Demo-Launch_AidLink-168078?style=for-the-badge)](https://rachel-karimi.github.io/smart-donation-management-system/)

**Software engineering case study · Object-oriented analysis · Architecture · Interactive UX prototype**

AidLink is a system design for coordinating charitable donations, aid requests and community campaigns. It models a traceable workflow from submission and administrative review to rule-based matching, allocation, dispatch and receipt confirmation.

![AidLink administrator dashboard](ux/wireframes/s06.png)

## Project highlights

| Engineering deliverable | Coverage |
| --- | ---: |
| Functional requirements | 12 |
| Non-functional requirements | 6 |
| Use cases | 13 |
| Core modeling sources | 18 |
| Navigation models (NSU graphs + detailed NSUs) | 26 |
| Role-based interface screens | 40 |
| Planned verification scenarios | 16 |

## System roles

| Role | Designed responsibilities |
| --- | --- |
| Donor | Submit donations, record dispatch and track contributions |
| Recipient | Submit requests, confirm receipt and report discrepancies |
| Organization | Create campaigns and monitor campaign summaries |
| Administrator | Review submissions, propose matches, reserve allocations and resolve disputes |

## Architecture and business logic

The proposed architecture is a modular monolith with a web client, application services and a PostgreSQL data model. Modules separate identity and access, donations, requests, campaigns, allocation, notifications, reporting and audit responsibilities.

- **Deterministic matching:** ranks approved requests by verified priority and approval time, and filters donations by category, unit, region, campaign scope, expiry and available quantity.
- **Allocation integrity:** specifies transactional reservations, consistent lock ordering, idempotency keys and balance revalidation to prevent over-allocation.
- **Traceability:** models approval decisions, delivery states, disputes, audit events and an outbox-based notification workflow.
- **Data design:** defines domain entities, relationships, cardinalities and persistence constraints.

Explore the [architecture specification](docs/02-architecture.md), [component design and matching pseudocode](docs/03-component-design.md) and [model catalog](models/README.md).

## Interactive UX prototype

The standalone HTML/CSS/JavaScript prototype demonstrates the four role-based journeys using synthetic data. Download the repository and open [`ux/prototype.html`](ux/prototype.html) in a browser. Select a role or scenario to explore the interface. No installation or server is required.

| Donation submission | Matching proposals |
| --- | --- |
| ![Donation form](ux/wireframes/s07.png) | ![Matching proposals](ux/wireframes/s12.png) |
| **Aid request** | **Campaign creation** |
| ![Aid request form](ux/wireframes/s08.png) | ![Campaign form](ux/wireframes/s19.png) |

[Screen catalog and UX specification](docs/04-ux.md) · [Wireflow atlas](ux/wireflow.html) · [Example navigation graph](ux/nsu/uc-02-graph.svg)

## Engineering documentation

| Phase | Deliverables |
| --- | --- |
| 01 — Requirements & Analysis | [SRS, business rules and use cases](docs/01-requirements.md) |
| 02 — Architecture | [Domain model, modular architecture and deployment](docs/02-architecture.md) |
| 03 — Component Design | [Service contracts, matching algorithm and persistence design](docs/03-component-design.md) |
| 04 — User Experience | [Content objects, navigation and interface specification](docs/04-ux.md) |
| Design assurance | [Requirements traceability and verification scenarios](docs/05-validation.md) |
| Design rationale | [Architecture and redesign decisions](docs/06-decisions.md) |

## Design assurance

The UX documentation records browser rendering of all 40 screens and interaction checks for positive quantities, category/unit compatibility, valid submission navigation and receipt confirmation. The requirements traceability matrix links requirements, use cases, design models and planned implementation verification cases.

## Tools and techniques

UML · Object-Oriented Analysis and Design (OOAD) · SRS · CRC · ERD · PlantUML · Graphviz · HTML · CSS · JavaScript · PostgreSQL (target data platform) · RBAC design · Transactional service design

Editable modeling sources are organized for version control and [Visual Paradigm handoff](visual-paradigm/README.md).

## Repository structure

```text
.
├── docs/                 # Requirements, architecture, design and validation
├── models/               # Core modeling sources and catalog
├── ux/                   # Interactive prototype, wireframes and navigation
├── visual-paradigm/      # Model transfer workflow
├── index.html            # Prototype entry point for static hosting
└── README.md
```

## Project context

Developed as a redesigned software engineering portfolio case study based on Software Engineering II group coursework. The deliverables combine system specifications, modeling sources and a browser-based UX prototype. See [credits](CREDITS.md) for project provenance.
