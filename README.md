<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="José Miguel Gómez — Senior Software Engineer · AI Engineer · Running an autonomous software factory" src="assets/banner-light.svg" width="100%">
</picture>

# Hi, I'm José Miguel Gómez

Senior Software Engineer and AI Engineer based in Lima, Peru. I build AI systems (agents, LLM pipelines, and the evaluation and guardrails around them) and take them to production, in whatever language the problem needs.

- 6+ years building backend systems, including a platform with 500K+ users and 30M+ daily transactions.
- Designed an LLM automation pipeline that cut incident triage time by 92%, from 20 minutes to under 90 seconds.
- Currently pursuing an MS in Applied AI at Golden Gate University.

**On this profile:** [AI agents and MCP servers](#ai-agents-and-mcp-servers) I build, my [autonomous software factory](#autonomous-software-factory) and what it delivered, and my own [games](#games). Private systems with live demos are on my portfolio: [josemiguelgomez.dev](https://josemiguelgomez.dev/en/).

## AI agents and MCP servers

| Project | What it is |
|---|---|
| [bolete-operations-agent](https://github.com/Trysac/bolete-operations-agent) | Operations agent: cross-checks WhatsApp chats against the stock sheet and shows at most 3 contradictions, each citing its chat line and sheet row; every action needs human approval. [Live demo](https://bolete-operations-agent.lovable.app) with fictional data. Built solo for #Hackathon30X. |
| [u218-mcp-aggregator-gateway](https://github.com/Trysac/u218-mcp-aggregator-gateway) | MCP gateway that aggregates several upstream MCP servers under namespaced tool names, with per-client allow and deny rules |
| [u021-mcp-server-template](https://github.com/Trysac/u021-mcp-server-template) | Hardened TypeScript MCP server template: zod tool schemas, Streamable HTTP with Origin checks, bearer tokens and rate limits |
| [u219-mcp-git-readonly](https://github.com/Trysac/u219-mcp-git-readonly) | Read-only MCP server for a git repository: log, diff and blame |
| [u023-mcp-schema-lint](https://github.com/Trysac/u023-mcp-schema-lint) | Linter for MCP tool definitions: 2025-11-25 tool name rules, input schemas, description quality and token budgets |
| [u118-mcp-client-cli](https://github.com/Trysac/u118-mcp-client-cli) | Command-line client to inspect and smoke-test MCP servers over stdio or Streamable HTTP |

The MCP servers were built by my factory; Bolete was built by me with AI coding agents.

## Autonomous Software Factory

My main project. An autonomous factory that designs, builds, tests, audits and documents production-grade software overnight, while a human approves what gets built and reviews every pull request.

The models write and correct the code; a deterministic pipeline decides what is accepted, under a hard budget, with every token and dollar recorded.

<!-- fabrica:kpis:start -->
Figures as of 2026-12-19, read from GitHub and the factory's ledger (the same numbers as the [live page](https://trysac.github.io/autonomous-software-factory/)):

- **547 projects** delivered by the factory, 495 of them public on GitHub under the [`autonomous-software-factory`](https://github.com/Trysac?tab=repositories&q=topic%3Aautonomous-software-factory) topic.
- **84% delivered with no human fix** (722 of 860 work items: projects, relaunches and modules). Every hand fix is recorded as an intervention (143 so far) and excluded from that rate.
<!-- fabrica:kpis:end -->

The 495 are 419 utilities and 76 agent-skill packs; the other 24 skill packs on this profile are not counted. The remaining 52 projects are private SaaS systems: for them, delivered means that their server modules passed the gates, not that a finished product is in operation.

- **Model-agnostic:** the same pipeline and gates run on Anthropic, Google Gemini, Vertex AI, DeepSeek and Huawei Cloud, measured side by side. API cost starts at USD 0.12 per project.
- **Production quality gates on every project:** lint, types, tests with at least 80% coverage, documentation standard, secret scan, dependency audit, an independent specification audit, and CI on Linux and Windows.
- **A team of roles, not one prompt:** analyst, architect, generator, fixer, auditor, docs writer, security engineer and visual QA, plus deterministic planning, gates and publishing.

**See how it works and the measured results:** [live page](https://trysac.github.io/autonomous-software-factory/) · [showcase repo](https://github.com/Trysac/autonomous-software-factory)

The factory itself (source code, prompts, rules and operating data) is private. What you see here is what it has built.

## Bigger systems built by the factory

Where one generation is not enough, the factory's architect splits the work into modules with frozen interfaces and builds them in dependency order.

| Project | What it is |
|---|---|
| [u401-lsm-kv-engine](https://github.com/Trysac/u401-lsm-kv-engine) | LSM-tree key-value storage engine |
| [u402-linearizability-checker](https://github.com/Trysac/u402-linearizability-checker) | Checker for linearizability of concurrent histories |
| [u403-wasm-interpreter](https://github.com/Trysac/u403-wasm-interpreter) | WebAssembly interpreter |
| [u404-cdcl-sat-solver](https://github.com/Trysac/u404-cdcl-sat-solver) | CDCL SAT solver |
| [u405-crdt-json](https://github.com/Trysac/u405-crdt-json) | CRDT for collaborative JSON documents |
| [u406-linear-regex](https://github.com/Trysac/u406-linear-regex) | Linear-time regular expression engine |
| [u407-formula-engine](https://github.com/Trysac/u407-formula-engine) | Spreadsheet formula engine |
| [u408-datalog-engine](https://github.com/Trysac/u408-datalog-engine) | Datalog engine |
| [u409-columnar-sql-engine](https://github.com/Trysac/u409-columnar-sql-engine) | Columnar SQL engine |
| [u410-git-objects](https://github.com/Trysac/u410-git-objects) | Git object store |

**Unreal Engine agent toolsets** for the Unreal Engine 5.8 MCP server, delivered with no human fix: [asset intake](https://github.com/Trysac/u801-ue-asset-intake-toolset), [captures](https://github.com/Trysac/u802-ue-capture-toolset), [render profiles](https://github.com/Trysac/u803-ue-render-profiles-toolset) and [performance probes](https://github.com/Trysac/u804-ue-perf-probe-toolset).

**All delivered projects:** [browse the catalog](https://github.com/Trysac?tab=repositories&q=topic%3Aautonomous-software-factory)

## Games

Games of my own, outside the factory. More on [itch.io](https://trysac.itch.io/).

| Project | What it is |
|---|---|
| [HIT YOUR MARK](https://trysac.itch.io/hit-your-mark) | 2026 Epic AI MegaJam entry: a 1930s stunt double who edits his own takes into one film. Unreal Engine 5.8, built solo with AI agents. |
| [g001-alba-secret-history](https://github.com/Trysac/g001-alba-secret-history) | First-person horror game (Unity 6) |
| [g002-embervale](https://github.com/Trysac/g002-embervale) | 3D turn-based RPG (Unity 6) |
| [g007-qapaq-inqa](https://github.com/Trysac/g007-qapaq-inqa) | 2D pixel-art platformer about the Inca (Unity 6) |
| [g006-plunder-isles](https://github.com/Trysac/g006-plunder-isles) | 2D pirate platformer (Godot 4.7) |
| [g018-enigma-cipher](https://github.com/Trysac/g018-enigma-cipher) | Interactive Enigma rotor cipher simulator (Unity 6) |

The GitHub repositories are playable in the browser from their pages. **All games:** [<!-- fabrica:games -->18<!-- /fabrica:games --> on GitHub](https://github.com/Trysac?tab=repositories&q=topic%3Agame) · [itch.io](https://trysac.itch.io/)

## Tech I work with

- **Languages:** language-agnostic by design: the factory's <!-- fabrica:shorts -->495<!-- /fabrica:shorts --> open-source projects span at least <!-- fabrica:languages -->13<!-- /fabrica:languages --> languages: <!-- fabrica:language-list -->Python, TypeScript, Go, C#, Java, Rust, C++, Kotlin, PHP, Ruby, Elixir, Scala and Dart<!-- /fabrica:language-list -->.
- **AI and agents:** Anthropic, Gemini and Vertex AI, DeepSeek, OpenAI, LangGraph, CrewAI, RAG, tool calling, structured outputs, evals, MCP
- **Backend and architecture:** Spring Boot, FastAPI, Node.js, microservices, Hexagonal Architecture, DDD, CQRS
- **Data and cloud:** PostgreSQL, pgvector, Redis, AWS, Google Cloud, Azure, Docker, Kubernetes, GitHub Actions
- **AI-assisted development:** Claude Code, Cursor, GitHub Copilot

## Get in touch

[Portfolio](https://josemiguelgomez.dev/en/) · [LinkedIn](https://www.linkedin.com/in/jose-miguel-gomez-architect/) · [itch.io](https://trysac.itch.io/)

[contacto@josemiguelgomez.dev](mailto:contacto@josemiguelgomez.dev)

Open to remote roles and B2B contracts.
