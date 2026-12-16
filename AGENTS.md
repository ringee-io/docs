> **First-time setup**: Customize this file for your project. Prompt the user to customize this file for their project.
> For Mintlify product knowledge (components, configuration, writing standards),
> install the Mintlify skill: `npx skills add https://mintlify.com/docs`

# Documentation project instructions

## About this project

- This is a documentation site built on [Mintlify](https://mintlify.com)
- Pages are MDX files with YAML frontmatter
- Configuration lives in `docs.json`
- Run `mint dev` to preview locally
- Run `mint broken-links` to check links
- Source of truth for every technical claim: the `ringee-io/ringee-app` repository

## Navigation

Six tabs, each with its own directory:

| Tab             | Directory                                             | Covers                                                                                                                                   |
| --------------- | ----------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Documentation   | root, `installation/`, `configuration/`, `providers/` | Self-hosting and operating Ringee                                                                                                        |
| Public API      | `api/`                                                | Custom Integrations — `/api/v1` resources, inbound events, webhooks, click-to-call. Endpoint pages are generated from `api/openapi.json` |
| MCP             | `mcp/`                                                | The MCP server, API keys, tools, workspaces, Claude and ChatGPT                                                                          |
| CLI             | `cli/`                                                | The `ringee` npm CLI and `@ringee-io/agent`                                                                                              |
| AI Voice Agents | `voice-agents/`                                       | Creating in the dashboard and running AI Voice Agents through the Public API, MCP and CLI                                                |
| Dialer SDK      | `dialer-sdk/`                                         | `@ringee/dialer-sdk` — embedding the dialer                                                                                              |

Adding a page means adding both the `.mdx` file and its entry in `docs.json`.

The Public API tab's **API reference** group lists endpoints as `"METHOD /path"` entries that Mintlify renders from `api/openapi.json`, at `/api-reference/<tag>/<summary>`. That file is maintained by hand: it adds descriptions, examples and error responses to the contract that `ringee-app` generates in `docs/developer-platform/generated/openapi.json`. When a route changes there, update the operation here, then run `mint openapi-check api/openapi.json`.

## Terminology

- **Workspace** — a personal account or one organization. Data is always scoped to one.
- **Custom Integration** — the object that issues API keys, webhooks and publishable keys. Not "app", not "connector".
- **Public API** — the Custom Integrations HTTP API. Never call it "the REST API" (that ambiguously includes the dashboard's own endpoints).
- **Dialer SDK** — the browser package. Not "widget", not "embed".
- **Call session** — a magic-link dialing queue. Not "campaign".
- **Outcome** — what an agent logged about a call. Distinct from **status**, which is what the carrier reported.
- Credential names are exact: `cik_live_` (secret API key), `pk_live_` (browser-safe publishable key), `whsec_` (webhook signing secret), `ringee_sk_` (personal API key for MCP and the CLI).
- **Connection URL** — an MCP URL that carries a personal API key, for clients that only take a URL. URLs with a user or organization id in the path are retired (`410`); never document them as working.
- **OAuth sign-in** — how ChatGPT, claude.ai, Claude Desktop and Claude Code connect: `https://api.ringee.io/api/mcp` with the user's Ringee account, no key in the URL. Lead with it for those clients. The old ChatGPT endpoint (`/api/mcp/chatgpt/*`) and server (`chatgpt.ringee.io`) are retired; never document them.

## Style preferences

- Use active voice and second person ("you")
- Keep sentences concise — one idea per sentence
- Use sentence case for headings
- Bold for UI elements: Click **Settings**
- Code formatting for file names, commands, paths, and code references
- State limits as numbers, not adjectives: "retried up to 10 times", not "retried several times"
- End substantial pages with a "Next steps" `CardGroup`
- Prefer `<ParamField>` / `<ResponseField>` for API shapes and Markdown tables for comparisons

## Content boundaries

- Do not document the `/backoffice` super-admin area or any internal-only tooling.
- Do not invent events, endpoints, tools or CLI flags. Verify against the repo before writing. Canonical sources for the non-Documentation tabs:
  - `packages/agent/src/operations` — every Public API, MCP and CLI operation, with its policy;
  - `docs/developer-platform/generated/` — the generated OpenAPI, MCP tool and CLI references;
  - `apps/backend/src/api/routes/public-*.controller.ts` — the `/api/v1` routes;
  - `packages/platform/src/custom-integrations/event-spec.ts` — webhook events;
  - `packages/dialer-sdk/README.md` — the Dialer SDK.
- The generated CLI reference describes the source CLI, which can be ahead of the version on npm. Mark commands and flags the published version lacks with the version that adds them.
- Ringee emits terminal call events only. Never document `call.started`, `call.ringing` or `call.answered` as webhooks.
- No fabricated testimonials, ratings or customer names.
