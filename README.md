# Documentation Specialist Portfolio

## Overview

I'm Jovi Sarmiento, a Documentation Specialist with experience in enterprise software and Software as a Service (SaaS) documentation. I work with business and technical teams to document requirements, explain system behavior, and help users complete tasks.

This repository contains the source for my portfolio. The examples show how I use information architecture and technical visualization to connect documents across the software development lifecycle (SDLC). I use a docs-as-code approach to organize, version, and maintain web content alongside the original deliverables.

I'm developing my skills in application programming interface (API) documentation. I also plan to explore artificial intelligence (AI) and automation in documentation workflows.

## Live Portfolio

**[Visit Jovi Sarmiento's Documentation Specialist Portfolio](https://sarmiento-jovi.github.io/github-doc-portfolio-mkdocs/)**

## Portfolio Structure

### Home

The [home page](docs/index.md) introduces my work and highlights selected projects. The links below lead to their source files in this repository.

### Projects

The portfolio includes published case studies, an ongoing learning project, and plans for future work.

#### Projects Overview

The [projects overview](docs/projects/README.md) introduces each area and explains the documentation skills it demonstrates.

#### SaaS Documentation

The [SaaS documentation collection](docs/projects/saas-documentation/) shows how business stakeholders, developers, and end users can work from a shared set of requirements while using different documents.

##### CardFlow Credit Origination Platform

[CardFlow](docs/projects/saas-documentation/cardflow-credit-origination-platform/) is a fictional, multi-tenant enterprise SaaS platform for processing credit card applications. The case study follows the SDLC from business and system requirements through functional design, user stories, acceptance criteria, system architecture, and user assistance.

For example, readers can compare the requirements for submitting an application with the architecture that supports processing and the steps a user follows. I converted selected document-based deliverables to Markdown and organized them into linked topics for the web.

| Documentation Artifact | Web-Based Documentation | Downloadable PDF |
| --- | --- | --- |
| Business Requirements Document | [Web source][brd] | [PDF][pdf1] |
| System Requirements Specification | No | [PDF][pdf2] |
| Functional Design Document | No | [PDF][pdf3] |
| User Stories and Acceptance Criteria | No | [PDF][pdf4] |
| System Architecture Diagram | [Web source][architecture] | [PDF][pdf6] |
| User Guide | [Web source][guide] | [PDF][pdf7] |

[brd]: docs/projects/saas-documentation/cardflow-credit-origination-platform/artifacts/business-requirement-documents/
[architecture]: docs/projects/saas-documentation/cardflow-credit-origination-platform/artifacts/system-architecture-diagram/
[guide]: docs/projects/saas-documentation/cardflow-credit-origination-platform/artifacts/user-guide/
[pdf1]: docs/assets/downloads/cardflow/01-ccop-business-requirements-document.pdf
[pdf2]: docs/assets/downloads/cardflow/02-ccop-system-requirements-specification-document.pdf
[pdf3]: docs/assets/downloads/cardflow/03-ccop-functional-design-document.pdf
[pdf4]: docs/assets/downloads/cardflow/04-ccop-user-stories-and-acceptance-criteria.pdf
[pdf6]: docs/assets/downloads/cardflow/06-ccop-system-architecture-diagram.pdf
[pdf7]: docs/assets/downloads/cardflow/07-ccop-user-guide-document.pdf

#### Visual Documentation

Each [visual case study](docs/projects/visual-documentation/) explains the audience, source material, and design decisions behind a diagram.

- **GitHub's Documented Pull Request Workflow** uses a cross-functional flowchart to show who handles each step of a pull request.
- **OpenTelemetry Demonstration** uses a component architecture diagram to show how services fit together in a distributed application.
- **Northwind Core Order Data Model** uses an entity relationship diagram to isolate the tables and relationships involved in processing orders in Microsoft's Northwind database.
- **GitHub Actions and GitHub Pages Workflow Model** uses a technical process flow to trace documentation from source to publication.

#### API Documentation

My [API documentation learning project](docs/projects/api-documentation/) focuses on documenting REST endpoints, HTTP methods and status codes, parameters, authentication, and error handling. I'm studying how to write request and response examples and describe operations in OpenAPI. Samples are still in development.

#### AI Documentation & Automation

I [plan to explore](docs/projects/ai-documentation-automation/) how AI could help identify changes, compare documentation with source material, check consistency, and draft release notes. Human reviewers would verify the output against the sources and make final editorial decisions.

### Downloads

The [downloads page](docs/downloadable-documentation/) brings together the CardFlow PDFs, a [Requirements Traceability Matrix](docs/assets/downloads/cardflow/05-ccop-requirements-traceability-matrix.xlsx) in Excel format, and PDFs of all four diagrams.

### More About Me

These pages describe my professional background, the tools I use, and how I approach documentation decisions.

#### Professional Experience

My [professional profile and resume](docs/more-about-me/professional-experience/) cover enterprise and SaaS documentation, structured authoring, publishing, and collaboration with business and technical teams.

#### Skills & Tools

[Skills & Tools](docs/more-about-me/skills-tools/) connects documentation methods with tools and deliverables. Examples include structured authoring with MadCap Flare and Oxygen XML, collaboration in Confluence, and diagramming with Microsoft Visio and draw.io. The page also distinguishes my developing API skills from planned AI work.

#### About My Work

[About My Work](docs/more-about-me/about-my-work/) explains how I assess the audience, purpose, and relationships between topics before choosing text, diagrams, or both. It also covers how I continue to develop my skills.

## Technology Stack

The [site configuration](mkdocs.yml) and [Python dependencies](requirements.txt) describe the publishing setup.

| Technology | Purpose |
| --- | --- |
| Markdown and HTML | Write topics and structure custom page elements. |
| Python and MkDocs | Run the static site generator and build the portfolio. |
| Material for MkDocs | Provide the theme, breadcrumbs, and page navigation. |
| MkDocs search and awesome-nav plugins | Index content for search and organize navigation using `.nav.yml` files. |
| CSS and JavaScript | Customize layouts, image previews, and navigation between documents. |
| Git and GitHub | Track changes and host the source repository. |
| GitHub Pages | Serve the published portfolio. |

The GitHub Actions diagram illustrates a publishing workflow. The `main` branch contains no GitHub Actions workflow files.

## Branching Strategy

The branches have the following intended roles. Feature branches may include their own `README.md` files describing development objectives.

| Branch | Purpose | Lifecycle |
| --- | --- | --- |
| `main` | Maintain stable, release-ready portfolio source. | Long-lived |
| `sandbox` | Integrate and test updates before release. | Long-lived |
| Feature branches | Isolate work on individual projects or enhancements. | Typically temporary |
| `gh-pages` | Store the generated website. Make corrections in the source and rebuild. | Refreshed on publication |

## Project Development Status

| Project Area | Status | Description |
| --- | --- | --- |
| SaaS Documentation | Available | CardFlow web topics and downloadable deliverables. |
| Visual Documentation | Available | Four diagrams with explanations of design decisions. |
| API Documentation | In Development | Learning objectives are published. Reference samples are pending. |
| AI Documentation & Automation | Planned | Proposed areas of study are outlined. |

## Repository Status

I actively maintain this portfolio and update it as I complete new documentation projects and develop my technical skills.
