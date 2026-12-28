# Documentation Specialist Portfolio | Sandbox

The `sandbox` branch is the central integration and testing environment for ongoing development of Jovi Sarmiento's Technical Writing Portfolio. It brings together changes to the Markdown documentation, MkDocs configuration, and site layout before release.

> [!IMPORTANT]
> This branch may contain incomplete documentation, experimental features, and work in progress.

[Published portfolio](https://sarmiento-jovi.github.io/github-doc-portfolio-mkdocs/) · [Main branch](https://github.com/sarmiento-jovi/github-doc-portfolio-mkdocs/tree/main)

## 1. Branch Purpose

Use `sandbox` to combine updates from dedicated feature branches and test how they work together. Review the integrated portfolio here before promoting changes to `main`, keeping unfinished work separate from the production source.

This workflow also provides practical experience in Git repository management and documentation engineering through pull requests, build validation, and release reviews.

## 2. Branching Strategy

The repository uses a simplified Gitflow-inspired model. The table distinguishes existing branches from planned ones and describes their intended roles.

| Branch | Purpose | Lifecycle |
| --- | --- | --- |
| `main` | Maintain the stable source for production releases. | Existing, long-lived |
| `sandbox` | Integrate and validate changes across projects. | Existing, long-lived |
| `enterprise_doc_portal` | Develop the enterprise documentation portal. | Existing, feature branch |
| `vale-github-action` | Integrate Vale prose linting with GitHub Actions. | Existing, feature branch |
| `cicd_automation` | Develop automated build, validation, and release workflows. | Planned, feature branch |
| `api_documentation` | Expand the API documentation samples. | Planned, feature branch |
| `gh-pages` | Store the generated MkDocs site for publication. | Existing, refreshed on deployment |

### Branching Architecture

The diagram shows the intended workflow for future changes. It does not record branch ancestry or imply that merging into `main` triggers deployment.

```mermaid
flowchart TD
    M[main] -->|Sync released changes| S[sandbox]
    S -.->|Release PR| M
    M -->|Publish approved build| P[gh-pages]
    S --> E[enterprise_doc_portal]
    S --> V[vale-github-action]
    S --> C["cicd_automation (planned)"]
    S --> A["api_documentation (planned)"]
    E -.-> S
    V -.-> S
    C -.-> S
    A -.-> S

    classDef production fill:#2563eb,color:#fff,stroke:#1e40af
    classDef integration fill:#b45309,color:#fff,stroke:#92400e
    classDef feature fill:#047857,color:#fff,stroke:#065f46
    classDef published fill:#475569,color:#fff,stroke:#334155
    class M production
    class S integration
    class E,V,C,A feature
    class P published
```

**Legend** — Blue marks production source, amber marks integration, green marks feature work, and gray marks generated output. Solid arrows point from source to destination for synchronization, feature creation, or publication. Dashed arrows point to the target of a pull request (PR).

## 3. Development Workflow

| Step | Activity | Source Branch | Target Branch |
| --- | --- | --- | --- |
| 1 | Create a branch for a focused change. | `sandbox` | Feature branch |
| 2 | Develop and commit the changes. | Feature branch | Feature branch |
| 3 | Preview and test locally. | Feature branch | Local preview |
| 4 | Open a pull request describing the changes and test results. | Feature branch | `sandbox` |
| 5 | Review the diff, resolve conflicts, and merge approved changes. | Feature branch | `sandbox` |
| 6 | Validate the integrated portfolio against the release criteria. | `sandbox` | Local preview |
| 7 | Open a release pull request and merge after approval. | `sandbox` | `main` |
| 8 | Build and publish the approved revision. | `main` | `gh-pages` |
| 9 | Delete the merged feature branch if no further work depends on it. | Feature branch | N/A |

## 4. Testing and Validation

### Local checks

With the [project dependencies](requirements.txt) installed, run these commands from the repository root. Repeat the checks on `sandbox` after integration.

1. Review the Markdown diff for accuracy, consistent terminology, formatting, and unintended drafts.
2. Start the local preview and open the address printed by MkDocs.

   ```sh
   mkdocs serve
   ```

3. Check the navigation order, page headings, and section anchors. Follow internal links, open external references, and test downloads. Inspect tables, diagrams, and menus at desktop and mobile widths.
4. Stop the preview with Ctrl+C and run a strict build. Resolve warnings and errors before release.

   ```sh
   mkdocs build --strict
   ```

### Planned automation

The current `sandbox` source contains no GitHub Actions workflows or Vale configuration. Planned checks include Vale prose linting and automated strict builds. When workflows are added, review their syntax, triggers, and permissions, then verify the results on a test pull request. Keep publication separate from development checks.

## 5. Release Criteria

Before merging a release pull request into `main`, confirm each item.

- [ ] Documentation is complete and reviewed.
- [ ] All changes intended for this release are integrated.
- [ ] The release contains no unintended drafts or experimental changes.
- [ ] The strict MkDocs build succeeds.
- [ ] Navigation, internal links, external links, and downloads have been verified.
- [ ] All applicable quality checks have passed.
- [ ] Existing published URLs are preserved where required.
- [ ] The destination branch's README has been reviewed and preserved.
- [ ] The portfolio is ready for production publication.

## 6. Branch Management Guidelines

- Keep `main` release-ready. Use `sandbox` for integration and validation.
- Isolate unfinished work on dedicated feature branches until it is ready for review.
- Review changes through pull requests and resolve merge conflicts before promotion.
- Preserve the destination branch's root README during merges. In particular, check the release diff to ensure this sandbox guide will not replace the portfolio overview on `main`.
- Publish only from approved revisions of `main`. Avoid deploying from development branches.
- Fix publication issues in the source and rebuild. Leave generated files on `gh-pages` untouched by hand.

## 7. Related Resources

- [Published Technical Writing Portfolio](https://sarmiento-jovi.github.io/github-doc-portfolio-mkdocs/)
- [Repository](https://github.com/sarmiento-jovi/github-doc-portfolio-mkdocs) · [Main branch](https://github.com/sarmiento-jovi/github-doc-portfolio-mkdocs/tree/main) · [GitHub Actions](https://github.com/sarmiento-jovi/github-doc-portfolio-mkdocs/actions)
- [MkDocs configuration](mkdocs.yml) · [Portfolio home page](docs/index.md)
- [CardFlow Credit Origination Platform](docs/projects/saas-documentation/cardflow-credit-origination-platform/) · [API documentation](docs/projects/api-documentation/) · [Visual documentation](docs/projects/visual-documentation/)
