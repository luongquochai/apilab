# Changelog

Release notes for every version live at [apilab.work/releases](https://apilab.work). The app's
**What's new** popup reads the link for its version from [`releases/`](./releases).

## v2026.12 — [release notes](https://apilab.work/releases/release-notes-v2026-12-0)

### API Lab Desktop

- Desktop app for Linux (`.deb`, `.AppImage`) and Windows (`.msi`, portable `.zip`), published on
  this repository's [releases](https://github.com/luongquochai/apilab/releases?q=desktop-v&expanded=true).
- Signs in to the same account and syncs the same workspaces as app.apilab.work; requests are sent
  by the app, without the browser's CORS limits.
- Sign-in through the browser; tokens kept in the OS credential store.
- Not code-signed yet (Windows SmartScreen warns once); no macOS build and no auto-update yet.
- The web app's Download menu links the Linux and Windows builds.

### Other changes

- Christmas header (snow, bells, festive logo and favicon), switched on by an admin.
- Each signed-in device keeps its own session; an interrupted session refresh no longer signs you out.
- OpenAPI import keeps every named example as a saved example; the mock server picks examples within the matched route.
- Fixes: a team import appearing only after a reload, moved folders jumping back, saving existing
  personal requests, missing cookies in the Cookies tab, server-side runs ignoring Current values.
- Server dependencies and the production image updated with the latest security fixes.

## v2026.11 — [release notes](https://apilab.work/releases/release-notes-v2026-11-0)

### AI Assistant (Beta)

- In-app chat pane, docked on the right and opened from the mascot launcher.
- Bring your own AI provider: DeepSeek, OpenAI, Ollama (local) or any OpenAI-compatible endpoint.
  The key stays in your browser and is cleared on logout.
- Works through the app's own features: find, open, read, send, debug, script, document, save and
  secure requests; import, create, rename, move, duplicate, export and run collections; select
  environments, set environment and collection variables, link an environment to a collection.
- `/` skills menu, confirmation cards before any change or deletion, plan-based step budget.
- Conversation history, stored encrypted and kept for 7 days.
- Team workspaces: off by default, turned on by a team Owner.
- Prompt-injection defences: responses, imports and files are treated as data, never instructions;
  credentials are redacted before reaching the model.

### Testing & runner

- Collection Runner runs each request's test cases inside a collection run, with a slide-out run
  summary and collapsible test cases; redesigned results panel, stop/duration fixes.
- Exported test-case folders turn back into test cases on Postman import.
- AI test-case generation: described test cases are mandatory, a run is capped at ten.
- Server-side test scripts receive the request as `pm.request`.

### Collections, variables & security

- Collection and folder **sharing**: one link per collection, in-place visibility switching, team
  access requests.
- **Secret environment variables are encrypted at rest**; convert a variable between plain and
  secret in place; warning on a secret with no value.
- Predefined variables (`<<$guid>>`, `<<$timestamp>>`, …) resolve in the control plane and MCP.
- `<<var>>` references resolve in the REST history.

### Responses & UI

- Response-level **Cookies** tab; click-to-expand header values.
- Table response view finds lists nested inside envelope objects.
- **Cream** color theme.
- In-app product tour for MCP and the Agent interceptor.
- "Open in app" hands off to an already-open installed PWA window.
- Automation scoring tab polish.

### Fixes

- REST history no longer wiped on page load when responses are saved in history.
- Live sync for collections and environments starts reliably without a reload; changes made over
  MCP show up in the browser.
- Deleted or moved collections no longer reappear after a reload.
- Importing a collection no longer shows it twice in the sidebar.
- Saving an environment no longer erases secret values set through MCP.
- Postman export writes `{{var}}` instead of `<<var>>`; per-collection Export opens the format
  picker and strips secret values.
- Mock servers: Stop and Logs work, and examples with query parameters match.
- AI chat no longer hangs when the provider goes silent mid-answer.

## v2026.9 — [release notes](https://apilab.work/releases/release-notes-v2026-9-0)

- **API Lab MCP Server** at `https://mcp.apilab.work/mcp`, with resources, prompts and 50+ tools for
  collections, requests, environments, variables, test cases, import/export and automation scoring.
- **Agent Control Plane**: plan → execute with fingerprinted snapshots, policy matrix, approvals
  in the agent's client, execution evidence and trace ids.
- **Risk Engine**: per-call risk score; critical-risk calls ask for approval outside production too.
- **MCP Connections** page: scoped tokens with capability presets, expiry, rotation and revocation.
- **MCP Relay**: reach localhost and private networks through the API Lab Agent desktop app.
- Admin-configurable outbound host allowlist; request sensitivity flag.
- Postman script compatibility: `CryptoJS`, `pm.collectionVariables`, `pm.variables` through the
  collection scope; script execution time, memory and stack limits.
- Design tab: two body panes and AI Smart Import that annotates fields.

## Earlier releases

| Version | Release notes |
|---|---|
| v2026.7 | [release-notes-v2026-7-0](https://apilab.work/releases/release-notes-v2026-7-0) |
| v2026.5 | [release-notes-v2026-5-0](https://apilab.work/releases/release-notes-v2026-5-0) |
| v2026.4 | [release-notes-v2026-4-0](https://apilab.work/releases/release-notes-v2026-4-0) |
| v2026.3 | [release-notes-v2026-3-0](https://apilab.work/releases/release-notes-v2026-3-0) |
| v2026.1 | [release-notes-v2026-1-0](https://apilab.work/releases/release-notes-v2026-1-0) |
| v2025.12 | [release-notes-v2025-12-29](https://apilab.work/releases/release-notes-v2025-12-29) |
| v2025.11 | [release-notes-v2025-11-0](https://apilab.work/releases/release-notes-v2025-11-0) |
| v2025.10 | [release-notes-v2025-10-0](https://apilab.work/releases/release-notes-v2025-10-0) |
