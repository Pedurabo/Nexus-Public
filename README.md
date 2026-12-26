# PROJECT NEXUS

**A Ugandan-built, local-first personal computing, intelligence and software delivery platform.**

> Powered by Windows. Operated through NEXUS. Controlled by its administrator.

[![Status: Active development](https://img.shields.io/badge/Status-Active%20development-2563eb)](ROADMAP.md)
[![Scope: Public showcase](https://img.shields.io/badge/Scope-Public%20showcase-475569)](VISIONBOARD.md)

Project NEXUS is an independent software engineering initiative led by [Pedurabo](https://github.com/Pedurabo). It combines native computing, connected experiences, research, conversational intelligence and software engineering tools into a progressively integrated platform.

Our ambition is to build exceptional software in Uganda, address local needs first, and develop technology with global potential.

**Development snapshot: December 2026.** NEXUS is actively being developed and tested; it is not yet a generally available or production-certified product.

## Explore the project

| Document | What you will find |
| --- | --- |
| [Vision board](VISIONBOARD.md) | Product direction, principles and high-level architecture |
| [Roadmap](ROADMAP.md) | Current development milestones and future acceptance gates |
| [Engineering highlights](DEVELOPMENT-HIGHLIGHTS.md) | Recorded achievements, technology choices and evidence boundaries |

## What we are developing

| Area | Current progress |
| --- | --- |
| **NEXUS Core** | Local service orchestration, explicit access boundaries, health reporting and structured integration |
| **Desktop & web experience** | Responsive Command Centre and engineering workbench foundations |
| **Native computing** | Development-stage CPU and NVIDIA CUDA workloads tested on physical hardware, with resource-aware scheduling |
| **Runtime reliability** | Persistent scheduling, controlled cancellation and selected recovery scenarios tested |
| **JARVIS intelligence** | Local conversation and geographic/service discovery foundations; broader model integration and feature parity in development |
| **Android experience** | Kotlin and Jetpack Compose client; scoped authenticated connectivity tested on a physical phone |
| **Research & knowledge** | Discovery, retrieval, content indexing and knowledge-building foundations |
| **Engineering delivery** | Dependency-aware planning, incremental local validation and traceable release workflows |

## The NEXUS experience

```mermaid
flowchart TB
    U["User-controlled computing experience"]
    U --> W["Windows / web workspace"]
    U --> M["Android experience"]
    W --> C["NEXUS Core"]
    M --> C
    C --> J["JARVIS intelligence"]
    C --> R["Research & knowledge"]
    C --> H["Hardware-aware computing"]
    C --> O["Application health & reliability"]
    E["Engineering & release platform"] --- C
    C -.-> S["Independent software products"]
```

This is a conceptual overview of implemented workstreams and intended product direction, rather than a production deployment diagram.

## Engineering in practice

Development uses existing Windows and Android reference hardware, combining appropriate technologies across the desktop, mobile and application layers.

- **Languages and platforms:** JavaScript/Node.js, C#, Kotlin, native Windows APIs, NVIDIA CUDA and PowerShell.
- **Engineering approach:** incremental milestones, explicit acceptance criteria, targeted regression tests, rollback and evidence-backed progress.
- **Product principles:** local-first operation, responsible resource use, administrator control, data minimization and independent product ownership.

Selected internal development records include 527 cumulative component checks at a native engineering checkpoint, three scheduled physical native workload scenarios, and 59 mobile acceptance checks. These are historical, scoped records maintained by the project, not independent certification or a single system-wide test count. See [engineering highlights](DEVELOPMENT-HIGHLIGHTS.md) for context.

## Commercial ecosystem

The longer-term plan is to use NEXUS as an engineering and management foundation for independently developed products.

| Candidate | Direction |
| --- | --- |
| AgriSmart | Offline-first farm and livestock management |
| JARVIS | Practical conversational intelligence and local service discovery |
| ContractLens | Document analysis and workflow support |
| NEXUS Software Store | Planned catalogue and distribution channel |

These are product candidates and plans, not promises of availability, market traction or release dates. Each product must complete its own acceptance and customer validation.

## Public showcase

This repository contains public-facing project documentation only. The implementation repository, proprietary code, detailed internal architecture, credentials, operational logs, personal data and private infrastructure remain separate. Public demonstration media may be added after review.

The showcase will evolve as new milestones are accepted. No open-source licence for the underlying proprietary implementation is granted by this repository.

**Built in Uganda. Designed for the world.**
