## Naftiko — Spec-Driven Integration for AI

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

Every integration starts as a declarative specification. You author it once in YAML, a linter validates it, a deterministic engine runs it, and policy governs it. The same spec exposes every protocol surface: MCP (tools and Agent Skills), REST and a Control port.

You only need **YAML**, **JSONPath**, **CEL** and **Mustache** to define capabilities. Java is only for extending the engine.

## Projects

| Project | What it is | License |
|---|---|---|
| [**Ikanos**](https://github.com/naftiko/ikanos) | Capability engine and workflow engine: runs a spec as a multi-protocol server | Apache 2.0 |
| [**Polychro**](https://github.com/naftiko/polychro) | Deterministic linter for AI-era specs (YAML, JSON, Markdown) | Apache 2.0 |
| [**Fleet**](https://github.com/naftiko/fleet) | Crafter (IDE), Warden (Backstage) and Skipper (Kubernetes), built on Ikanos and Polychro | Editions |

## What Ikanos does

One capability per agent job, declared in four YAML blocks: **`consumes`** the sources you own, **`aggregates`** them into reusable flows, **`exposes`** them over several protocols at once, and **`binds`** the secrets and settings they need.

| Feature | Description |
|---|---|
| Consume Anything You Own | **HTTP** APIs, **gRPC**, **GraphQL** and **Smithy** services, **SQL** databases over JDBC, and upstream **MCP servers** |
| Built-in Authentication | Bearer, API key, Basic, Digest and **OAuth 2.0** client to upstreams, plus mTLS; **OAuth 2.1** for exposed MCP servers |
| Multi-Protocol Servers | Serve one capability as **MCP** (tools, resources, prompts, Agent Skills, MCP Apps, Server Cards), **REST** and **Control**, over **HTTPS** with a `tls` block |
| Workflow Engine | Reusable flows with **conditions**, **choice** branches, **forEach** loops, **parallel** tracks and early exit; they pause to **ask the caller** for input over MCP or REST |
| Durable Execution | Long flows run as **MCP tasks** that push status changes, survive a restart and resume on another replica, with state in memory, H2 or **PostgreSQL** |
| Data Format Conversion | Protobuf, XML, YAML, CSV, TSV, PSV, Avro, HTML and Markdown → JSON, plus byte-faithful binary |
| Templating & Querying | **Mustache** templates, **JSONPath** and **CEL** expressions to map, filter, select and decide on the data an agent needs |
| Inline Scripting | Sandboxed **JavaScript**, **Python** or **Groovy** steps via GraalVM |
| OpenAPI Interoperability | Import Swagger 2.0 and OAS 3.0/3.1; export REST adapters as OpenAPI |
| Secure by Design | Secrets injected with `binds` from a file, a vault or the environment, never written in the YAML |
| Cloud-Native Operations | OpenTelemetry tracing, RED metrics, Prometheus scrape, health probes, a single Docker image |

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
