# Everna Platform

**The business system of [Everna](https://everna.lat/en), a solar and electrical engineering company in Costa Rica: engineering design, AutoCAD-ready plans, drone-to-3D and render, client portal and an AI operations layer, built end to end by one engineer.**

*Eternal energy.*

> A **case study**: the source code is private. This page covers what the system does, how it is built and how it is verified.
> Everna has three co-founding engineers; I designed and built the software.

---

## What it solves

Everna designs and installs photovoltaic and electrical systems for commercial, industrial and residential customers, and also offers PV and electrical design as a service. Sizing, tariff analysis, electrical design, drawings, pricing and client follow-up usually live in spreadsheets, CAD files and chat threads; this platform puts the whole operation behind one system:

- a **design engine** that turns demand and roof geometry into a sized system, a price, a client PDF, **AutoCAD-compatible DXF/PDF plan sets** and a calculation memo;
- a **drone and photogrammetry pipeline** that measures the site from photos and produces a **3D model and a professional render** of the project;
- a **public website**, an **internal management panel** and a **client portal** for monitoring;
- **operations automation**: marketing, sales, client messaging, supply and monitoring;
- an **AI operations layer**: agents for each area that operate and extend the system, with shared memory across platforms.

<p align="center"><img src="docs/everna-editor-equipos.webp" alt="Admin panel with the 3D equipment editor: the viewer zoomed in on inverters, batteries, disconnects and cable runs, with the selected equipment's position and requirements on the side." width="760"><br><sub>Admin panel · 3D equipment editor</sub></p>

## Numbers (counted from the repository)

| | |
|---|---|
| Code | ~175k lines of Python, TypeScript and SQL |
| Automated tests | 5,000+ test functions (engine, API, drone tooling) plus Playwright end-to-end |
| API | 24 routers, ~174 route handlers |
| Database | 36 tables, 101 migrations, row-level security with three roles |
| History | 1,400+ commits between May and November 2026 |

## Architecture

<p align="center"><img src="docs/architecture.svg" alt="Architecture: the public site and the platform call the FastAPI routers; the routers use Supabase and the quoting and design engine, which feeds PDF and DXF generation; the drone pipeline and the workers also write to Supabase." width="560"></p>

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
  subgraph Client
    W[Public site<br/>Next.js 16 · React 19]
    P[Platform<br/>/gestion · /socios · /panel]
  end
  subgraph API["API (FastAPI · Railway)"]
    R[Routers + auth]
    PDF[PDF / DXF generation]
    WK[Workers<br/>reminders · retention · inverter polling]
  end
  E[Quoting & design engine<br/>deterministic, staged]
  DB[(Supabase<br/>Postgres · RLS · Auth · Storage)]
  D[Drone pipeline<br/>WebODM · OpenCV · Blender]
  W --> R
  P --> R
  R --> DB
  R --> E
  E --> PDF
  D --> DB
  WK --> DB
```

</details>

| Layer | Stack |
|---|---|
| Web | Next.js 16 (App Router), React 19, TypeScript, Tailwind v4, react-three-fiber for 3D site views |
| API | Python 3.12, FastAPI, Pydantic v2, WeasyPrint, ezdxf, shapely |
| Data | Supabase (Postgres, Auth, private Storage with signed URLs), audited migrations |
| Delivery | Docker, Vercel (web), Railway (API, infrastructure as code), GitHub |
| Geoprocessing | WebODM, OpenCV, scipy, shapely, Blender (headless) |

## The engine

The core of the system is a **deterministic, staged calculation engine**: demand → sizing → conductors → conduit → losses → battery → tariff and billing → pricing → surplus. Every result is traceable and reproducible, so the numbers are auditable.

- Sizing follows **NEC and NFPA** and local tariff structures; yield uses **PVGIS** data.
- Outputs: client PDF, AutoCAD-compatible DXF/PDF plan sets, calculation memo and partner report.
- Verified by **golden cases** (frozen catalog and solar data), **Python/JavaScript parity tests** for the quick calculator and **monotonicity tests** (more load never produces a smaller system).

## Drone, 3D and render

Mission planning for a consumer drone, photo processing with WebODM, georeferencing, roof and neighbour extraction with OpenCV and shapely, mesh simplification and professional rendering with Blender, and publication of orthophoto, height map, 3D model and render into the design workflow.

## Engineering practices

- **Test-gated delivery:** changes reach `main` only through pull requests with a green `verify` run and code-owner review.
- **Tiered verification:** `verify` picks what to run (unit tests, Docker checks, Playwright, smoke tests) from the files that changed.
- **Security:** row-level security with three roles, private storage with short-lived signed URLs, secret scanning (gitleaks), least-privilege tokens, a pre-push hook that blocks direct pushes to `main`.
- **Data safety:** transactional migrations with a prior backup and a ledger; a disposable Postgres to test RLS.
- **Documentation as code:** a plan with status and hand-off per feature, and a checker that keeps docs consistent with the code.

## AI-native engineering capabilities

The AI layer operates the business as well as the code. The capabilities behind it:

- **Agents for each area:** quoting, electrical design, finance, marketing, sales and client contact, each with its own rules and tools; an orchestrator runs them in parallel isolated worktrees, one pull request per change, with written plans that carry status between sessions.
- **Shared memory and connectors:** context shared across the repository, the database and Drive through connectors (MCP), so every agent works from the same facts.
- **Context engineering:** versioned repository rules, a sourced domain knowledge base and a single source of truth for catalogs.
- **Skills and tool design:** packaged procedures for drone route planning, photogrammetry, quote reporting and data integration.
- **Guardrails:** permission rules, protected branches, secret scanning, least-privilege tokens and audit logs; a Slack-connected agent with identity-based access (full environment for the engineer, read-only for everyone else).
- **Verification of generated work:** golden cases, parity and monotonicity tests, end-to-end and visual regression; tests make the final call.
- **Architecture judgment:** no LLM in the calculation path. Deterministic, auditable logic where the numbers matter; agents where they add leverage.

---

[everna.lat](https://everna.lat/en) · [Andrey Quesada](https://github.com/andreyques41) · © Everna. All rights reserved. No source code is published in this repository.
