# Patch2Product ⚡

> **Autonomous Surgical Code Modification, Rapid Bug Fixing & Multi-Agent Patch Swarm.**  
> *Targeted software evolution inspired by Aider, SWE-agent, and Sweep AI without greenfield bloat.*  
> **Primary Tech Stack:** Multi-Stack Agnostic • Python (Flask / FastAPI) • JavaScript / TypeScript • HTML5 / CSS3 • PostgreSQL / SQLite

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Architecture: Surgical Swarm](https://img.shields.io/badge/Architecture-Surgical_Multi--Agent_Swarm-emerald.svg)](#-the-multi-agent-surgical-strike-team)
[![Speed: Zero-Overhead](https://img.shields.io/badge/Speed-Zero--Overhead_Fixes-orange.svg)](#-why-patch2product-vs-prompt2product)
[![Precision: Atomic Diffs](https://img.shields.io/badge/Diffs-Atomic_Search%2FReplace-6366f1.svg)](#-the-4-step-surgical-loop)
[![Security: Helmet + Rate Limiting](https://img.shields.io/badge/Security-Helmet_%2B_Rate_Limiting-crimson.svg)](#-mode-e-security-shielding-helmet--rate-limiting)
[![Verification: Fast Smoke Check](https://img.shields.io/badge/Verification-Fast_Syntax_%26_Smoke-cyan.svg)](#-verification-without-the-bloat)

---

## ⚡ Why Patch2Product vs. Prompt2Product?

When building a software application from scratch, **Prompt2Product** is unmatched: it runs 9 comprehensive stages, competitive analysis, persona simulation, 20+ dimension backend hardening, and a 6-round Red/Blue penetration testing war room.

However, **small modifications should not require a full SDLC ceremony**. When you say:
* *"The navbar is misaligned on mobile"*
* *"Add an export-to-CSV button to the dashboard table"*
* *"Fix the 500 error when submitting the profile form without an avatar"*

Running competitor scraping or multi-hour penetration testing wastes time and context tokens. **Patch2Product** is engineered specifically for **instant, surgical changes**:

| Dimension | Prompt2Product 🚀 | Patch2Product ⚡ |
| :--- | :--- | :--- |
| **Primary Goal** | 0 to 1 Greenfield application construction | 1 to N Incremental modification, bug fix & evolution |
| **Execution Speed** | Multi-stage deep build (~5–15 minutes) | Instant surgical patch (~10–30 seconds) |
| **Code Scope** | Scaffolds entire directory trees | Surgical AST edits; touches only 1–3 target files |
| **Research Layer** | Web trends, competitor scrapers, personas | AST Symbol Map & localized dependency graph |
| **Security Review** | 6-Round Red Team vs. Blue Team War Room | Pre-push secret scanning & zero-secret validation |
| **Testing** | Chaos engineering fuzzers & full suites | Fast AST syntax check + targeted smoke test |

---

## 👥 The Multi-Agent Surgical Strike Team

Instead of spawning heavy corporate hierarchies, Patch2Product deploys a **lean 4-agent parallel strike team**:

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

1. **Surgical Scout & Localization Lead:** Identifies the precise file and line numbers using AST symbol indexing, grep, and dependency trees. It defines the strict **Blast Radius** to protect unrelated files.
2. **Frontend Surgeon:** Specializes in CSS grid/flexbox polishing, responsive UI, micro-interactions, theme styles, and template fixes without modifying backend APIs.
3. **Backend Surgeon:** Implements surgical fixes in controllers, database queries, payload validators, or error handlers without rewriting existing architectures.
4. **Smoke & Syntax Sentinel:** Performs fast AST syntax validation (`python -m py_compile`, `node --check`, or linter) and verifies the modified function. If an error is spotted, it coordinates an immediate 1-turn fix.
5. **Snapshot Scribe:** Records atomic Git commits with conventional commit semantics and delivers a concise 3-bullet patch report to the user.

---

## 🔄 The 4-Step Surgical Loop

```mermaid
flowchart LR
    A["User Modification Request"] --> B["1. Blast Radius Map<br/>(Pins exact files & symbols)"]
    B --> C["2. Atomic Search/Replace<br/>(Minimal line diffs)"]
    C --> D["3. Fast Syntax & Smoke Check<br/>(Verifies touched functions)"]
    D --> E["4. Snapshot Commit<br/>(Verified patch recorded)"]
```

### 1. Blast Radius Mapping (Aider-Inspired)
Identifies dependencies, imported modules, and affected endpoints. Untargeted files are frozen to guarantee zero accidental side effects.

### 2. Search/Replace Atomic Edits (SWE-agent Inspired)
Edits are formulated as exact replacements rather than file overwrites:
```python
<<<<<<< SEARCH
def calculate_discount(price, code):
    return price * promo_codes[code]
=======
def calculate_discount(price, code):
    if not code or code not in promo_codes:
        return price
    return price * promo_codes[code]
>>>>>>> REPLACE
```

### 3. Verification Without the Bloat
* **Syntax Compilation:** Instant AST parse to catch typos or indent errors.
* **Targeted Smoke Run:** Runs only the test file or curl request corresponding to the edited function.
* **Self-Healing Turn:** If a syntax check fails, the surgeon fixes it in 1 turn before reporting back.

---

## 🎯 5 Core Modification Modes

* **🎨 UI/UX Polish:** Navbar alignment, dark mode contrast, responsive cards, typography, micro-animations.
* **🐛 Bug Fix & Hotfix:** 500 error resolution, null/undefined safety, off-by-one errors, state desynchronization.
* **✨ Feature Slicing:** Adding a new button, a CSV export route, an extra form field, or a search filter.
* **⚡ Performance & Refactoring:** Adding missing database indexes, eager loading related records, eliminating dead imports.
* **🛡️ Security Shielding (Helmet & Rate Limiting):** Hardening backend servers and APIs against XSS, clickjacking, MIME sniffing, brute-force attacks, and API abuse.

---

### 🛡️ Mode E: Security Shielding (Helmet + Rate Limiting Implementation)

When security hardening is requested or when patching public APIs/auth controllers, Patch2Product injects standard protection:

#### 1. Node.js / Express Setup
```javascript
import helmet from 'helmet';
import rateLimit from 'express-rate-limit';

// 1. Helmet HTTP Security Headers (CSP, HSTS, frameguard, noSniff)
app.use(helmet({
  contentSecurityPolicy: {
    directives: {
      defaultSrc: ["'self'"],
      scriptSrc: ["'self'"],
      styleSrc: ["'self'", "'unsafe-inline'"],
      imgSrc: ["'self'", "data:"],
    },
  },
  hsts: { maxAge: 31536000, includeSubDomains: true, preload: true },
  frameguard: { action: 'deny' },
  noSniff: true,
}));

// 2. Global Rate Limiter (General DDoS / scraping protection)
const globalLimiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100, // Limit each IP to 100 requests per window
  standardHeaders: true,
  legacyHeaders: false,
  message: { error: 'Too many requests, please try again later.' },
});
app.use('/api', globalLimiter);

// 3. Strict Auth Route Limiter (Brute-force credential stuffing mitigation)
const authLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 5, // Max 5 login attempts per 15 minutes
  message: { error: 'Too many failed login attempts, please try again in 15 minutes.' },
});
app.use('/api/auth/login', authLimiter);
```

#### 2. Python (Flask / FastAPI) Setup
```python
# Flask with Talisman & Flask-Limiter
from flask import Flask
from flask_talisman import Talisman
from flask_limiter import Limiter
from flask_limiter.util import get_remote_address

app = Flask(__name__)

# 1. Helmet-Equivalent Security Headers via Talisman
Talisman(app, content_security_policy={
    'default-src': "'self'",
    'script-src': "'self'",
    'style-src': ["'self'", "'unsafe-inline'"]
}, force_https=True)

# 2. Rate Limiting via Flask-Limiter
limiter = Limiter(
    key_func=get_remote_address,
    app=app,
    default_limits=["200 per day", "50 per hour"],
    storage_uri="memory://"
)

@app.route("/api/auth/login", methods=["POST"])
@limiter.limit("5 per minute")
def login():
    # Login logic with brute-force protection
    return {"status": "ok"}
```

---

## 🚀 Quick Start & Usage

### Activating the Skill in Antigravity
You can invoke the skill naturally in conversation:
```text
"Use patch2product to fix the mobile layout of the profile page"
"Patch the checkout error using patch2product"
"Add a download PDF button to the invoice view with patch2product"
```

Or trigger with slash shortcuts:
```text
/patch "Fix issue with user session timeout"
```

---

## 📄 License
MIT License. Free for open source and commercial use.
