---
name: patch2product
description: >
  Autonomous surgical code modification, bug fixing, and rapid feature evolution skill.
  Modeled on high-performance multi-agent strike teams (inspired by Aider, SWE-agent, and Sweep AI).
  Executes high-speed localized fixes, UI polishing, hotfixes, targeted feature extensions,
  and automated security hardening with Helmet (HTTP security headers) and Rate Limiting
  without full-codebase rewrites, competitor scraping, or heavy multi-hour test ceremonies.
  Features Blast Radius Localization, Atomic Search/Replace Diffs, Parallel Domain Surgeons,
  and Zero-Overhead Smoke & Syntax Verification.
---

# Patch2Product: Autonomous Surgical Code Modification & Multi-Agent Patch Swarm ⚡

**Patch2Product** is the high-velocity counterpart to `prompt2product`. While `prompt2product` is built to scaffold entire applications from 0 to 1 through 9 enterprise SDLC stages, **Patch2Product** is built specifically for **rapid modification, surgical bug fixing, UI refactoring, and targeted feature evolution** in existing codebases.

It eliminates unnecessary overhead—bypassing persona simulations, competitor web scraping, 6-round security penetration loops, and full-architecture rebuilds—to deliver verified, production-ready patches in seconds.

---

## ⚡ The 3 Core Philosophies

1. **Surgical Precision Over Total Rewrite:**
   Never rewrite an entire file or re-scaffold modules when a 5-line diff solves the problem. Preserve existing coding conventions, variable names, CSS design tokens, and database schemas.
2. **Strict Blast Radius Containment:**
   Before touching code, map the exact files, functions, and routes affected. Isolate changes to prevent regressions in adjacent modules.
3. **Zero-Bloat Verification:**
   Verify fixes with rapid AST syntax checks and targeted unit/smoke tests on touched files only. Stay away from multi-hour chaos fuzzers and heavy penetration wars during routine edits.

---

## 👥 The Multi-Agent Surgical Strike Team

When a modification request arrives, the **Patch Orchestrator** charters a lean, parallel strike team:

```
                  ┌────────────────────────────────────────┐
                  │    Patch Orchestrator (Lead Agent)     │
                  │   Parses User Goal & Charters Swarm    │
                  └───────────────────┬────────────────────┘
                                      │
                                      ▼
                  ┌────────────────────────────────────────┐
                  │ 1. Surgical Scout (Localization Lead)  │
                  │  • Aider-style AST & Repo-Map Scan     │
                  │  • Maps Blast Radius & Target Lines    │
                  └───────────────────┬────────────────────┘
                                      │
                  ┌───────────────────┴────────────────────┐
                  │ (Parallel Execution across Domains)    │
                  ▼                                        ▼
    ┌───────────────────────────┐            ┌───────────────────────────┐
    │ 2A. Frontend Surgeon      │            │ 2B. Backend Surgeon       │
    │  • CSS / Layout / Themes  │            │  • Routes / Controllers   │
    │  • Component Micro-UI     │            │  • Queries / Logic Fixes  │
    └─────────────┬─────────────┘            └─────────────┬─────────────┘
                  └───────────────────┬────────────────────┘
                                      │
                                      ▼
                  ┌────────────────────────────────────────┐
                  │ 3. Smoke & Syntax Sentinel (Verifier)  │
                  │  • Syntax / Compiler Check (node, py)  │
                  │  • Single-Function Targeted Test       │
                  │  • 1-Turn Auto-Correction on Error     │
                  └───────────────────┬────────────────────┘
                                      │
                                      ▼
                  ┌────────────────────────────────────────┐
                  │ 4. Snapshot Scribe (Git & Changelog)   │
                  │  • Atomic Git Commit & 3-Bullet Recap  │
                  └────────────────────────────────────────┘
```

### Team Member Roles & Responsibilities

| Agent Role | Specialty | Operation Mode |
| :--- | :--- | :--- |
| **`Role: "Surgical Scout & Localization Lead"`** | Locates exact files, functions, and lines using grep, AST parsing, and symbol maps. | Read-Only. Never edits code. Produces a strict file-level patch target list. |
| **`Role: "Frontend Surgeon Lead"`** | UI bug fixes, CSS grid/flexbox polishing, responsive adjustments, micro-interactions, theme styling. | Surgical edits in templates, styles, and client scripts. Never alters backend contracts. |
| **`Role: "Backend Surgeon Lead"`** | API route fixes, controller edge cases, database query tuning, middleware tweaks, exception handling. | Surgical edits in server code. Preserves existing route signatures and DB migrations. |
| **`Role: "Smoke & Syntax Sentinel"`** | Runs `python -m py_compile`, `node --check`, linter, or targeted function tests. | Verification only. Rejects patch and triggers immediate 1-turn fix if syntax breaks. |
| **`Role: "Snapshot Scribe"`** | Formulates conventional commit messages (`fix: ...`, `style: ...`, `feat: ...`) and summarizes diffs. | Documentation & commit release. |

---

## 🎯 4 Execution Modes

### Mode A: 🎨 UI / UX Polish & Reskin
* **Triggers:** "The navigation bar padding is misaligned on mobile", "Change primary button color to match dark mode", "Align the dashboard cards".
* **Execution:**
  1. Surgical Scout pins the template and CSS stylesheet.
  2. Frontend Surgeon modifies only the specific selector or CSS custom property.
  3. Sentinel confirms CSS validity and responsive layout integrity.
  4. Backend is completely untouched.

### Mode B: 🐛 Bug Diagnosis & Rapid Hotfix
* **Triggers:** "Clicking submit returns 500 error", "User profile fails to load when bio is empty", "TypeError: Cannot read properties of undefined".
* **Execution:**
  1. Scout reads the error stack trace, identifies failing line in controller or UI component.
  2. Surgeon inserts null-checks, exception handling, or payload parsing fix using exact search/replace diff blocks.
  3. Sentinel executes the reproduction script or single unit test to confirm the bug is resolved.

### Mode C: ✨ Targeted Feature Slice (Incremental Addition)
* **Triggers:** "Add a button to export this table to CSV", "Add an optional phone number field to registration", "Add a search filter dropdown".
* **Execution:**
  1. Scout maps the required data flow (frontend event → backend endpoint → response).
  2. Frontend Surgeon adds UI trigger; Backend Surgeon adds controller handler in parallel.
  3. Sentinel executes a 5-second smoke test ensuring old flows remain unbroken.

### Mode D: ⚡ Performance & Query Tuning
* **Triggers:** "Orders table load is sluggish", "Optimize heavy database query", "Remove dead imports".
* **Execution:**
  1. Scout profiles the bottleneck (e.g., missing index, N+1 query problem).
  2. Backend Surgeon adds targeted index or eager load without modifying business logic.
  3. Sentinel verifies execution time improvement.

### Mode E: 🛡️ Security Hardening & Shielding (Helmet & Rate Limiting)
* **Triggers:** "Add helmet and rate limiting", "Secure API endpoints with rate limiting", "Add security headers", "Protect against brute force on auth routes".
* **Execution:**
  1. **Scout:** Identifies server entry point (e.g. `app.js`, `server.ts`, `app.py`, `main.py`) and sensitive routes (`/login`, `/api/*`).
  2. **Backend Surgeon (Security):**
     * **Helmet (HTTP Security Headers):** Injects standard security headers middleware:
       - **Node.js / Express:** Installs/imports `helmet` and attaches `app.use(helmet({ contentSecurityPolicy: true, hsts: true, frameguard: { action: 'deny' }, noSniff: true }))`.
       - **Python (Flask):** Installs/imports `flask-talisman` or attaches custom response security headers (CSP, HSTS, X-Content-Type-Options, X-Frame-Options).
       - **Python (FastAPI):** Adds secure header middleware with CSP, HSTS, and X-Frame-Options: DENY.
     * **Rate Limiting (Anti-Abuse / Brute-Force):**
       - **Node.js / Express:** Attaches `express-rate-limit` with global protection (`windowMs: 15 * 60 * 1000`, `max: 100`) and strict tiered limits on sensitive auth routes (`/api/auth/*` `max: 5` attempts per 15 minutes).
       - **Python (Flask / FastAPI):** Injects `Flask-Limiter` (`Limiter(key_func=get_remote_address, default_limits=["200/day", "50/hour"])`) or `slowapi` for FastAPI with dedicated endpoint decorators `@limiter.limit("5/minute")`.
  3. **Sentinel:** Verifies security response headers via a quick test request or curl, confirming `X-Content-Type-Options`, `RateLimit-Limit`, and HTTP 429 payload on boundary exceedance.

---

## 🛠️ The Surgical Modification Rules (Strict Standards)

1. **Search-Replace Atomic Blocks:**
   Agents must apply edits as precise replacements. Never rewrite 500 lines of code to change 3 lines.
2. **Never Break Backward Compatibility:**
   Do not rename existing public API parameters, database column types, or exported functions without explicit user request.
3. **No Greenfield Ceremonies:**
   Skip all competitor scraping, marketing persona simulations, 6-round Red/Blue penetration loops, and chaos monkey scripts.
4. **Instant Self-Correction:**
   If the Smoke & Syntax Sentinel detects a syntax or test error, the responsible Surgeon gets exactly **one rapid fix turn** to correct the typo or diff alignment before reporting to the user.
5. **Security Baseline (Helmet & Rate Limiting):**
   When touching or scaffolding backend servers, API endpoints, or auth controllers, always verify that Helmet-grade security headers and sensible rate-limiting gates are active. Sensitive endpoints (login, register, reset password, checkout) MUST enforce strict burst limits.

---

## 📋 Activation Command & Slash Shortcuts

* **Natural Language:** "Use patch2product to fix the checkout button", "Patch the navbar styling using patch2product", "Add CSV export feature with patch2product".
* **Slash Command:** `/patch` (or invoking `patch2product` skill directly).
