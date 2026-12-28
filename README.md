# Technical Writing Portfolio

I'm Jovi Sarmiento, a Documentation Specialist working with enterprise software and Software as a Service (SaaS) products. I write requirements, explain system behavior, and develop task-based guidance. This portfolio also shows how I use structured authoring, documentation engineering, and docs-as-code practices to maintain and publish that work.

**[Explore the published portfolio](https://sarmiento-jovi.github.io/github-doc-portfolio-mkdocs/)**

## Portfolio Overview

The [project collection](docs/projects/README.md) pairs writing samples with the decisions behind them. For example, you can follow a credit application from a business requirement to the steps a user takes, then see how I plan to adapt those steps for readers who arrive through search.

The [downloads page](docs/downloadable-documentation/README.md) collects documents, diagrams, and a traceability workbook. The Markdown topics, navigation files, and site customizations in this repository show how I organize the web editions.

## Featured Projects

### SaaS Documentation

[CardFlow Credit Origination Platform](docs/projects/saas-documentation/cardflow-credit-origination-platform/) is a fictional, multi-tenant SaaS case study. The available documentation covers business and system requirements, functional design, user stories and acceptance criteria, architecture, and user assistance.

Three documents are also available as linked web topics. Explore the [Business Requirements Document][brd], [System Architecture Diagram][architecture], and [User Guide][guide]. The [Requirements Traceability Matrix][matrix] connects related deliverables.

[brd]: docs/projects/saas-documentation/cardflow-credit-origination-platform/artifacts/business-requirement-documents/
[architecture]: docs/projects/saas-documentation/cardflow-credit-origination-platform/artifacts/system-architecture-diagram/
[guide]: docs/projects/saas-documentation/cardflow-credit-origination-platform/artifacts/user-guide/
[matrix]: docs/assets/downloads/cardflow/05-ccop-requirements-traceability-matrix.xlsx

### Structured Authoring & Publishing

The [MadCap Flare Documentation Portal][flare] case study is **in development**. It uses the existing CardFlow documentation to show how I would turn a Word chapter into topics that readers can use independently. The case study includes a [three-stage migration plan][migration], [topic design examples][topics], a [content reuse plan][reuse], and [validation criteria][quality].

The proposed implementation uses one Flare project and a responsive HTML5 publishing target. The working CardFlow Documentation Portal is still planned.

[flare]: docs/projects/structured-authoring-publishing/madcap-flare-documentation-portal/README.md
[migration]: docs/projects/structured-authoring-publishing/madcap-flare-documentation-portal/README.md#content-migration
[topics]: docs/projects/structured-authoring-publishing/madcap-flare-documentation-portal/README.md#topic-based-authoring
[reuse]: docs/projects/structured-authoring-publishing/madcap-flare-documentation-portal/README.md#single-sourcing-and-content-reuse
[quality]: docs/projects/structured-authoring-publishing/madcap-flare-documentation-portal/README.md#content-quality-and-validation

### Visual Documentation

Four [visual case studies](docs/projects/visual-documentation/) explain how the audience and communication problem informed each diagram. They cover GitHub's pull request workflow, the OpenTelemetry demonstration architecture, the Northwind order data model, and a GitHub Actions and GitHub Pages publishing workflow.

### API Documentation

My [application programming interface (API) documentation project](docs/projects/api-documentation/) is an ongoing learning initiative. I am studying endpoint descriptions, authentication, request and response examples, error handling, and OpenAPI. Reference samples are pending.

### AI Documentation & Automation

This [planned project area](docs/projects/ai-documentation-automation/) outlines potential uses of artificial intelligence (AI) in change detection, consistency checks, and release note drafting, with human review of source accuracy.

## Documentation Approaches

- **Document-based writing** — Complete PDF deliverables support review of a specification or guide as a whole. The Excel workbook supports requirements tracing.
- **Topic-based authoring** — A task such as [Uploading Supporting Documents][upload] gives readers the starting point, numbered steps, and expected result on one page.
- **Information architecture** — Nested navigation files organize topics by document. Custom footer logic keeps sequential reading within each CardFlow artifact.
- **Content reuse** — The Flare design identifies where shared login instructions, product variables, or snippets could replace duplicate text and where role-specific instructions should stay separate.
- **Docs-as-code and automation** — Git tracks content and configuration together. MkDocs generates pages, navigation, and the search index from source files. A strict build turns warnings into build failures.

[upload]: docs/projects/saas-documentation/cardflow-credit-origination-platform/artifacts/user-guide/credit-applications/uploading-supporting-documents.md

## Technology Stack

| Technology | Purpose |
| --- | --- |
| Markdown and HTML | Author topics and structure custom page elements. |
| Git and GitHub | Maintain source history and review changes. |
| Python and MkDocs | Run the local preview, build the static site, and validate it in strict mode. |
| Material for MkDocs | Provide the theme, breadcrumbs, and navigation components. |
| MkDocs search and awesome-nav plugins | Generate the search index and assemble navigation from nested `.nav.yml` files. |
| CSS and JavaScript | Style pages and control image previews, tables of contents, and navigation boundaries. |
| GitHub Pages | Host the published portfolio. |

## Repository Structure

```text
.
├── docs/
│   ├── index.md                     Portfolio home page
│   ├── .nav.yml                     Top-level navigation
│   ├── projects/                    Case studies, topics, and project navigation
│   ├── downloadable-documentation/  Download catalog
│   ├── assets/                      Documents, images, and branding
│   ├── more-about-me/               Professional background and skills
│   ├── stylesheets/                 Site styles
│   └── javascripts/                 Navigation and interaction logic
├── overrides/                       Material theme customizations
├── mkdocs.yml                       Site configuration
├── requirements.txt                 Python dependencies
└── README.md                        Repository guide
```

## Documentation Workflow

1. Edit the Markdown source and associated assets. Update the relevant navigation file when adding or moving a topic.
2. Preview the affected pages. Check headings, links, downloads, and document boundaries on desktop and narrow screens.
3. Review the Git diff, check for whitespace errors, and run a strict build. Check external destinations separately.
4. Commit reviewed source changes. For publication, generate the static site with MkDocs and publish the output through GitHub Pages.

The GitHub Actions diagram is a documentation sample. This repository contains no GitHub Actions workflow that automatically builds or deploys the portfolio.

## Local Development

Use Python 3 with pip and Git. From the repository root, create a virtual environment outside the working tree and activate it. The following commands use PowerShell.

```powershell
python -m venv "$HOME\.venvs\writing-portfolio"
& "$HOME\.venvs\writing-portfolio\Scripts\Activate.ps1"
python -m pip install -r requirements.txt
```

Start the local preview and open the address printed by MkDocs.

```powershell
python -m mkdocs serve
```

Stop the server with Ctrl+C. Review pending changes and build the site in strict mode.

```powershell
git status --short
git diff --check
python -m mkdocs build --strict
```

The build writes to the ignored `site/` directory by default. Edit files under `docs/` to change the published content.

## Author

**Jovi Sarmiento** · Documentation Specialist

[Professional experience](docs/more-about-me/professional-experience/) · [Skills & Tools](docs/more-about-me/skills-tools/) · [About My Work](docs/more-about-me/about-my-work/)
