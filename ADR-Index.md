# Architecture Decision Records

This directory holds the retained architecture decision records (ADRs) for
vi-history-suite. Each ADR captures one significant design decision — its
context, the decision, and its consequences — so the reasoning behind the
architecture stays close to the code and reviewable in Git.

## How ADRs are leveraged by documentation

- Architecture documentation ([[Architecture-Packet]]) links to the
  ADRs for the "why" behind a design rather than restating rationale inline.
- When a decision is also promoted into the requirements package
  (`docs/requirements/`), the ADR names the authoritative `VHS-REQ-*` /
  `VHS-SYS-REQ-*` requirement and serves as the design record behind it.
- New significant decisions add a new ADR (copy [[ADR-Template]],
  take the next number) and a row in the index below; superseding decisions set
  the older ADR's status to `Superseded` and link forward.

The index and the required structure are enforced by `npm run adr:check`
(`scripts/checkAdrIndex.js`), which also runs as a pre-push git hook.

## Index

| ADR | Title | Status |
| --- | --- | --- |
| [[ADR-0001]] | GitHub-First Release And Traceability Governance | Active |
| [[ADR-0002]] | Selected-File On-Demand VI History Eligibility | Accepted |
| [[ADR-0003]] | Dynamic LabVIEW Container Image Selection | Accepted |
| [[ADR-0004]] | Version-Aware LabVIEW Container Execution | Accepted |
| [[ADR-0005]] | Preview-Cache Fabric | Accepted |
| [[ADR-0006]] | Independent Dev-Tools Versioning And Runtime Pinning | Accepted |
| [[ADR-0007]] | Selected-File VI History Core | Accepted |
| [[ADR-0008]] | Host LabVIEW Comparison Runtime Selection And Gating | Accepted |
| [[ADR-0009]] | Fail-Closed Runtime Evidence And Diagnostics | Accepted |
| [[ADR-0010]] | Explicit Compare Action, Reports, And Semantic Surfaces | Accepted |
| [[ADR-0011]] | GitHub-First Marketplace Identity | Accepted |
| [[ADR-0012]] | Lightweight Public Verification And Definition Of Done | Accepted |
| [[ADR-0013]] | Optional Human Validation And Maintainer Surfaces | Accepted |
| [[ADR-0014]] | Agent-Targetable Requirements Contract | Accepted |
| [[ADR-0015]] | Release State Read-Model And Gated Publish Authority | Accepted |
| [[ADR-0016]] | Coverage-Led Assurance Operating Model | Accepted |
| [[ADR-0017]] | Container Image Version Selection UX | Accepted |
| [[ADR-0018]] | Agent Operating Control-Plane And Repo-Truth Read-Model | Accepted |
| [[ADR-0019]] | Agent Environment Consistency Gate | Accepted |
| [[ADR-0020]] | Governed Control-Plane Write Path | Accepted |
| [[ADR-0021]] | Governance Gate-Tooling Integrity | Accepted |
| [[ADR-0022]] | Dev-Host And Build Tooling Integrity | Accepted |
| [[ADR-0023]] | Control-Plane Loop | Accepted |
| [[ADR-0024]] | Self-Hosted Integration-Coverage Lane | Accepted |
| [[ADR-0025]] | Additive Semantic-Comparison Schema Evolution For Change Classification | Accepted |
| [[ADR-0026]] | Consumer Copilot Cloud-Agent MCP Enablement | Accepted |
| [[ADR-0027]] | ML Latent-Structure Research Data, Evaluation, And Honesty Rails | Proposed |
| [[ADR-0028]] | Mirror-Mode Dual Real-Runtime LabVIEW Validation | Accepted |
| [[ADR-0029]] | Agent-Facing Runtime And Container Diagnostics | Accepted |
| [[ADR-0030]] | Cross-Host Empty-Swap Comparison Validation | Accepted |
| [[ADR-0031]] | LabVIEW-Free lvkit Semantic Backend | Accepted |
| [[ADR-0032]] | Deterministic Packet-Derived Agent Feedback With Screenshot Cross-Check | Accepted |
| [[ADR-0033]] | Agent-Readable VI Scan (lvkit Generate) | Accepted |
| [[ADR-0034]] | Full Perfmon Metadata via Additive Generic Channels | Accepted |
| [[ADR-0035]] | Local Branch-Flow Enforcement And Explicit Prototype Promotion | Accepted |
| [[ADR-0036]] | Verify Fork Wiki Submissions As Data | Accepted |

---

Generated from [docs/architecture/adr/README.md](https://github.com/svelderrainruiz/vi-history-suite/blob/develop/docs/architecture/adr/README.md) on `develop`. Edit the source in the repository, not this page.


<!-- sections -->
- [[ADR-0001]]
- [[ADR-0002]]
- [[ADR-0003]]
- [[ADR-0004]]
- [[ADR-0005]]
- [[ADR-0006]]
- [[ADR-0007]]
- [[ADR-0008]]
- [[ADR-0009]]
- [[ADR-0010]]
- [[ADR-0011]]
- [[ADR-0012]]
- [[ADR-0013]]
- [[ADR-0014]]
- [[ADR-0015]]
- [[ADR-0016]]
- [[ADR-0017]]
- [[ADR-0018]]
- [[ADR-0019]]
- [[ADR-0020]]
- [[ADR-0021]]
- [[ADR-0022]]
- [[ADR-0023]]
- [[ADR-0024]]
- [[ADR-0025]]
- [[ADR-0026]]
- [[ADR-0027]]
- [[ADR-0028]]
- [[ADR-0029]]
- [[ADR-0030]]
- [[ADR-0031]]
- [[ADR-0032]]
- [[ADR-0033]]
- [[ADR-0034]]
- [[ADR-0035]]
- [[ADR-0036]]
<!-- /sections -->
