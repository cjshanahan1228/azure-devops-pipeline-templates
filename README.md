# Azure DevOps Pipeline Templates

**Production-grade, reusable YAML pipeline templates for Azure DevOps**

A clean, well-documented template library designed to help teams ship faster with consistency, security, and governance at scale.

> **Target Audience for this Portfolio Project**: Senior Azure DevOps / Platform Engineering roles. This repository demonstrates deep, practical expertise in YAML templating, multi-stage pipelines, supply-chain security, passwordless authentication (WIF/OIDC), and flexible deployment across modern Azure services.

---

## Why This Exists

Most organizations end up with dozens of slightly different pipelines that are hard to maintain and audit. This template library solves that by providing:

- **Single source of truth** for CI/CD logic via a reusable template repository pattern
- **Security by design** using `extends` templates + feature flags for SBOM, vulnerability scanning, and digest pinning
- **Flexibility without chaos** — one set of templates supports multiple deployment targets and application types
- **Real-world production patterns**: Workload Identity Federation (WIF), image digest pinning, environment approvals, and template versioning

Hiring managers should see: *"This engineer understands how to build pipelines that scale across teams and services without becoming a maintenance burden."*

---

## Current Scope (MVP)

| Area                    | Status      | Notes |
|-------------------------|-------------|-------|
| **Governance (extends)** | ✅ Complete | `pipeline-extends-base.yml` — the skeleton everything hangs off |
| **Build & Test**        | In Progress | .NET 8 first-class (minimal API sample) |
| **Security + SBOM**     | Planned     | Container scanning + SBOM generation + digest pinning |
| **Deploy**              | Planned     | Primary: **Azure Container Apps**<br>Secondary: **Azure App Service** (IIS / Windows hosting) |
| **WIF / OIDC**          | Designed-in | Passwordless service connections throughout |
| **Template Versioning** | Designed-in | Consumers pin via `ref: refs/tags/vX.Y.Z` |
| **AKS / Helm**          | Deferred    | Future extension |

**Sample Application**: .NET 8 Minimal API (containerized) included for end-to-end demonstration.

---

## Repository Structure

```
azure-devops-pipeline-templates/
├── README.md
├── docs/
│   ├── architecture.md
│   ├── consuming-guide.md
│   └── versioning.md
├── templates/
│   ├── governance/
│   │   └── pipeline-extends-base.yml      # ← Start here (the governance layer)
│   ├── ci/
│   │   └── build-and-test-template.yml
│   ├── security/
│   │   └── sbom-and-scan-template.yml
│   ├── cd/
│   │   └── deploy-template.yml            # Parameterized for containerApps | azureAppService
│   └── common/
│       └── ...
├── examples/
│   ├── consuming-pipeline.yml             # Shows exactly how to reference this repo
│   └── sample-app/                        # .NET 8 Minimal API + Dockerfile + consuming pipeline
│       ├── src/
│       ├── Dockerfile
│       └── azure-pipelines.yml
├── scripts/                               # Helper scripts (SBOM, digest extraction, etc.)
└── .gitignore
```

---

## Quick Start – Consuming These Templates

### 1. Reference this repository in your pipeline

```yaml
resources:
  repositories:
  - repository: pipelineTemplates
    type: github
    name: <your-github-org>/azure-devops-pipeline-templates
    ref: refs/tags/v1.0.0          # ← Template library versioning in action
```

### 2. Extend the governance template (recommended)

```yaml
trigger:
  branches:
    include:
    - main

extends:
  template: templates/governance/pipeline-extends-base.yml@pipelineTemplates
  parameters:
    appName: 'my-dotnet-api'
    deployTarget: 'containerApps'     # or 'azureAppService'
    deployToProduction: true
    runSecurityScan: true
    generateSbom: true
    imageDigestPinning: true
    useWorkloadIdentity: true
```

That's it. The governance template wires in build, security, and deploy stages automatically.

See `examples/consuming-pipeline.yml` and `examples/sample-app/azure-pipelines.yml` for complete working examples.

---

## Key Production-Grade Features

- **Extends-based governance** — Enforces pipeline shape while allowing controlled customization
- **Workload Identity Federation (WIF/OIDC)** — No more long-lived service principal secrets
- **SBOM + Digest Pinning** — Supply chain security and immutable deployments
- **Multi-target deployment** — Same templates support Container Apps and Azure App Service (IIS-style)
- **Template versioning** — Pin to specific releases so changes don't break downstream pipelines unexpectedly
- **Environment-aware approvals** — Stages integrate with Azure DevOps Environment resources and approval gates

---

## Next Steps (How We're Building This)

This is an active portfolio project. Current priorities:

1. ✅ Governance extends base template
2. Build & Test template (with .NET 8 caching, test reporting, publish)
3. Security template (SBOM generation + Trivy/container scan + digest capture)
4. Deploy template (Container Apps primary + Azure App Service secondary)
5. Polish README, architecture diagram, and full documentation
6. Add validation pipeline that tests the templates themselves

---

## Contributing / Feedback

This repo is intentionally designed to be **consumable and extensible**. Suggestions for improvements that would make it even more impressive for senior roles are welcome.

---

**Built as Portfolio Project #1** by a Senior Azure DevOps Engineer targeting roles in the Charlotte, NC area. Focused on real enterprise patterns that hiring managers actually care about at scale.

---

*Last updated: June 2026*