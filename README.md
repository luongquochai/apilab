<div align="center">
  <a href="https://apilab.work">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="./assets/apilab-dark.svg">
        <source media="(prefers-color-scheme: light)" srcset="./assets/apilab-light.svg">
        <img alt="API Lab" src="./assets/apilab-dark.svg"
        height="64">
      </picture>
  </a>
  <h3>
    <b>
      API Lab
    </b>
  </h3>
  <b>
    AI-powered API development, testing and documentation — built on Hoppscotch
  </b>
  <p>

[![Version](https://img.shields.io/badge/version-2026.12-0D9373)](./CHANGELOG.md) [![Docs](https://img.shields.io/badge/docs-docs.apilab.work-07C983)](https://docs.apilab.work) [![MCP](https://img.shields.io/badge/MCP-mcp.apilab.work-333333)](https://docs.apilab.work/documentation/features/mcp-server) [![Report an issue](https://img.shields.io/badge/issues-GitHub-333333?logo=github)](https://github.com/luongquochai/apilab/issues/new/choose)

  </p>
  <p>
    <sub>
      Built with ❤︎ by
      <a href="https://github.com/luongquochai/apilab/graphs/contributors">
        contributors
      </a>
    </sub>
  </p>
  <br />
  <p>
    <a href="https://app.apilab.work">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="./assets/banner/banner-dark.png">
        <source media="(prefers-color-scheme: light)" srcset="./assets/banner/banner-light.png">
        <img alt="API Lab" src="./assets/banner/banner-dark.png">
      </picture>
    </a>
  </p>
</div>

_This repository is the public home of API Lab: release announcements, release notes and issue reports. Take a look at the [**API Lab Documentation**](https://docs.apilab.work) to learn more about the app._

- 🌐 Web app: [app.apilab.work](https://app.apilab.work)
- 🖥️ Desktop app: [Linux and Windows downloads](https://github.com/luongquochai/apilab/releases?q=desktop-v&expanded=true)
- 🏠 Home: [apilab.work](https://apilab.work)
- 📚 Docs: [docs.apilab.work](https://docs.apilab.work)
- 🤖 MCP server: `https://mcp.apilab.work/mcp`

## What's new

Highlights of **v2026.12** — read the [release notes](https://apilab.work/releases/release-notes-v2026-12-0) or the [CHANGELOG](./CHANGELOG.md).

- 🖥️ **API Lab Desktop** for Linux (`.deb`, `.AppImage`) and Windows (`.msi`, portable `.zip`) — same account and workspaces as the web app, requests without CORS limits, sign-in through your browser, session kept in the OS credential store. [Download](https://github.com/luongquochai/apilab/releases?q=desktop-v&expanded=true) · [Docs](https://docs.apilab.work/documentation/clients/desktop)
- 🎄 A Christmas header for the season, plus a round of small fixes to sessions, imports and sync.

Previously, in **v2026.11**: the **AI Assistant (Beta)**, test cases in the **Collection Runner**, **collection sharing**, the response **Cookies** tab and **encrypted secrets at rest**. In **v2026.9**: the **API Lab MCP Server**, **MCP Relay** and the **Agent Control Plane**.

## Features

### ֎ AI

**AI Assistant (Beta)** — chat with an assistant docked beside your work. It acts through the app's own features, so anything it does is something a button already does.

- Bring your own model: DeepSeek, OpenAI, Ollama (local) or any OpenAI-compatible endpoint. Your browser talks to the provider directly with your own key.
- `/` skills: import a collection, explain a request, build a body, write tests and assertions, debug a response, document a request, security review, move credentials to secrets, run or export a collection.
- Confirmation cards before anything is changed or deleted, a visible log of every action, and conversation history kept encrypted for 7 days.
- Off by default in team workspaces until a team Owner turns it on.

**AI-generated content**

- Request body, pre-request scripts and post-request tests
- Request naming in your chosen style
- **Test cases** from an options modal or a custom prompt — run through the server-side control plane and judged against each case's expected status
  <img src="./assets/generate-testcases.png" alt="Generate Test Cases">
- **k6 load-test scripts** from an options modal or a prompt
  <img src="./assets/generate-k6-script.png" alt="Generate K6 Script">

> **[Docs: AI Assistant](https://docs.apilab.work/documentation/features/ai-assistant)** · **[AI Features](https://docs.apilab.work/documentation/features/ai-features)**

### 🤖 MCP Server & Agent Control Plane

Give AI agents safe access to your workspace over the [Model Context Protocol](https://modelcontextprotocol.io).

- **50+ tools**: browse collections and requests, read OpenAPI documents, plan and run requests and collection runs, manage collections, requests, environments and variables, import/export (Postman, OpenAPI, HAR), author and record test cases, automation scoring.
- **The agent never composes the request** — every run is `plan_request` → `execute_planned_action`, built from your saved data and fingerprinted, so what was approved is exactly what runs.
- **Policy** — production (and critical-risk calls elsewhere) stops for a human confirmation inside the agent's client; everything else is governed by the token's capabilities and a per-call risk score.
- **Secrets stay server-side** — sensitive headers must reference `secret` variables; values never reach the model, the stored plan or the audit trail.
- **MCP Connections** — scoped tokens per workspace with Read-only / Author / Full-access presets, expiry, rotation and revocation, plus ready-to-paste configs for VS Code, Cursor, Claude Desktop and Codex.
- **MCP Relay** — reach `localhost` and private networks through the API Lab Agent.
- **Evidence & audit** — every execution and repository write is recorded with a trace id.

```bash
claude mcp add --transport http apilab https://mcp.apilab.work/mcp --header "Authorization: Bearer apilab_sk_..."
```

> **[Docs: MCP Server](https://docs.apilab.work/documentation/features/mcp-server)** · **[Connect your AI client](https://docs.apilab.work/guides/articles/connect-ai-clients-to-apilab-mcp)**

### 📚 API Design & Documentation

- **Design tab** — document each request's parameters, body schema, responses and examples as OpenAPI 3.0, in a table editor or as YAML, with **Smart Import** to annotate fields with AI.
- Mark requests **sensitive** to keep their data out of AI prompts.
- Render and publish documentation with [Scalar](https://scalar.com/#api-docs).
  <img src="./assets/generate-doc.png" alt="Generate Docs">

### 🧪 Testing & Automation

- **Pre-request scripts and post-request tests** in JavaScript, with Postman compatibility: `pm.*`, `pm.collectionVariables`, `pm.variables` and a built-in `CryptoJS`.
- Scripts run in a sandbox with execution-time, memory and stack limits.
- **Collection Runner** — run a collection including each request's test cases, with a run summary.
- **Test cases** per request — create, generate, run, and import/export with Excel.
- **Automation scoring** to track how much of an API is covered by automation.
- **Mock servers** that serve your saved examples.

### 🚀 Requests & Responses

- All HTTP methods, including custom ones
- Params, headers, body (JSON, FormData, raw and more), bulk edit
- Authorization: None, Basic, Bearer, API Key, OAuth 2.0, OIDC/PKCE, Digest, AWS Signature and more
- Response viewer: raw, JSON, table, HTML, XML, image, PDF, audio and video — copy, download, or save as an example
- **Response Cookies tab** showing every `Set-Cookie` a response sets
- Code snippets for 10+ languages, import from `cURL`, shareable links

### 🗂️ Collections, Environments & Variables

- Unlimited collections, nested folders and requests, synced to your account
- **Import**: Postman, OpenAPI/Swagger, HAR, Insomnia, API Lab · **Export**: API Lab JSON, Postman v2.1, OpenAPI 3.1
- **Collection sharing** — one link per collection, team access requests
- Environments, collection variables and request variables, with `<<var>>` and `{{var}}` syntax and predefined generators like `<<$guid>>` and `<<$timestamp>>`
- **Secret variables** encrypted at rest, convertible between plain and secret in place

### 👥 Teams & Workspaces

- Personal and team workspaces with role-based access (Owner, Editor, Viewer)
- Real-time sync of collections, environments, history and settings across devices
- Sign in with GitHub, Google, email or SSO[^EE]
- Admin dashboard: insights, users and teams

### 🔌 Protocols

REST · GraphQL · WebSocket · Server-Sent Events · Socket.IO · MQTT · MCP client (inspect and call any MCP server)

### 🌐 Interceptors

Browser, Proxy, Browser Extension and the **API Lab Agent** — to work around CORS and reach `localhost` or private APIs.

### 🎨 Experience

- Themes: System, Light, Dark, Black and **Cream**, with accent colors and Zen mode
- Installable PWA, keyboard shortcuts, Spotlight search, i18n
- In-app product tour for MCP and the Agent interceptor

## Usage

1. Open [app.apilab.work](https://app.apilab.work) and sign in
2. Enter a URL (or import a collection) and click **Send**
3. Save it to a collection, add tests — or just ask the **Assistant**

## Reporting issues

Found a bug or want a feature? [Open an issue](https://github.com/luongquochai/apilab/issues/new/choose) using one of the templates.

## Contributing

Please contact me via gmail [apilab.tech@gmail.com](mailto:apilab.tech@gmail.com) if you want to contribute to this project.

## Authors

This project owes its existence to the collective efforts of all those who contribute.

<div align="center">
  <a href="https://github.com/luongquochai/apilab/graphs/contributors">
    <img src="https://contrib.rocks/image?repo=luongquochai/apilab"
      alt="Contributors" />
  </a>
</div>

## License

API Lab is based on [Hoppscotch](https://github.com/hoppscotch/hoppscotch) and is licensed under the [MIT License](https://opensource.org/licenses/MIT).

[^EE]: Enterprise edition feature. [Learn more](https://docs.apilab.work/documentation/self-host/getting-started).
