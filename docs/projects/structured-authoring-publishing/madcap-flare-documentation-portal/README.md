<!-- PRE-PUBLICATION REVIEW:
Verify all implementation claims against the completed MadCap Flare project.
Confirm all three artifact URLs before merging into main.
-->

<style>
@media (max-width: 600px) {
  .md-typeset:has(#madcap-flare-documentation-portal) .md-typeset__table table {
    table-layout: auto !important;
  }

  .md-typeset:has(#madcap-flare-documentation-portal) table:not([class]) :is(th, td) {
    padding-inline: .4rem;
    overflow-wrap: normal;
  }
}
</style>

# MadCap Flare Documentation Portal

This case study presents the development of a responsive HTML5 documentation portal using MadCap Flare, based on my independently developed documentation for the fictional **[CardFlow Credit Origination Platform (CCOP)](../../saas-documentation/cardflow-credit-origination-platform/README.md)**.

The case study is published using Material for MkDocs, while the **CardFlow Documentation Portal** is published separately using MadCap Flare.

## What This Project Demonstrates

- Migrate Microsoft Word documentation into structured, topic-based content.
- Design information architecture and navigation around reader needs.
- Apply single sourcing and content reuse across multiple documents.
- Manage centralized templates, stylesheets, and shared resources.
- Configure, publish, and validate responsive HTML5 documentation.

## Project Artifacts

The following resources provide access to the published documentation, source files, and generated output.

<!-- TODO: Add published CardFlow Documentation Portal URL. -->
<!-- TODO: Add GitHub URL for MadCap Flare source project. -->
<!-- TODO: Add GitHub URL for published HTML5 output. -->

| Artifact | Description |
|---|---|
| **CardFlow Documentation Portal ↗** | Published HTML5 documentation portal. |
| **MadCap Flare Project Files ↗** | Source topics, shared resources, and project configurations on GitHub. |
| **Published HTML5 Files ↗** | Generated HTML5 documentation output on GitHub. |

## Project Overview

The CardFlow Documentation Portal provides centralized access to business requirements, system architecture, and user guidance through a unified web-based documentation environment.

Selected CardFlow documentation was imported from Microsoft Word into MadCap Flare and restructured into individual topics while preserving technical accuracy, document relationships, and procedural context.

### Project Architecture

A single MadCap Flare project manages the documentation set, enabling centralized maintenance of content, presentation, navigation, and publishing configurations.

| Component | Purpose |
|---|---|
| Content topics | Store individual concepts, tasks, and reference information. |
| Shared resources | Maintain reusable content, variables, templates, and stylesheets. |
| Table of contents (TOC) | Define document hierarchy and reading sequence. |
| HTML5 skin | Control the portal interface, navigation, and visual presentation. |
| Publishing target | Configure and generate the responsive HTML5 output. |

### Information Architecture

The portal organizes documentation into three hierarchical levels.

| Level | Purpose | Example |
|---|---|---|
| Product | Provides centralized access to the documentation set. | CardFlow |
| Document | Groups information according to its purpose and intended audience. | User Guide |
| Topic | Addresses a specific information need. | Uploading Supporting Documents |

The navigation structure supports sequential reading and direct topic access through search. Breadcrumbs, contextual cross-references, and document-specific navigation help readers understand where information belongs within the documentation set.

## Documentation Practices

The CardFlow Documentation Portal applies three core documentation practices:

- **Topic-Based Authoring** — How information is divided into individual topics.
- **Structured Authoring & Publishing** — How information is standardized and delivered.
- **Single Sourcing and Content Reuse** — How information is maintained efficiently.

### Topic-Based Authoring

Content is organized into self-contained topics that address specific reader needs. Each topic provides sufficient context for independent use while maintaining its relationship with the broader documentation set.

| Topic type | CardFlow example | Purpose |
|---|---|---|
| Concept | Credit Application Workflow | Explains the relationship between application submission, review, and approval. |
| Task | Uploading Supporting Documents | Provides instructions for attaching supporting documents to a credit application. |
| Reference | Application Status | Provides descriptions of application statuses and their corresponding meanings. |

### Structured Authoring & Publishing

Standardized topic structures, templates, and stylesheets establish consistency across the documentation set.

Procedural topics follow a common structure for prerequisites, instructions, step results, and expected outcomes. Presentation and publishing configurations are managed separately from the source content, allowing changes to be applied consistently across the portal.

The published output is validated for content consistency, navigation, cross-references, resource availability, and responsive behavior.

### Single Sourcing and Content Reuse

Shared information is maintained centrally to reduce duplication and simplify maintenance.

| Mechanism | Application |
|---|---|
| Variables | Product names and recurring terminology. |
| Snippets | Shared instructions, prerequisites, notes, and warnings. |
| Cross-references | Related procedures, concepts, and supporting information. |
| Shared resources | Common templates, stylesheets, and visual elements. |

Content reuse is applied where information remains accurate across different roles, workflows, and contexts.
