<div align="center">

# FleetCommand V2 — Managed Construction Equipment Marketplace

**Flutter mobile app and Spring Boot backend powering a managed heavy-equipment rental marketplace.**

<p>
  <img src="https://img.shields.io/badge/Domain-B2B_Construction_Tech-0f172a?style=for-the-badge" alt="Domain" />
  <img src="https://img.shields.io/badge/Status-V2_Scaffold_%C2%B7_Pilot_Readiness-16a34a?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Source-Private_Core-111827?style=for-the-badge" alt="Private Core" />
  <img src="https://img.shields.io/badge/Docs_%26_Releases-Public-2563eb?style=for-the-badge" alt="Public Docs" />
</p>

<sub>
  <a href="#overview">Overview</a> ·
  <a href="#metrics">Metrics &amp; Validation</a> ·
  <a href="#architecture">System Architecture</a> ·
  <a href="#runtime-flow">Runtime Flow</a> ·
  <a href="#lifecycle">Lifecycle</a> ·
  <a href="#subsystems">Subsystems</a> ·
  <a href="#roadmap">Roadmap &amp; Releases</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="#contact">Contact</a>
</sub>

</div>

---

> **Dual-Repository Security Notice:** This public repository is the official **product showcase, architecture documentation, changelog, roadmap, and issue-tracking hub** for `fleetcommand-platform`. To protect proprietary source code, credentials, and production security, the underlying implementation is maintained privately in `fleetcommand-platform-core`.

<a name="overview"></a>
## 1. Overview & Motivation

### The Problem
Construction contractors waste days sourcing reliable excavators, cranes, and earthmoving machines via opaque brokers, while equipment owners struggle with idle utilization, unverified renters, and informal billing.

### The Solution
**FleetCommand V2** is a managed construction-equipment rental marketplace (Flutter mobile client + Spring Boot backend) designed around disciplined regional rollout gates—validating verified machine supply and dispatch reliability in one industrial belt before expanding categories or IoT telemetry.

### Key Capabilities
- **Managed Marketplace Model**: Focused initially on a single high-frequency construction equipment category and regional industrial belt.
- **Cross-Platform Mobile + Enterprise API**: Flutter mobile client backed by a Spring Boot service architecture.
- **Gated Rollout Discipline**: Explicit pilot KPIs and go/pivot decision gates before scaling telemetry/IoT layers.

---

<a name="metrics"></a>
## 2. Verified Metrics & Validation

| Metric / Dimension | Observed Result | Scope & Notes |
|---|---|---|
| **Operating Model** | `Managed marketplace first` | Verified machine supply, SLAs, and regional dispatch before IoT expansion |
| **Architecture** | `Flutter + Spring Boot` | Cross-platform mobile app backed by transactional Java/Spring Boot API |
| **Launch Discipline** | `Go/Pivot gate template` | 10–20 verified machines in one category & city belt gating pilot expansion |

---

<a name="architecture"></a>
## 3. System Architecture

```mermaid
flowchart LR
  Mobile["Flutter Mobile App (Contractors & Fleet Owners)"] --> API["Spring Boot Marketplace API"]
  API --> DB["Relational Store + Dispatch Ledger"]
```

---

<a name="runtime-flow"></a>
## 4. End-to-End Runtime Flow

```mermaid
sequenceDiagram
  autonumber
  participant Contractor as Contractor (Flutter)
  participant API as Spring Boot API
  participant Ops as Managed Ops & Dispatch
  participant Owner as Verified Fleet Owner
  Contractor->>API: Request equipment (category, dates, site)
  API->>Ops: Match verified regional supply
  Ops->>Owner: Confirm availability & dispatch SLA
  Owner-->>Contractor: Deliver machine & track active rental
```

---

<a name="lifecycle"></a>
## 5. Operational State Lifecycle

```mermaid
stateDiagram-v2
  [*] --> Requested: Contractor Submits Job Spec
  Requested --> Matched: Verified Machine Assigned
  Matched --> Dispatched: Pre-Delivery Checklist Passed
  Dispatched --> ActiveRental: On-Site Hours Logged
  ActiveRental --> Settled: Return Inspection & Billing
```

---

<a name="subsystems"></a>
## 6. Subsystems & Technology Stack

### Core Subsystems

| Subsystem | Role | Technical Summary |
|---|---|---|
| **Mobile Marketplace App** | Flutter / Dart | Contractor booking, machine availability discovery, and fleet owner dispatch workflows. |
| **Core Marketplace API** | Spring Boot / PostgreSQL | Inventory state, rental contracts, verification records, and settlement ledger. |
| **Pilot Governance** | Gated Rollout Docs | Structured phase roadmap and go/pivot criteria protecting capital efficiency. |

### Technology Stack
`Flutter` `Dart` `Java` `Spring Boot` `PostgreSQL` `GitHub Actions`

---

<a name="roadmap"></a>
## 7. Roadmap & Recent Releases

### Milestone Matrix

| Milestone | Status | Summary |
|---|---|---|
| **V2 Architecture & CI Foundation** | `Completed` | Flutter + Spring Boot monorepo, contribution workflow, and backend test CI. |
| **Single-City Category Pilot** | `In Progress` | Onboarding 10–20 verified construction machines in the initial industrial belt. |

### Recent Release Notes

### Public Showcase Split (2026-12-09)
- Secured commercial marketplace code in private `fleetcommand-platform-core`; launched public roadmap and documentation portal.

### V2 Scaffold & Backend CI (2026-08-23)
- Scaffolded V2 Flutter + Spring Boot monorepo, contribution templates, and backend CI datasource configuration.

Full milestone history: [CHANGELOG.md](./CHANGELOG.md) · Tagged releases: [GitHub Releases](../../releases)

---

## 8. Governance, Security & Feedback

| Resource | Purpose | Link |
|---|---|---|
| **Changelog** | Chronological milestone & release log | [CHANGELOG.md](./CHANGELOG.md) |
| **Security Policy** | Private vulnerability disclosure (`harshpandhehome@gmail.com`) | [SECURITY.md](./SECURITY.md) |
| **Contributing** | Bug reports, feature requests, and docs PR workflow | [CONTRIBUTING.md](./CONTRIBUTING.md) |
| **License Notice** | Proprietary source protection & public docs terms | [LICENSE](./LICENSE) |
| **Issue Tracker** | Report bugs or request features cleanly | [Open an Issue](../../issues/new/choose) |

---

<a name="faq"></a>
## 9. Frequently Asked Questions

<details>
<summary><strong>Why did FleetCommand pivot to V2?</strong></summary>

V2 prioritizes managed marketplace supply reliability over premature software/IoT complexity.

</details>

<details>
<summary><strong>Where is the private repo?</strong></summary>

Core backend and mobile code live in `fleetcommand-platform-core`.

</details>

---

<a name="contact"></a>
## Contact & Links

<p align="center">
  <a href="https://harshpandhe.com"><img src="https://img.shields.io/badge/Portfolio-harshpandhe.com-0891b2?style=for-the-badge" alt="Portfolio" /></a>
  <a href="https://cal.com/harshpandhe"><img src="https://img.shields.io/badge/Book_a_15--min_chat-Cal.com-7c3aed?style=for-the-badge" alt="Book a call" /></a>
  <a href="https://www.linkedin.com/in/harshpandhe/"><img src="https://img.shields.io/badge/LinkedIn-Harsh_Pandhe-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://x.com/HarshPandhe"><img src="https://img.shields.io/badge/X-@HarshPandhe-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>
  <a href="https://dev.to/harshpandhe"><img src="https://img.shields.io/badge/Dev.to-harshpandhe-0A0A0A?style=for-the-badge&logo=devdotto&logoColor=white" alt="Dev.to" /></a>
  <a href="mailto:harshpandhehome@gmail.com"><img src="https://img.shields.io/badge/Email-harshpandhehome@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

- **Maintainer:** [Harsh Pandhe](https://github.com/harsh-pandhe) · Navi Mumbai, India
- **Email:** [harshpandhehome@gmail.com](mailto:harshpandhehome@gmail.com)
- **Portfolio:** [harshpandhe.com](https://harshpandhe.com)

