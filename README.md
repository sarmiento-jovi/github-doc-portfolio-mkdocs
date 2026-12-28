# Documentation Specialist Portfolio | Sandbox

This branch serves as the primary development and testing environment for my Documentation Specialist Portfolio.

All ongoing portfolio updates, including new projects, documentation drafts, content revisions, design enhancements, and technical improvements, are maintained in this branch before their integration into `main`.

> [!IMPORTANT]
> This branch contains work in progress. Some documentation, features, and project implementations may be incomplete or subject to change.

[Published Portfolio](https://sarmiento-jovi.github.io/github-doc-portfolio-mkdocs/) · [Main Repository](https://github.com/sarmiento-jovi/github-doc-portfolio-mkdocs/tree/main)

## Branch Purpose

The `sandbox` branch provides a dedicated environment for the following activities.

- Developing new portfolio projects and documentation samples.
- Maintaining and refining existing documentation.
- Testing information architecture and navigation.
- Implementing styling and presentation improvements.
- Exploring documentation engineering and automation workflows.
- Validating changes before publication.

## Branching Strategy

| Branch | Purpose |
|---|---|
| `main` | Maintains the stable, release-ready portfolio source. |
| `sandbox` | Contains ongoing development, draft documentation, and experimental changes. |
| `gh-pages` | Contains the generated website output used for publication. |

## Development Workflow

1. Develop and update portfolio content in `sandbox`.
2. Preview changes locally using MkDocs.
3. Validate documentation, navigation, links, and presentation.
4. Review and integrate approved changes into `main`.
5. Publish the validated portfolio from `main`.

```mermaid
flowchart TD
    A[Sandbox] --> B[Local Preview and Validation]
    B -->|Requires revision| A
    B -->|Approved changes| C[Main]
    C -->|Deploy| D[GitHub Pages]
    D --> E[Published Portfolio]

    style A fill:#b45309,color:#fff
    style B fill:#64748b,color:#fff
    style C fill:#2563eb,color:#fff
    style D fill:#047857,color:#fff
    style E fill:#047857,color:#fff
```

## Testing and Validation

Portfolio updates undergo the following checks, where applicable.

- Markdown formatting and content accuracy
- Navigation hierarchy and internal links
- Documentation consistency
- Desktop and responsive presentation
- Technical accuracy
- Strict MkDocs build validation
- Confidentiality and public release suitability

## Publication

Only reviewed and approved changes are integrated into `main` for publication. Unfinished documentation and experimental implementations remain in `sandbox` until ready for release.
