# Playwright Browser Automation MCP (`playwright-browser-qa`)

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](https://www.apache.org/licenses/LICENSE-2.0)
[![Version](https://img.shields.io/badge/Version-v1.0.0-brightgreen.svg)](./CHANGELOG.md)
[![Type](https://img.shields.io/badge/Type-mcp-7c3aed.svg)](https://marketplace.ostrojs.com/mcp/playwright-browser-qa)
[![Category](https://img.shields.io/badge/Category-testing-f59e0b.svg)](https://marketplace.ostrojs.com/mcp/playwright-browser-qa)
[![Marketplace](https://img.shields.io/badge/Marketplace-Ostro%20Cowork-0ea5e9.svg)](https://marketplace.ostrojs.com/mcp/playwright-browser-qa)
[![Team](https://img.shields.io/badge/Team-%40OstroCowork%2Fmcp-1f2937.svg)](https://github.com/OstroCowork/playwright-browser-qa)

Automated headless/headed Playwright browser E2E inspection and accessibility snapshot MCP server.

---

## Package Files

| File | Purpose |
| :--- | :--- |
| [`mcp.json`](./mcp.json) | Canonical MCP server manifest, `stdio` launch configuration, and repository metadata |
| [`CHANGELOG.md`](./CHANGELOG.md) | Release history (`1.0.0` baseline) |
| [`README.md`](./README.md) | Package overview and documentation |

---

## Server Configuration

- **Extension Type:** `mcp` (`testing`)
- **Publisher Tier:** `official_optional` · **Audience:** `agent_callable` · **Removable:** `true`
- **Transport:** `stdio`

| Field | Value |
| :--- | :--- |
| **Command** | `npx` |
| **Arguments** | `["-y", "@playwright/mcp@latest"]` |
| **Required Environment** | None (`requiredEnv: []`) |

---

## Capabilities & Usage

- **Playwright Browser Automation & A11y Snapshots:** Drives headless or headed browser sessions to verify DOM rendering, click/form interactions, console/network diagnostics, and accessibility tree snapshots.
- **Chat Invocation:** Attach explicitly in chat via `@mcp:playwright-browser-qa` or rely on automatic on-demand MCP discovery.

### Example Prompts
- `@mcp:playwright-browser-qa Open http://localhost:5173, verify the settings tabs preserve URL state on reload, and capture console errors.`
- `@mcp:playwright-browser-qa Inspect the accessibility snapshot of the Marketplace modal and verify keyboard focus order.`

---

## Install & Links

- **Ostro Marketplace:** [https://marketplace.ostrojs.com/mcp/playwright-browser-qa](https://marketplace.ostrojs.com/mcp/playwright-browser-qa)
- **Repository:** [https://github.com/OstroCowork/playwright-browser-qa](https://github.com/OstroCowork/playwright-browser-qa)
- **Issues:** [https://github.com/OstroCowork/playwright-browser-qa/issues](https://github.com/OstroCowork/playwright-browser-qa/issues)

---

Copyright © 2026 Amar Kumar Singh (OstroJS / Ostro Cowork) — Apache-2.0
