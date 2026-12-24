# Carlos Rossi

I build AI products end to end: the agents, the web app, the integrations and the production server. AI engineer and full stack developer in Mendoza, Argentina, working remotely.

I work with small scopes and strict checks. Agents prepare the work, and a person approves the steps where a mistake is expensive.

[Portfolio](https://cv.somosvelora.com) · [gestiones@somosvelora.com](mailto:gestiones@somosvelora.com)

## Main projects

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/size-dark.svg">
  <img src="assets/size-light.svg" width="480" alt="Lines of code. Velora: 249,499. Mapp AI Autos: 289,385. Document readers: 13,215. Each bar splits app code from tests; the table below has the figures.">
</picture>

### [Velora](https://somosvelora.com): a shop run by AI agents

An end-to-end commerce platform for small shops in Argentina. One conversation goes from the catalog to the sale, the payment link, the electronic invoice and the shipment. I am its sole founder and developer, and it is in production.

- A supervisor and eight specialist agents talk over the A2A protocol, each with its own signed identity.
- An MCP server with 61 live tools lets Claude, ChatGPT or Gemini run the same operations.
- It connects to MercadoPago, ARCA electronic invoicing and WhatsApp. Shipping with Andreani runs in simulated mode.
- Next.js, React, TypeScript, PostgreSQL, Google ADK, Vertex AI, Claude and Cloud Run.

Try it without an account: [tools.somosvelora.com](https://tools.somosvelora.com) serves 50 of its tools on sample data.
Public code: [velora-track3](https://github.com/crossi-dev/velora-track3) (the multi-agent system, June 2026 snapshot), [velora-mcp-demo](https://github.com/crossi-dev/velora-mcp-demo) (the demo server) and [velora-mcp](https://github.com/crossi-dev/velora-mcp) (docs for the production server).

### Mapp AI Autos: an AI product for car insurance

Built at Insursoft and in production. The code is private.

- It covers the everyday work of a car insurance brokerage: quotes, policies, renewals, collections and claims.
- I build it end to end: product, interface, server, AI features, tests and deployment.
- TypeScript, Node.js, React, SQL, Claude API and Google Cloud.

### Document readers: from PDF to structured data

Built at Insursoft, where I am the main developer, and in production. The code is private.

- They turn PDF documents into structured data that other systems can use, so nobody has to retype them.
- I build the reading, the validation, the tests and the deployment.
- TypeScript, Node.js, PostgreSQL, Docker and Claude API.

### [Planet Escaper](https://planet-escaper.netlify.app): a turn-based RPG for the browser

In development, and [already playable](https://planet-escaper.netlify.app) on a phone or a computer, in Spanish. Four half-machine heroes climb a tower of five levels to catch the last ship.

- Dice, critical hits, hidden weak spots, robots that merge from one level to the next, and a final boss.
- Plain JavaScript and canvas, with no game engine. The pixel art is drawn by code and the music is original.
- Simulated battles tune the difficulty of each level. About 23,000 lines, 17,000 of them tests.

## The work behind it

Counted in my own repositories, up to December 22, 2026.

| | Velora | Mapp AI Autos | Document readers |
|---|---:|---:|---:|
| Lines of app code | 173,836 | 62,046 | 6,648 |
| Lines of tests | 75,663 | 227,339 | 6,567 |
| Test files | 423 | 850 | 58 |
| Merged pull requests | 91 | 161 | 26 |
| Since | March | September | July |

Lines leave out blanks, comments, generated files, dependencies, data and documents. The readers are a team project, and I wrote about 60% of their lines.

## Open source

16 pull requests merged into other people's projects. Three are in [Mastra](https://github.com/mastra-ai/mastra), the TypeScript agent framework, and stop crashes in its CLI and storage layer: [#19604](https://github.com/mastra-ai/mastra/pull/19604), [#19610](https://github.com/mastra-ai/mastra/pull/19610) and [#19675](https://github.com/mastra-ai/mastra/pull/19675).

<details>
<summary>The other 13</summary>

| Project | Change |
|---|---|
| [changedetection.io #4220](https://github.com/dgtlmoon/changedetection.io/pull/4220) | Read the page title when the `<head>` is large |
| [Rallly #2436](https://github.com/lukevella/rallly/pull/2436) | Allow changing the time zone of a poll with no votes |
| [Inbox Zero #2841](https://github.com/elie222/inbox-zero/pull/2841) | Accessible name for the demo video button |
| [FastMCP #295](https://github.com/punkpeye/fastmcp/pull/295) | Support version 6 of `jose` |
| [velobase-harness #31](https://github.com/velobase/velobase-harness/pull/31) | Stop copying `.env` secrets into Docker images |
| [webclaw #59](https://github.com/0xMassi/webclaw/pull/59) | Accept numeric MCP parameters sent as text |
| [Tempo #84](https://github.com/formkit/tempo/pull/84) | Handle locales that already carry a Unicode extension |
| [next-safe-action #460](https://github.com/next-safe-action/next-safe-action/pull/460) | Document passing an action straight to a form |
| [halp #403](https://github.com/orhun/halp/pull/403) | Move to `ureq` 3 so it builds from source again |
| [textual-fastdatatable #153](https://github.com/tconbeer/textual-fastdatatable/pull/153) | Fix a crash when a tooltip shows JSON |
| [custom-fields #167](https://github.com/relaticle/custom-fields/pull/167) | Fix a strict-mode crash in dependent fields |
| [relaticle #352](https://github.com/relaticle/relaticle/pull/352) | Remove a placeholder title that could never show |
| [3-Common SDK #98](https://github.com/3-Common/sdk/pull/98) | Stop sending a content type on requests with no body (Node SDK) |

</details>

## Other projects

- [velora-mcp-demo](https://github.com/crossi-dev/velora-mcp-demo): a public MCP server with 50 of Velora's tools on sample data. Connect it from Claude, ChatGPT or Gemini, with no account.
- [nanoclaw](https://github.com/crossi-dev/nanoclaw): a Microsoft Teams bot that reads Outlook mail and calendar, and asks before it sends or books anything. TypeScript and Claude.
- [latam-tools](https://github.com/crossi-dev/latam-tools): nine free MCP tools for Argentine tax IDs, bank accounts, VAT and invoices.

---

I do this work with Claude Code: 8,614 commits on 178 days between March 4 and December 22, 2026, leaving out merges and bots.
