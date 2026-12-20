## Overview

Naftiko helps engineering teams take AI agents from pilot to production by composing the APIs and data they already use into declarative capabilities built around agent jobs, instead of exposing every endpoint as a tool. Each capability is one YAML spec that developers maintain, security reviews and operations run, served as MCP, Agent Skills or REST behind your existing gateway. Start at [Shipyard](https://shipyard.naftiko.io), our documentation hub, or try it with zero install in the [Playground](https://shipyard.naftiko.io/playground).

## The problem

Agent pilots stall before production: nobody can say which systems an agent can reach, under whose identity, and who approved it.

- Hand-built glue: most systems have no vendor MCP server, so each use case needs another wrapper.
- Wrong size: mirrored APIs and vendor MCP servers give agents dozens of generic tools when a task needs five, so agents retry and burn tokens.
- Not deterministic: the agent works out which calls to make on every run, so results are hard to test, audit or trust.
- Sprawl: teams ship overlapping MCP servers the platform team never reviewed.

## Our approach

We follow Spec-Driven Integration: every integration starts as a declarative specification. You author it once in YAML, a deterministic linter validates it, a deterministic engine runs it, and the Fleet governs and orchestrates it at scale. You only need YAML, JSONPath, CEL and Mustache to define capabilities; Java is only for extending the engine.

- Your data and APIs are not technical debt; they are your strategic inventory.
- AI doesn't need endpoints; it needs spec-driven capabilities.
- AI integration without governance neither scales nor lasts.
- Reuse shows up in the IDE, and governance arrives as guidance.
- Ikanos and Polychro are Apache 2.0 in every edition.

## Our products

<a href="https://github.com/naftiko/ikanos"><img src="https://naftiko.github.io/docs/images/logos/logo_ikanos_horizontal.png" alt="Ikanos" width="140"></a>

Ikanos is the declarative MCP framework. Declare your MCP server in YAML instead of coding it: the tools, resources, prompts and Agent Skills your agents see, and the data and APIs behind them, served as MCP and REST from the same file. Under the hood, its Capability Engine takes a Capability Spec as input and runs it as written. Open source, Apache 2.0. → [Repo](https://github.com/naftiko/ikanos) · [Docs](https://shipyard.naftiko.io/ikanos/latest/)

---

<a href="https://github.com/naftiko/polychro"><img src="https://naftiko.github.io/docs/images/logos/logo_polychro_horizontal.png" alt="Polychro" width="140"></a>

Polychro is the agentic spec linter. Lint specs inside your coding agent's loop, not only in CI: YAML, JSON, XML, Markdown and HTML in one fast, deterministic pass, in-process or over MCP. Embedded in Ikanos and Crafter, it is also the Capability Linter that checks every Capability Spec, for Spec-Driven Development or Integration. Open source, Apache 2.0. → [Repo](https://github.com/naftiko/polychro) · [Docs](https://shipyard.naftiko.io/polychro/latest/)

---

<a href="https://shipyard.naftiko.io/fleet/latest/"><img src="https://naftiko.github.io/docs/images/logos/logo_naftiko_full_color.svg" alt="Naftiko Fleet" width="116"></a>

Naftiko Fleet is the agentic capability platform, for Spec-Driven Integration end to end. Built on Ikanos and Polychro, it takes a capability from authoring to running and governing it at scale: Crafter to edit and lint capabilities in VS Code and AI IDEs, Warden to scaffold and catalog them in Backstage, and Skipper to deploy and operate them on Kubernetes. Closed source, commercial. → [Repo](https://github.com/naftiko/fleet) · [Docs](https://shipyard.naftiko.io/fleet/latest/)
