### Hi, I'm Bang — TypeScript, Vue 3 & Browser Automation Engineer

I build production-minded **Chrome Manifest V3 extensions**, **Playwright E2E test suites**, **Vue 3 + TypeScript applications**, and **custom MCP / AI agent tooling** with strict security boundaries, automated verification, and clean handoffs.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vue 3](https://img.shields.io/badge/Vue_3-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Chrome MV3](https://img.shields.io/badge/Chrome_MV3-4285F4?style=flat-square&logo=googlechrome&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Zod](https://img.shields.io/badge/Zod-3E67B1?style=flat-square&logo=zod&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-111111?style=flat-square)

---

### What I Build

| Area | Focus & Deliverables |
|---|---|
| **Chrome MV3 Extensions** | New extensions, MV2 to MV3 migrations, Shadow DOM UI, `TRUSTED_CONTEXTS` storage isolation, resolving Chrome Web Store rejections |
| **Custom MCP & AI Tooling** | Typed TypeScript MCP servers for internal tools, reproducible verification harnesses, CI-gated agent workflows |
| **Playwright E2E & QA** | Real-browser E2E suites (including unpacked extensions & strict CSP pages), Selenium to Playwright TypeScript migrations |
| **Vue 3 + TypeScript Apps** | Clean Composition API architecture, schema validation at boundaries, maintainable Vitest coverage |

---

### Featured Projects

#### 1. [vue-mv3-extension-kit](https://github.com/bangboongdev/vue-mv3-extension-kit)

[![CI](https://github.com/bangboongdev/vue-mv3-extension-kit/actions/workflows/ci.yml/badge.svg)](https://github.com/bangboongdev/vue-mv3-extension-kit/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat-square)

A small, readable, tested starter for **Chrome Manifest V3** extensions with Vue 3 and TypeScript — shipped with a working **Margin Notes** demo extension.

<img src="https://raw.githubusercontent.com/bangboongdev/vue-mv3-extension-kit/main/docs/screenshots/demo.gif" alt="Margin Notes Chrome MV3 demo" width="760" />

- **Tests:** 196 Vitest unit/component tests (`86.7%` statement coverage) + 16 Playwright E2E specs running against the real unpacked extension (including strict `default-src 'none'` CSP and storage isolation checks).
- **Pre-submission Audit CLI:** 12 automated rules (`A01`–`A12`) checking `dist/` for broad host patterns, remote scripts, `eval`, CSP issues, source maps, and e2e/debug flags — every exception requires a written `reason`.
- **Security Boundaries:** Stateless ES-module service worker, zod-validated messaging (`jitless` mode for MV3 CSP), sender policy checks, and `chrome.storage.local.setAccessLevel({ accessLevel: 'TRUSTED_CONTEXTS' })`.
- **Reproducible Packaging & Docs:** Deterministic ZIP + `.sha256` output on every build, 6 Architecture Decision Records (`docs/adr/`), and full GitHub Actions CI.

#### 2. [agent-harness-loop](https://github.com/bangboongdev/agent-harness-loop)

[![CI](https://github.com/bangboongdev/agent-harness-loop/actions/workflows/ci.yml/badge.svg)](https://github.com/bangboongdev/agent-harness-loop/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat-square)

A TypeScript CLI and stdio MCP server that enforces **allowed-paths gates**, **real verification commands**, and **Markdown evidence reports** in coding-agent workflows.

- **MCP Server (`@modelcontextprotocol/sdk` + Zod):** Exposes 4 typed tools (`list_tasks`, `claim_task`, `check_gate`, `submit_evidence`) tested end-to-end with the official MCP Client SDK over `InMemoryTransport`.
- **Allowed-Paths Gate:** Inspects actual workspace diffs via `git status --porcelain -uall` and blocks out-of-scope edits, absolute paths, and `..` traversal before any task can pass.
- **Server-Side Verification & Evidence:** Executes configured `verify[]` commands with timeouts and writes `.harness/evidence/<taskId>.md` before marking tasks `done` (18 Vitest unit & integration tests, `89.5%` statement coverage).

---

### How I Work

- **Verified before handoff:** Typecheck, lint, unit/component tests, and real-browser E2E pass in CI before delivery.
- **Least-privilege by default:** Per-site optional permissions, strict CSP compatibility, and explicit boundary validation.
- **Async text-first workflow:** Clear specs, written ADRs, and structured updates (`UTC+7`).

### Collaboration

Available for **fixed-price tasks, open-source bounties, and async remote contracts**.
