# MadCap Flare Documentation Portal

<aside class="project-status" aria-label="Project status">
  <p class="project-status__heading">IN DEVELOPMENT</p>
  <p class="project-status__text">The project is in the planning and portfolio preparation stage. I will expand this case study as I build and validate the portal.</p>
</aside>

How can a reader who lands on a single procedure through search tell where to start and what happens next? I will use MadCap Flare to turn selected Microsoft Word content into self-contained topics that also work together as a guide.

The source is my independently developed documentation for the fictional [CardFlow Credit Origination Platform (CCOP)](../../saas-documentation/cardflow-credit-origination-platform/README.md). Material for MkDocs presents this case study. I will publish the **CardFlow Documentation Portal** separately as responsive HTML5 output from Flare.

**Live portal availability:** I will add the portal link here after implementation and validation.

## What This Project Demonstrates

The planned portal will show how I approach three authoring tasks.

- Migrate Word content into structured topics and organize navigation around reader goals.
- Maintain shared instructions in one place while preserving role-specific steps.
- Manage templates and stylesheets, evaluate automated quality checks, and validate responsive HTML5 output.

## Structured Authoring & Publishing

I will use the same upload procedure to test how a topic works on its own and within a guide. The first release will focus on web publishing. For future multi-channel publishing, I will assess which content can be shared across formats and which presentation rules need to change.

## Project Overview

The CardFlow case study covers requirements, architecture, and user assistance. Word and PDF editions give reviewers a complete document to read and annotate. Online readers may need just one task, such as attaching a supporting document to a credit application.

I will start with selected User Guide procedures and link them to relevant business requirements and architecture topics. Applicants will need clear instructions, reviewers will need to understand what happens to an uploaded file, and authors will need to keep related guidance consistent.

I will test whether readers can find the upload procedure without knowing its chapter, identify the required starting point, and verify the outcome. I will also check whether an author can update shared guidance once without changing instructions that differ by role.

## Project Architecture

I propose **one Flare project** for the initial release. The selected documents describe one product, share terminology and branding, and will use one web publishing target. Separate projects would add synchronization and build dependencies before there is a need for independent releases.

I will group topics by document and task, using stable, descriptive filenames such as `uploading-supporting-documents.htm`. I will keep images near the topics that use them and group shared stylesheets, templates, and snippets by resource type. Variables will hold recurring values. Condition tags will identify content that may vary by audience.

I will keep the tables of contents and HTML5 target settings separate from the topic text. As the collection grows, I will check dependencies before moving or retiring topics. If documents later require independent release schedules, I will evaluate separate projects and Global Project Linking (GPL) for sharing selected resources across them.

## Information Architecture

The portal will organize content by product, document, and topic. In the User Guide, **Credit Application Processing** will introduce the task sequence. A reader who opens **Uploading Supporting Documents** directly will still need a way to return to that parent topic.

| Navigation element | Intended behavior |
| --- | --- |
| Product home | Explain when to use the requirements, architecture documentation, or user guide. |
| Table of contents (TOC) | Show the current document's hierarchy and highlight the active child topic. |
| Breadcrumbs | Show the path back to the parent topic and document, including after a search. |
| Previous and Next | Follow the document's reading order and stop at its boundaries. |
| Cross-references and related topics | Link to a prerequisite within a procedure or offer a related task at the end. Label links that lead to another document. |
| Search | Return results across documents and distinguish a requirement from a procedure with a similar title. |

## Content Migration

I will pilot the Word import with a section containing numbered steps, screenshots, and links. The pilot will show which formatting decisions can be applied consistently across the remaining content.

| Stage | Work and review checkpoint |
| --- | --- |
| 1. Content Preparation and Cleanup | Assess Word styles, normalize heading levels, check table headers and list numbering, and inventory images and captions. Flag missing resources for review. |
| 2. Pre-Import Review | Map Word styles to the Flare stylesheet, configure topic generation, and inspect a sample import. Confirm that heading-based splits keep prerequisites, steps, and results together. |
| 3. Post-Import Integration | Compare topics with the source, reconnect images, resolve cross-references, and add topics to the TOC. Validate the sequence and formatting in a test build. |

I will evaluate automated checks for skipped headings, missing images, and topics absent from the TOC. I will review exceptions manually before accepting a split or changing the meaning of a procedure.

## Topic-Based Authoring

I will use the reader's goal to decide where a topic begins and ends. For example, the credit application chapter could support three different ways of finding information.

| Topic type | Proposed CardFlow example | Authoring decision |
| --- | --- | --- |
| Concept | Credit Application Workflow | Explain how submission, review, and approval relate before introducing individual tasks. |
| Task | Uploading Supporting Documents | Start with the application record, give numbered steps, and state how to confirm the upload. |
| Reference | Application Status | Organize status information from Tracking Application Status for quick lookup. |

I will use a descriptive title, a matching filename, and a consistent heading hierarchy. Each task will identify its context even when opened from search. For the upload task, I will retain the **Documents** section and **Upload Document** control names from the guide. A related link to **Submitting an Application** will let readers continue without duplicating the submission steps.

## Single Sourcing and Content Reuse

Before reusing content, I will compare the source passages for differences in permissions, prerequisites, and outcomes. Similar wording alone will not justify sharing a procedure.

| Flare feature | Proposed use in CardFlow |
| --- | --- |
| Variables | Maintain the product name in one place and check its use in headings and body text. |
| Snippets | Share an identical prerequisite, note, or warning only where the same instruction applies. |
| Reusable topics and cross-references | Link to Logging In from tasks that require access. Compare application and amendment uploads before deciding whether their steps can share a topic. |
| Conditions | Test condition tags on role-specific text only if an audience-specific output needs it. Check that conditional text leaves complete instructions in each variant. |
| Shared resources | Apply common styles and templates while using the guide's role names consistently across related topics. |

## Styling and Publishing

I will use topic templates to keep prerequisites, steps, and results in a predictable order. Cascading Style Sheets (CSS) will control typography, spacing, table headers, and responsive images. I will check that screenshots remain legible and captions stay with the correct image.

I will configure the HTML5 skin for CardFlow branding, navigation, and search. The publishing target will bring together the TOC, skin, and applicable conditions. I will generate a test build and review the home page, search results, and direct topic links at several screen widths. Print page layouts are outside the initial web release.

## Content Quality and Validation

I will review both the authoring source and the output that readers receive.

| Quality dimension | Validation criteria |
| --- | --- |
| Structure and accuracy | Before publishing, check titles, heading order, terminology, and complete procedures against the source and authoring standards. |
| Reuse and maintenance | Review snippet dependencies, variable values, and conditional text. Rebuild affected topics after a shared change and check for missing context. |
| Links and resources | Resolve broken links, cross-references, and missing files. Confirm that published images, captions, and alternative text match the task. |
| Navigation and search | Check TOC order and document boundaries. Search for “upload” and verify that the procedure is distinguishable from related requirements. |
| Presentation | Check consistent formatting, readable tables, and responsive navigation on desktop and mobile. |
| Published output | After publication, open direct links in a fresh browser session and repeat the upload walkthrough from the portal home page. |

## Solution Demonstration

The planned walkthrough will start on the CardFlow product home page. Readers will open the User Guide, follow its TOC to the upload task, and compare that route with a search. They will follow cross-references to related topics and see how shared content appears in context on desktop and mobile. I will use those examples to explain the authoring choices behind the published pages.

## Results and Lessons Learned

I will record the cleanup and review effort for the pilot import, then trace a shared content change through editing, rebuilding, and verification. This will help assess authoring effort, maintainability, and when reuse introduces extra review work.

I will compare browsing and search by observing wrong turns, unsuccessful queries, and whether readers reach the intended task. I will also compare styling across topics and check whether repeated builds produce consistent output. I will document technical limitations, implementation challenges, and proposed improvements alongside the evidence for each lesson.
