# CI/CD

> _Auto-generated DeepWiki. Derived from static analysis of the repository at the referenced commit. Verify against source before relying on operational details._

**Repository:** [`rseshi1/cicd-pipeline-train-schedule-pipelines`](https://github.com/rseshi1/cicd-pipeline-train-schedule-pipelines)  
**Default branch:** `master`  
**Generated:** 2026-06-25 01:18 UTC

## Pipeline overview

```mermaid
flowchart LR
    A[Commit / PR] --> B[Checkout]
    B --> Deps[Install dependencies]
    Deps --> Test[Run tests]
    Test --> Pages[Publish DeepWiki]
```

## Workflows

_No GitHub Actions workflows detected. This DeepWiki adds `.github/workflows/publish-deepwiki.yml` to publish this documentation._

## Other CI systems

- `Jenkinsfile`

## DeepWiki publishing

This repository includes `.github/workflows/publish-deepwiki.yml`, which builds
the MkDocs site and deploys it to **GitHub Pages** on push to `master`.
