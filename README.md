<h1 align="center">Hi, I'm Carlos 👋</h1>

<p align="center">
  <b>AI Forward Deployment Engineer. I build production-grade AI systems — and 3 of my pull requests are merged into <a href="https://github.com/mastra-ai/mastra">Mastra</a> (30k★). Velora, a 62-tool MCP server (61 live) deployed on Google Cloud Run at somosvelora.com/api/mcp (auth required), with a free public 50-tool demo on fictional data at tools.somosvelora.com, is my proof of work — a portfolio project, no customers yet.</b>
</p>

<p align="center">
  <a href="https://cv.somosvelora.com"><img src="https://img.shields.io/badge/Portfolio-cv.somosvelora.com-22c55e?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
  <a href="mailto:gestiones@somosvelora.com"><img src="https://img.shields.io/badge/Contact-gestiones@somosvelora.com-2563eb?style=for-the-badge&logo=maildotru&logoColor=white" alt="Email" /></a>
</p>

---

### 🛠️ What I do

I build and ship software with Claude Code — **MCP tools, AI agents, integrations**, and the unglamorous bug-fixes that keep real products moving. Fast, scoped, and verified.

The way I work is the way I prove it: I send real fixes upstream to the open-source projects I use. Runtime-verified, minimal-diff, tied to a real issue. The list below is public and checkable.

If something on your stack is stuck, broken, or just sitting in the backlog — that's the work.

### 🔀 Recent open-source contributions

Real PRs to third-party projects — every link is live and verifiable.

> I scope and drive these fixes with Claude Code, then verify each at runtime — the method is the point.

**Merged ✅**

- [`mastra-ai/mastra#19604`](https://github.com/mastra-ai/mastra/pull/19604) — bound the stderr buffer in `mastra start` to prevent a `RangeError` *(TypeScript · 30k★ AI-agent framework)*
- [`mastra-ai/mastra#19610`](https://github.com/mastra-ai/mastra/pull/19610) — add a depth limit to `safeStringify` to prevent a `RangeError` *(TypeScript · 30k★ AI-agent framework)*
- [`mastra-ai/mastra#19675`](https://github.com/mastra-ai/mastra/pull/19675) — bound the stderr buffer in the `mastra` worker start path *(TypeScript · 30k★ AI-agent framework)*
- [`0xMassi/webclaw#59`](https://github.com/0xMassi/webclaw/pull/59) — accept numeric MCP params sent as strings *(Rust · web-extraction MCP server)*
- [`dgtlmoon/changedetection.io#4220`](https://github.com/dgtlmoon/changedetection.io/pull/4220) — extract `<title>` from pages with large `<head>` sections *(Python · 36k★ change-monitoring tool)*
- [`lukevella/rallly#2436`](https://github.com/lukevella/rallly/pull/2436) — allow changing timezone on polls with no votes yet *(Next.js)*
- [`relaticle/custom-fields#167`](https://github.com/relaticle/custom-fields/pull/167) — resolve dependent fields to fix a strict-mode crash *(Laravel/Filament)*
- [`orhun/halp#403`](https://github.com/orhun/halp/pull/403) — migrate HTTP client to `ureq` v3 so the crate builds from source again *(Rust)*
- [`tconbeer/textual-fastdatatable#153`](https://github.com/tconbeer/textual-fastdatatable/pull/153) — forward `render_markup` in the tooltip path to fix a JSON crash *(Python)*
- [`next-safe-action/next-safe-action#460`](https://github.com/next-safe-action/next-safe-action/pull/460) — document passing a safe action directly to the `form` action prop *(TypeScript · docs)*
- [`formkit/tempo#84`](https://github.com/formkit/tempo/pull/84) — handle locales with an existing Unicode extension (e.g. `ar-u-nu-arab`) *(date/i18n lib)*
- [`velobase/velobase-harness#31`](https://github.com/velobase/velobase-harness/pull/31) — stop baking `.env` secrets into Docker image layers *(security)*

**Open / in review 🔁**

- [`logchimp/logchimp#1789`](https://github.com/logchimp/logchimp/pull/1789) — enforce ownership in the comment destroy handler *(Node · auth fix)*
- [`terminalwire/ruby#25`](https://github.com/terminalwire/ruby/pull/25) — unknown command should exit 1 and write to stderr *(Ruby/Rails)*

> Full list: [PRs authored by `crossi-dev`](https://github.com/search?q=is%3Apr+author%3Acrossi-dev+archived%3Afalse&type=pullrequests).

### 🏢 Current work — Mapp

A multi-agent assistant for an auto-insurance brokerage.

### 🚀 Featured project — Velora

The proof I can ship the hard stuff. **[Velora](https://cv.somosvelora.com)** is an AI-native, multi-agent commerce platform deployed on Google Cloud Run as a portfolio project — no customers yet. A Supervisor coordinates specialized agents (sales, payments, invoicing, shipping) over the open **A2A (Agent-to-Agent)** protocol.

- **Commerce end-to-end in chat** — product → sale → payment link → receipt → invoice → shipment
- **A multi-agent system** — each agent carries its own Ed25519 cryptographic identity over a shared A2A bus
- **An MCP server** — exposes operations (sales, payments, fiscal, logistics) to any MCP client, with per-tenant auth
- **Integrations** — MercadoPago payments via the official MercadoPago SDK, ARCA/AFIP e-invoicing over the official WSAA/WSFE web services, and Meta WhatsApp Cloud API, wired into the deployed server; Andreani logistics integrated in sandbox
- **Production-grade hardening** — hexagonal architecture, multi-tenant isolation, idempotent money operations, audit logging

Public companions: **[velora-mcp](https://github.com/crossi-dev/velora-mcp)** (the MCP server) · **[velora-track3](https://github.com/crossi-dev/velora-track3)** (A2A interoperability layer, Google AI Agents Challenge) · **[latam-tools](https://github.com/crossi-dev/latam-tools)** (Argentina CUIT validation + AFIP QR, pure MCP tools).

> **Built with** Claude Code · **Powered by** Google Cloud + Vertex AI (Gemini) and Claude (Anthropic): the Supervisor answers with Claude Haiku first and falls back to Gemini; every other agent runs on Gemini.

### 🔎 Also shipped — a document-extraction engine (client work)

PDFs in, structured and validated JSON out — or an explicit refusal. There is no third option.

- **Deterministic guardrails plus a two-reader cross-check** — two independent model reads compared field by field to surface disagreement (an optional arbiter model breaks ties), plus a strict schema, shape validation on every response, and fail-closed behaviour when a document doesn't conform. The cross-check finds the doubt; the deterministic checks decide what ships: if certainty isn't near-total, the document is held for human review with every reason attached, not just the first.
- **An evaluation harness that scores accuracy, cost and latency together** across hand-verified documents. Two things it found: cutting 55% of the prompt cost 0.3 points of accuracy, and the scorer itself was dropping fully-failed documents from the sample instead of counting them as zero — a metric that only measures what the system produced cannot see what it omitted.
- **Node.js / TypeScript + Express on Google Cloud Run**, scale-to-zero.

Client work, so the code and the documents stay private.

### 🔐 Also built — nanoclaw (security-focused Teams agent for Outlook)

**nanoclaw** is a Microsoft Teams agent that gives employees a natural-language interface over their Outlook inbox and calendar. Mention `@nanoclaw` in a chat and it reads mail, reads the calendar, drafts emails, and creates events — always asking for explicit confirmation before any write.

- **Brain:** Claude via a tool-use loop; official Microsoft 365 Agents / Teams SDK; the `olk` Outlook CLI for mail and calendar access
- **Security engineering:** fail-closed allow-list, a write-confirmation gate on every send/create, an untrusted-data envelope around all tool results, a SHA-256-pinned binary, and secrets in GCP Secret Manager
- **Hosting:** Google Cloud Run with encrypted token persistence

Public repo: **[nanoclaw](https://github.com/crossi-dev/nanoclaw)**.

> Status: built, code public — an architecture and security piece; not yet deployed to a live Teams tenant.

> **Built with** Claude Code · **Powered by** Claude (Anthropic) + Google Cloud.

---

<p align="center"><i>Need something shipped? <a href="mailto:gestiones@somosvelora.com">gestiones@somosvelora.com</a> · <a href="https://cv.somosvelora.com">cv.somosvelora.com</a></i></p>
