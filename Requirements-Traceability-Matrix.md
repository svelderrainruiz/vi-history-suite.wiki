# Requirements Traceability Matrix

Requirement to its status and tests, from the same sources as the repository matrix: the specification and `requirements/rtm.csv`.

Related: [[Software-Requirements-Specification]], [[Home]].

| Requirement | Title | Status | Area | Tests |
| --- | --- | --- | --- | --- |
| [[VHS-REQ-001]] | VI Content Signature Detection | Active | Detection | — |
| [[VHS-REQ-003]] | Optional Strict RSRC Header | Active | Detection | — |
| [[VHS-REQ-010]] | Minimal Local Probe Reads | Active | Detection | — |
| [[VHS-REQ-011]] | Non-File URI Probe Fallback | Active | Detection | — |
| [[VHS-REQ-006]] | Tracked History Eligibility | Active | Git History Eligibility | — |
| [[VHS-REQ-007]] | NUL-Safe Git Path Parsing | Active | Git History Eligibility | — |
| [[VHS-REQ-008]] | Bounded Commit Queries | Active | Git History Eligibility | — |
| [[VHS-REQ-061]] | Most-Specific Git Repository Resolution | Active | Git History Eligibility | — |
| [[VHS-REQ-012]] | Workspace Trust Gate | Active | Workspace Safety | — |
| [[VHS-REQ-013]] | Selected-File Menu Entry And Eligibility Gate | Active | Menu Gating | — |
| [[VHS-REQ-082]] | Primary Command Identifier | Active | Extension Manifest | — |
| [[VHS-REQ-004]] | Explorer And Editor Menu Contributions | Active | Extension Manifest | — |
| [[VHS-REQ-083]] | Lean Activation Without Indexing Side Effects | Active | Extension Manifest | — |
| [[VHS-REQ-084]] | Limited Untrusted Workspace Capability | Active | Extension Manifest | — |
| [[VHS-REQ-016]] | History Webview Panel | Active | History Panel | [[TEST-016]] |
| [[VHS-REQ-017]] | Factual History Panel Content | Active | History Panel | [[TEST-017]] |
| [[VHS-REQ-039]] | Copy Review Packet | Active | History Panel | [[TEST-039]] |
| [[VHS-REQ-040]] | Factual Review Packet Text | Active | History Panel | — |
| [[VHS-REQ-639]] | Commit Body In History Panel | Active | History Panel | [[TEST-639]] |
| [[VHS-REQ-133]] | Explicit Compare Pair Workflow | Active | Comparison Reports | [[TEST-133]] |
| [[VHS-REQ-127]] | Revision Blob Specifiers | Active | Comparison Reports | — |
| [[VHS-REQ-128]] | Revision Blob VI Verification | Active | Comparison Reports | — |
| [[VHS-REQ-624]] | Per-Revision Tree Staging For Comparison | Active | Comparison Reports | — |
| [[VHS-REQ-625]] | Library-Member Compared-VI Disclosure | Active | Comparison Reports | — |
| [[VHS-REQ-626]] | Comparison Report Export For External Viewing | Active | Comparison Reports | — |
| [[VHS-REQ-640]] | Self-Contained Single-File Comparison Report Output | Active | Comparison Reports | — |
| [[VHS-REQ-644]] | Commit Body In Comparison Report | Active | Comparison Reports | — |
| [[VHS-REQ-645]] | Configurable Comparison Report Flags | Active | Comparison Reports | [[TEST-620]] |
| [[VHS-REQ-646]] | LabVIEW Container Image Tag Model | Active | Runtime Discovery | — |
| [[VHS-REQ-647]] | Published Container Image Tag Discovery | Active | Runtime Discovery | — |
| [[VHS-REQ-648]] | Local Container Image Tag Discovery | Active | Runtime Discovery | — |
| [[VHS-REQ-649]] | Container Image Version Selection Setting And Quick-Pick | Active | Menu Gating | — |
| [[VHS-REQ-650]] | Selected Container Version Drives Both Providers With Fail-Closed Resolution | Active | Runtime Discovery | — |
| [[VHS-REQ-651]] | Chain Container Image Version Pick After Docker Provider Selection | Active | Menu Gating | — |
| [[VHS-REQ-641]] | Working-Tree (Uncommitted) Comparison Against a Prior Revision | Active | Comparison Reports | — |
| [[VHS-REQ-638]] | Comparison Report VI History Re-Entry Action | Active | Comparison Reports | — |
| [[VHS-REQ-642]] | Docker Daemon Not Running Comparison Toast | Active | Comparison Reports | — |
| [[VHS-REQ-643]] | Docker Not Installed Comparison Toast | Active | Comparison Reports | — |
| [[VHS-REQ-155]] | Comparison Runtime Discovery Diagnostics | Active | Runtime Discovery | [[TEST-155]] |
| [[VHS-REQ-147]] | Staged Comparison Inputs | Active | Comparison Reports | [[TEST-147]] |
| [[VHS-REQ-148]] | Retained Runtime Execution Evidence | Active | Comparison Reports | [[TEST-148]] |
| [[VHS-REQ-156]] | Linux Host-Native Headless Comparison Invocation | Active | Comparison Reports | [[TEST-623]] |
| [[VHS-REQ-596]] | Devcontainer Source Evaluation | Active | CI And Developer Environment | — |
| [[VHS-REQ-597]] | Lightweight Hosted CI | Active | CI And Developer Environment | [[TEST-597]] |
| [[VHS-REQ-598]] | Trusted Windows/LabVIEW Maintainer Workflow | Active | CI And Developer Environment | — |
| [[VHS-REQ-652]] | Trusted Linux/LabVIEW Maintainer Workflow | Active | CI And Developer Environment | — |
| [[VHS-REQ-599]] | Optional Vagrant Helper | Active | CI And Developer Environment | — |
| [[VHS-REQ-600]] | Marketplace Identity And Public Source Metadata | Active | Package Identity | — |
| [[VHS-REQ-601]] | Requirements As Agent Work Contracts | Active | Requirements | — |
| [[VHS-REQ-602]] | Dependency Maintenance Automation | Active | CI And Developer Environment | — |
| [[VHS-REQ-607]] | Field Intake Separation For Eligibility Reports | Active | Requirements | — |
| [[VHS-REQ-608]] | Diagnostic Test VSIX Distribution | Active | CI And Developer Environment | — |
| [[VHS-REQ-609]] | Governed Branch Promotion And Marketplace Release Automation | Active | CI And Developer Environment | — |
| [[VHS-REQ-610]] | Dashboard Aggregate Review | Active | Comparison Reports | [[TEST-610]] |
| [[VHS-REQ-611]] | Installed Bundled Documentation Surface | Active | Bundled Docs | [[TEST-611]] |
| [[VHS-REQ-612]] | Installed Runtime Settings CLI Preparation | Active | Runtime Settings | [[TEST-612]] |
| [[VHS-REQ-613]] | Coverage Intelligence And Test-Risk Mapping | Active | CI And Developer Environment | [[TEST-613]] |
| [[VHS-REQ-614]] | Test Harness Architecture For VS Code Orchestration | Active | CI And Developer Environment | [[TEST-614]] |
| [[VHS-REQ-615]] | Definition-of-Done Operating Requirement | Active | CI And Developer Environment | [[TEST-615]] |
| [[VHS-REQ-616]] | Runtime Auto-Selection And Stale Settings Repair | Active | Runtime Settings | [[TEST-616]] |
| [[VHS-REQ-617]] | Missing-Runtime User Notification And Status Surface | Active | Runtime Settings | [[TEST-617]] |
| [[VHS-REQ-619]] | Git Prerequisite Detection And First-Run Guidance | Active | Runtime Settings | — |
| [[VHS-REQ-620]] | Reactive Runtime Provider Selection And Quick-Pick | Active | Runtime Settings | [[TEST-620]] |
| [[VHS-REQ-621]] | Concurrent LabVIEW Bitness Conflict Diagnostic | Active | Runtime Settings | [[TEST-621]] |
| [[VHS-REQ-653]] | Concurrent LabVIEW Version Conflict Diagnostic | Active | Runtime Settings | [[TEST-621]] |
| [[VHS-REQ-658]] | LabVIEW VI Version Too New Compare Failure Diagnostic | Active | Runtime Settings | — |
| [[VHS-REQ-654]] | Live Container Image Pull Progress | Active | Runtime Discovery | — |
| [[VHS-REQ-655]] | Stable Byte-Percentage Pull Progress | Active | Runtime Discovery | — |
| [[VHS-REQ-656]] | Container Image Pull Phase Signaling | Active | Runtime Discovery | — |
| [[VHS-REQ-657]] | Version-Aware LabVIEW Container Execution | Active | Runtime Discovery | — |
| [[VHS-REQ-627]] | LabVIEW CLI Prerequisite Gate For VI History Open | Active | Runtime Settings | — |
| [[VHS-REQ-629]] | LabVIEW CLI Install Offer When LabVIEW Is Installed | Active | Runtime Settings | — |
| [[VHS-REQ-622]] | Automated End-to-End Windows Runtime Conflict Verification Harness | Active | Verification Infrastructure | [[TEST-622]] |
| [[VHS-REQ-623]] | Windows Host-Native VI Server TCP Preflight Parity | Active | Comparison Reports | [[TEST-623]] |
| [[VHS-REQ-628]] | Actionable VI Server Disabled Comparison Guidance | Active | Comparison Reports | — |
| [[VHS-REQ-663]] | Linux Container Bind-Mount Visibility Diagnostic | Active | Comparison Reports | — |
| [[VHS-REQ-630]] | Actionable VI Server Guidance For LabVIEW CLI Connection Failure | Active | Comparison Reports | — |
| [[VHS-REQ-631]] | Pre-Panel VI Server Prerequisite Gate For VI History Open | Active | Runtime Settings | — |
| [[VHS-REQ-632]] | Host LabVIEW Install Catalog Parity | Active | Runtime Settings | — |
| [[VHS-REQ-633]] | Manual LabVIEW Runtime Path Override | Active | Runtime Settings | — |
| [[VHS-REQ-634]] | Authoritative Host Fallback For LabVIEW CLI Open Gate | Active | Runtime Settings | — |
| [[VHS-REQ-635]] | Selected-File On-Demand Eligibility | Active | Git History Eligibility | [[TEST-635]] |
| [[VHS-REQ-636]] | Pre-Panel LabVIEW Bitness Conflict Gate For VI History Open | Active | Runtime Settings | — |
| [[VHS-REQ-637]] | Pre-Panel LabVIEW Version Mismatch Gate For VI History Open | Active | Runtime Settings | — |
| [[VHS-REQ-659]] | Single-VI Interactive Preview Rendering | Active | Comparison Reports | — |
| [[VHS-REQ-660]] | Source Control Semantic Change Hover | Active | Review Workflow | — |
| [[VHS-REQ-661]] | On-Demand VI Semantic PR Review Workflow | Active | CI And Developer Environment | — |
| [[VHS-REQ-662]] | VI Semantic Comparison Model And Agent MCP Surface | Active | Review Workflow | — |
| [[VHS-REQ-712]] | LabVIEW-Free lvkit Semantic Comparison Backend | Active | Review Workflow | — |
| [[VHS-REQ-714]] | Single-VI lvkit Scan Provider | Active | Review Workflow | — |
| [[VHS-REQ-716]] | lvkit VI Scan Store and Generated-Code Retrieval Tool | Active | Review Workflow | — |
| [[VHS-REQ-717]] | Preview-Time VI Scan Trigger | Active | Review Workflow | — |
| [[VHS-REQ-719]] | Local Branch-Flow Enforcement and Explicit Prototype Promotion | Active | Repository Governance | — |
| [[VHS-REQ-702]] | VI Semantic Change Classification | Active | Review Workflow | — |
| [[VHS-REQ-703]] | VI Preview And Comparison Correlation | Active | Review Workflow | — |
| [[VHS-REQ-664]] | Preview And Comparison Cache Warming On VI Change | Active | Comparison Reports | — |
| [[VHS-REQ-665]] | Win32 Host-Native Headless Comparison For 32-bit LabVIEW Parity | Active | Comparison Reports | — |
| [[VHS-REQ-666]] | Mandatory Local Vagrant Release Attestation | Active | CI And Developer Environment | — |
| [[VHS-REQ-715]] | Full Perfmon Metadata Capture and Generic Channel Series | Active | CI And Developer Environment | — |
| [[VHS-REQ-707]] | Mirror-Mode Dual Real-Runtime LabVIEW Validation | Active | CI And Developer Environment | — |
| [[VHS-REQ-708]] | Mirror-Mode ML-Consumable Parity Corpus | Active | CI And Developer Environment | — |
| [[VHS-REQ-710]] | NI LabVIEW Linux Container Setup Diagnostics | Active | CI And Developer Environment | — |
| [[VHS-REQ-711]] | Cross-Host Empty-Swap Comparison Validation | Active | CI And Developer Environment | — |
| [[VHS-REQ-667]] | Versioned Dev-Tools GitHub Release Channel | Active | CI And Developer Environment | — |
| [[VHS-REQ-668]] | Supply-Chain State Read-Model | Active | CI And Developer Environment | — |
| [[VHS-REQ-669]] | Serialized Local VI Server Acquisition | Active | Comparison Reports | — |
| [[VHS-REQ-699]] | Single-Pass Comparison Preview Pipeline | Active | Comparison Reports | — |
| [[VHS-REQ-670]] | Release State Read-Model And Gated Publish Authority | Active | CI And Developer Environment | — |
| [[VHS-REQ-671]] | Headless Preview-Cache Worker | Active | CI And Developer Environment | — |
| [[VHS-REQ-675]] | Preview-Cache Health Read-Model | Active | CI And Developer Environment | — |
| [[VHS-REQ-672]] | Portable Preview-Cache Bundle | Active | Comparison Reports | — |
| [[VHS-REQ-673]] | Preview-Cache Exchange | Active | CI And Developer Environment | — |
| [[VHS-REQ-674]] | Preview-Cache Generation Fleet | Active | CI And Developer Environment | — |
| [[VHS-REQ-676]] | Independent SemVer Dev-Tools Version Line | Active | CI And Developer Environment | — |
| [[VHS-REQ-677]] | Runtime Dev-Tools Version Pinning For The MCP Server | Active | CI And Developer Environment | — |
| [[VHS-REQ-678]] | Marketplace Pre-Release Channel | Active | CI And Developer Environment | — |
| [[VHS-REQ-679]] | Runtime Dev-Tools Install Lifecycle | Active | CI And Developer Environment | — |
| [[VHS-REQ-680]] | Dev-Tools Status Command And Consumer Documentation | Active | CI And Developer Environment | — |
| [[VHS-REQ-691]] | Agent Operating Control-Plane Capability | Active | CI And Developer Environment | — |
| [[VHS-REQ-692]] | Repo-Truth Read-Model | Active | CI And Developer Environment | — |
| [[VHS-REQ-697]] | Agent Environment Consistency Gate | Active | CI And Developer Environment | — |
| [[VHS-REQ-693]] | Repo-Governance MCP Server | Active | CI And Developer Environment | — |
| [[VHS-REQ-694]] | Control-Plane Read-Model Publishing Workflow | Active | CI And Developer Environment | — |
| [[VHS-REQ-696]] | Governed Control-Plane Write Path | Active | CI And Developer Environment | — |
| [[VHS-REQ-695]] | Control-Plane Board-Sync Shadow Mode | Active | CI And Developer Environment | — |
| [[VHS-REQ-681]] | Governance Gate-Tooling Integrity | Active | CI And Developer Environment | — |
| [[VHS-REQ-683]] | Dev-Host And Build Tooling Integrity | Active | CI And Developer Environment | — |
| [[VHS-REQ-684]] | Public-Repo And CI Integration-Host Infrastructure | Active | CI And Developer Environment | — |
| [[VHS-REQ-685]] | Integration-Test Harness | Active | CI And Developer Environment | — |
| [[VHS-REQ-686]] | Vagrant Maintainer Lane Helpers | Active | CI And Developer Environment | — |
| [[VHS-REQ-687]] | Live-Session Runtime-Settings Diagnostics | Active | CI And Developer Environment | — |
| [[VHS-REQ-688]] | Developer-Environment Configuration | Active | CI And Developer Environment | — |
| [[VHS-REQ-689]] | MCP Stdio Entrypoint | Active | CI And Developer Environment | — |
| [[VHS-REQ-704]] | Authoritative Project Board Auto-Population | Active | CI And Developer Environment | — |
| [[VHS-REQ-705]] | Consumer Copilot Cloud-Agent MCP Enablement | Active | CI And Developer Environment | — |
| [[VHS-REQ-706]] | Host-Native Empty-Swap Comparison Feasibility Spike | Active | Review Workflow | — |
| [[VHS-REQ-698]] | Control-Plane Loop Drift Radar | Active | CI And Developer Environment | — |
| [[VHS-REQ-690]] | Self-Hosted Integration-Coverage Lane | Active | CI And Developer Environment | — |
| [[VHS-REQ-700]] | Maintainer Governance-Automation Helpers | Active | CI And Developer Environment | — |
| [[VHS-REQ-701]] | Traceability Gate Fail-Closed On Retired Classifications | Active | CI And Developer Environment | — |
| [[VHS-REQ-713]] | Real Windows Full-Matrix Runtime Validation Host | Active | CI And Developer Environment | — |

---

Generated from [docs/requirements/rtm.csv](https://github.com/svelderrainruiz/vi-history-suite/blob/develop/docs/requirements/rtm.csv) on `develop`. Edit the source in the repository, not this page.

