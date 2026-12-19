## Overview

**Naftiko turns the data and APIs you already own into declarative capabilities, served as MCP tools, Agent Skills and REST APIs from a single YAML spec.**

You don't replace your APIs, and you don't rip and rebuild for AI. You take stock of what already exists, whether REST, gRPC, GraphQL, Smithy services, SQL databases or MCP servers. You organize it into capabilities and make it usable by humans *and* agents across every domain of your business.

👉 Start at **[Shipyard](https://shipyard.naftiko.io)**, our documentation hub, or try it with zero install in the **[Playground](https://shipyard.naftiko.io/playground)**.

## The problem

- APIs are everywhere, but underused
- Specs exist, but carry no shared meaning
- MCP servers pop up ad hoc
- Copilots and agents lack the context they need
- Agent Skills look like the answer, without anyone knowing quite why
- Leadership mandates AI while teams absorb the risk

## Our approach: Spec-Driven Integration (SDI)

Every integration starts as a declarative specification. You author it once in YAML, a deterministic linter validates it, a deterministic engine runs it, and the Fleet governs and orchestrates it at scale. You only need **YAML**, **JSONPath**, **CEL** and **Mustache** to define capabilities; Java is only for extending the engine.

### Ikanos — The Declarative MCP Framework

<a href="https://github.com/naftiko/ikanos"><img src="https://naftiko.github.io/docs/images/logos/logo_ikanos_horizontal.png" alt="Ikanos" width="220"></a>

Declare your MCP server in YAML instead of coding it: the tools, resources, prompts and Agent Skills your agents see, and the data and APIs behind them, served as MCP and REST from the same file. Under the hood, its **Capability Engine** takes a **Capability Spec** as input and runs it as written. Open source, Apache 2.0. → [Repo](https://github.com/naftiko/ikanos) · [Docs](https://shipyard.naftiko.io/ikanos/latest/)

### Polychro — The Agentic Spec Linter

<a href="https://github.com/naftiko/polychro"><img src="https://naftiko.github.io/docs/images/logos/logo_polychro_horizontal.png" alt="Polychro" width="220"></a>

Lint specs inside your coding agent's loop, not only in CI: YAML, JSON, XML, Markdown and HTML in one fast, deterministic pass, in-process or over MCP. Embedded in Ikanos and Crafter, it is also the **Capability Linter** that checks every Capability Spec, for Spec-Driven Development or Integration. Open source, Apache 2.0. → [Repo](https://github.com/naftiko/polychro) · [Docs](https://shipyard.naftiko.io/polychro/latest/)

### Naftiko Fleet — The Agentic Capability Platform

<a href="https://shipyard.naftiko.io/fleet/latest/"><img src="https://naftiko.github.io/docs/images/logos/logo_naftiko_full_color.svg" alt="Naftiko Fleet" width="220"></a>

Spec-Driven Integration, end to end. Built on Ikanos and Polychro, the Fleet takes a capability from authoring to running and governing it at scale: **Crafter** to edit and lint capabilities in VS Code and AI IDEs, **Warden** to scaffold and catalog them in Backstage, and **Skipper** to deploy and operate them on Kubernetes. → [Docs](https://shipyard.naftiko.io/fleet/latest/)

## Four tutorial tracks

- **Track 1 — Context Engineering:** design for MCP first, then wire the APIs.
- **Track 2 — API Reusability:** turn past API investment into new experiences.
- **Track 3 — API Orchestration:** aggregate several source APIs in a domain-driven way.
- **Track 4 — Platform Operations:** linting in CI, observability and multi-environment binds.

## Why Naftiko

- **Maximize existing investments.** Your data and APIs are not technical debt; they are your strategic inventory.
- **Capabilities, not just endpoints.** AI doesn't need endpoints; it needs spec-driven capabilities.
- **Governed AI integration at scale.** AI integration without governance neither scales nor lasts.
- **Meet teams where they are.** Reuse shows up in the IDE, and governance arrives as guidance.
- **Open by default.** Ikanos and Polychro are Apache 2.0 in every edition.

Naftiko operates from Paris and Philadelphia.
