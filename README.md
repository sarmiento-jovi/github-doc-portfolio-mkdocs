# Documentation Specialist Portfolio | Enterprise Documentation Portal

## Overview

The Enterprise Documentation Portal is an independent portfolio project in the Enterprise Documentation category. I will use MadCap Flare to design, build, and maintain a central portal for documentation that teams manage across multiple projects.

The case study will focus on the solution, from the business challenges that shape the design to the way authors will share content and readers will navigate it. I will use documentation from the CardFlow Credit Origination Platform (CCOP) as sample content.

## Branch Purpose

The `enterprise_doc_portal` branch isolates portal development from the main portfolio. I will use this branch to design and validate the solution before integration.

- Design the portal architecture.
- Define the content hierarchy and navigation model.
- Configure MadCap Flare projects and shared resources.
- Migrate existing CardFlow documentation into Flare.
- Develop reusable components and standard templates.
- Automate repetitive documentation tasks.
- Establish content quality and governance practices.
- Test the published output and validate it against the project objectives.

## Business Context

In this representative enterprise scenario, departments maintain documents in separate repositories, formats, and authoring environments. Readers need to know where to look before they can find the information they need. Even closely related documents follow different structures and use different styles.

Authors have few ways to reuse content across documentation sets. When a shared procedure changes, they must locate, update, and check each copy manually. As the collection grows, these repeated tasks increase maintenance effort and make inconsistencies harder to detect.

## Project Objectives

- Give readers one place to access enterprise documentation.
- Make relevant topics easier to find through structured navigation and search.
- Establish an architecture that authors can maintain as the collection grows.
- Let authors reuse content and resources across projects.
- Standardize authoring practices and presentation.
- Reduce repetitive preparation and validation work through automation.
- Define governance practices that help keep content consistent over time.

## Proposed Solution

I will use MadCap Flare as the primary authoring and publishing platform. The proposed modular design will let authors maintain individual documentation projects independently while sharing content, branding, and publishing standards. Readers will access the projects through a single web portal.

| Capability | Description |
| --- | --- |
| Multi-Project Architecture | Organize documentation into projects that authors can maintain independently. |
| Global Project Linking (GPL) | Share selected content and resources across Flare projects. |
| Information Architecture | Arrange categories, documents, and topics in a logical hierarchy. |
| Contextual Navigation | Show navigation options relevant to the selected category or document. |
| Content Reuse | Maintain common topics, stylesheets, templates, and other resources for reuse. |
| Content Migration | Convert existing documents into structured topics. |
| Workflow Automation | Automate repetitive steps in content preparation, migration, and validation. |
| Content Quality | Define formatting and structural standards and check topics against them. |
| Publishing | Combine the projects into a unified web portal. |

## Project Deliverables

The case study will document the business rationale, architecture, and implementation of the proposed solution.

| Deliverable | Description | Status |
| --- | --- | --- |
| Project Overview | Business challenges, objectives, and project scope. | Planned |
| Solution Architecture | Flare project structure, Global Project Linking, shared resources, and publishing strategy. | Planned |
| Information Architecture | Content hierarchy, contextual navigation, search, and discoverability. | Planned |
| Content Migration | Migration strategy and method for converting Microsoft Word documents into Flare topics. | Planned |
| Workflow Automation | Repetitive documentation tasks and the workflows that will automate them. | Planned |
| Content Quality | Validation, consistency, maintainability, and governance practices. | Planned |
| Solution Demonstration | Walkthrough of the working documentation portal. | Planned |
| Results and Lessons Learned | Evaluation of operational efficiency, maintainability, scalability, and implementation challenges. | Planned |

## Technology Stack

I will use Flare to build the portal. The existing portfolio uses Markdown and Material for MkDocs to present case studies.

| Technology or Capability | Purpose |
| --- | --- |
| MadCap Flare | Author topics, manage projects, and publish the portal in HyperText Markup Language 5 (HTML5). |
| Global Project Linking (GPL) | Share resources and reuse content across Flare projects. |
| Extensible HyperText Markup Language (XHTML) | Structure the content of individual Flare topics. |
| Cascading Style Sheets (CSS) | Define portal branding, layout, and presentation. |
| JavaScript | Enhance navigation and add interactive features. |
| Microsoft Word | Supply source documents for migration into Flare. |
| Git and GitHub | Track changes and manage the repository. |
| Markdown | Write the portfolio case study. |
| Material for MkDocs | Integrate the case study into the published portfolio. |

## Documentation Practices

I will apply these practices throughout the documentation lifecycle.

- **Authoring and reuse** ? Write task-focused topics and maintain shared content in a single source.
- **Information architecture** ? Group related topics and define navigation paths between them.
- **Migration and standardization** ? Map source documents to topics and apply consistent structures and templates.
- **Workflow automation and quality assurance** ? Automate repeatable checks and review migrated content for accuracy.
- **Governance and version control** ? Define how authors will review, track, publish, and maintain changes.

## Sample Content and Confidentiality

CardFlow is a fictional enterprise software as a service (SaaS) platform created for portfolio demonstrations. I will use independently developed CardFlow documentation, original branding, fictional sample data, and project resources I create for the portal.

I will exclude proprietary documentation, confidential business information, internal infrastructure details, and employer-owned assets.

## Development Status

**Status: In Development**

The project is currently in the planning and portfolio preparation stage. I will add implementation details, technical decisions, and supporting documentation as development progresses. I will integrate completed work into the main portfolio after review and validation.

## Related Resources

- [Published Documentation Specialist Portfolio](https://sarmiento-jovi.github.io/github-doc-portfolio-mkdocs/)
- [Main Repository](https://github.com/sarmiento-jovi/github-doc-portfolio-mkdocs/tree/main)
- [CardFlow Credit Origination Platform](docs/projects/saas-documentation/cardflow-credit-origination-platform/)
- [SaaS Documentation](docs/projects/saas-documentation/)
