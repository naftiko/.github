## Overview

**Naftiko turns your existing data and APIs into declarative capabilities, served as MCP, Agent Skills and REST servers.**

You don't replace your APIs. You don't rip-and-rebuild for AI. You take stock of what already exists, organize it into capabilities, and make it usable by humans *and* machines across every domain in your business.

Our [**documentation hub**](https://shipyard.naftiko.io) is the developer front door: it explains the **Spec-Driven Integration (SDI)** approach, gets you started with zero installation, routes you into the right tutorial track depending on your use case.

## The Problem

- APIs are everywhere, but not always being used
- Specs exist, but no shared meaning
- MCP servers popping up in ad hoc ways
- Copilots and agents lack the context they need
- Agent Skills seem like the solution, without fully knowing why
- Leadership mandates AI, teams are absorbing the risk

## Our Solution

SDI is the methodology at the core of Naftiko. Every integration is a declarative specification first: authored once in YAML, validated by a deterministic linter, executed by a deterministic engine, and governed and orchestrated across the Fleet.

### Ikanos — The Declarative MCP Framework

<a href="https://github.com/naftiko/ikanos"><img src="https://naftiko.github.io/docs/images/logos/logo_ikanos_horizontal.png" alt="Ikanos" width="220"></a>

Declare your MCP server in YAML instead of coding it: the tools, resources, prompts and Agent Skills your agents see, and the data and APIs behind them, served as MCP and REST from the same file. Under the hood, its **Capability Engine** takes a **Capability Spec** as input and runs it as written. Open source, Apache 2.0. → [Repo](https://github.com/naftiko/ikanos) · [Docs](https://shipyard.naftiko.io/ikanos/latest/)

### Polychro — The Agentic Spec Linter

<a href="https://github.com/naftiko/polychro"><img src="https://naftiko.github.io/docs/images/logos/logo_polychro_horizontal.png" alt="Polychro" width="220"></a>

Lint specs inside your coding agent's loop, not only in CI: YAML, JSON, XML, Markdown and HTML in one fast, deterministic pass, in-process or over MCP. Embedded in Ikanos and Crafter, it is also the **Capability Linter** that checks every Capability Spec, for Spec-Driven Development or Integration. Open source, Apache 2.0. → [Repo](https://github.com/naftiko/polychro) · [Docs](https://shipyard.naftiko.io/polychro/latest/)

### Naftiko Fleet — The Agentic Capability Platform

<a href="https://shipyard.naftiko.io/fleet/latest/"><img src="https://naftiko.github.io/docs/images/logos/logo_naftiko_full_color.svg" alt="Naftiko Fleet" width="220"></a>

Spec-Driven Integration, end to end. Built on Ikanos and Polychro, the Fleet takes a capability from authoring to running and governing it at scale: **Crafter** to edit and lint capabilities in VS Code and AI IDEs, **Warden** to scaffold and catalog them in Backstage, and **Skipper** to deploy and operate them on Kubernetes. → [Docs](https://shipyard.naftiko.io/fleet/latest/)

## Three Tutorial Tracks

Our [**documentation hub**](https://shipyard.naftiko.io) organizes its tutorials around the four pains the Fleet exists to solve:

- **Track 1 — Context Engineering** — Design for MCP, then wire the APIs.
- **Track 2 — API Reusability** — Turn old API investment into new experiences.
- **Track 3 — API Orchestration** — Aggregating multiple source APIs in a domain-driven way.

Each track answers one of the four pains: **API sprawl**, **AI agents drifting / hallucinating / breaking contracts**, **context fragmentation for AI tasks**, and **integration boilerplate**.

## Why Naftiko

- **Maximize Existing Investments** — Your data and APIs are not technical debt, they are your strategic inventory.
- **Capabilities, Not Just Endpoints** — AI doesn't need endpoints, it needs capabilities that are spec-driven.
- **Governed AI Integration at Scale** — AI integration without governance does not scale and does not survive.
- **Meet Teams Where They Are** — Reusability shows up in the IDE; governance is seamless guidance.
- **Open by Default** — Ikanos and Polychro are Apache 2.0 in every edition. Signals is open data, versioned in Git.

Naftiko operates from Paris and Philadelphia.
