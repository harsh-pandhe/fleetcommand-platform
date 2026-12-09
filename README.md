<div align="center">

# FleetCommand V2 — Managed Construction Equipment Marketplace

**Flutter mobile app and Spring Boot backend powering a managed heavy-equipment rental marketplace.**

<p>
  <img src="https://img.shields.io/badge/Status-V2_Scaffold_%C2%B7_Pilot_Readiness-16a34a?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Source-Private_Core-111827?style=for-the-badge" alt="Private Core" />
  <img src="https://img.shields.io/badge/Docs_%26_Releases-Public-2563eb?style=for-the-badge" alt="Public Docs" />
</p>

</div>

---

> **Repository Notice:** This public repository is the official **documentation, release-notes, roadmap, and issue-tracking hub** for `fleetcommand-platform`. To protect intellectual property, credentials, and production security, the underlying source code is maintained privately in `fleetcommand-platform-core`.

## Overview

FleetCommand V2: managed marketplace for construction equipment rental built with Flutter mobile and Spring Boot backend. Public architecture docs, roadmap & updates.

## Key Capabilities

- **Managed Marketplace Model**: Focused initially on a single high-frequency construction equipment category and regional industrial belt.
- **Cross-Platform Mobile + Enterprise API**: Flutter mobile client backed by a Spring Boot service architecture.
- **Gated Rollout Discipline**: Explicit pilot KPIs and go/pivot decision gates before scaling telemetry/IoT layers.

## High-Level Architecture

```mermaid
flowchart LR
  Mobile["Flutter Mobile App (Contractors & Fleet Owners)"] --> API["Spring Boot Marketplace API"]
  API --> DB["Relational Store + Dispatch Ledger"]
```

## Technology Stack

| Component / Technology |
|---|
| `Flutter` |
| `Dart` |
| `Java` |
| `Spring Boot` |
| `PostgreSQL` |
| `GitHub Actions` |

## Latest Updates

### V2 Scaffold & Backend CI (2026-08-23)
- Scaffolded V2 Flutter + Spring Boot monorepo, contribution templates, and backend CI datasource configuration.

See [CHANGELOG.md](./CHANGELOG.md) for the full milestone history and [Releases](../../releases) for tagged announcements.

## Documentation & Governance

- [Changelog & Release History](./CHANGELOG.md)
- [Security & Vulnerability Disclosure](./SECURITY.md)
- [Contributing & Issue Guidelines](./CONTRIBUTING.md)
- [Open an Issue or Feature Request](../../issues/new/choose)

## Contact

- **Author:** Harsh Pandhe
- **Portfolio:** [harshpandhe.com](https://harshpandhe.com)
- **LinkedIn:** [linkedin.com/in/harshpandhe](https://www.linkedin.com/in/harshpandhe/)
- **Email:** [harshpandhehome@gmail.com](mailto:harshpandhehome@gmail.com)
