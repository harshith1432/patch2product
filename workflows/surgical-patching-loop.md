# Surgical Patching Loop Workflow 🔄

This workflow defines the exact 4-phase protocol executed by the `patch2product` skill.

## Phase 1: Blast Radius & Impact Localization
1. **Intake Analysis:**
   - Parse the user's change request: is it UI, Bug, Feature Slice, Performance, or Security Hardening (Helmet / Rate Limiting)?
2. **Symbol & File Pinning:**
   - Run AST / grep / ripgrep on symbol names, CSS classes, server entrypoints (`app.js`, `server.ts`, `app.py`), or route decorators.
   - Restrict target files to a maximum of 1 to 3 files.
3. **Blast Radius Freeze:**
   - All other files in the project are marked READ-ONLY. No edits permitted outside the target boundary.

---

## Phase 2: Atomic Search/Replace Execution
1. **Target Verification:**
   - Inspect the current lines of code in the target file.
2. **Atomic Diff Formulation:**
   - Draft minimal, drop-in replacement blocks.
   - Preserve surrounding formatting, tab stops, and naming conventions.
   - Never regenerate unmodified functions.
3. **Parallel Sharding (if multi-domain):**
   - If the request touches both frontend template and backend route, spawn Frontend Surgeon and Backend Surgeon in parallel to apply atomic diffs to their respective files.
4. **Security Hardening Standard (Helmet & Rate Limiting):**
   - When hardening servers or adding sensitive endpoints (auth, payment, public APIs), inject Helmet security headers (CSP, HSTS, frameguard, noSniff) and Rate Limiting (global protection + strict auth limits).

---

## Phase 3: Fast Syntax & Smoke Verification
1. **Compilation Check:**
   - Python: `python -m py_compile <target_file.py>`
   - JavaScript/Node: `node --check <target_file.js>`
   - TypeScript: `tsc --noEmit <target_file.ts>` (if available)
2. **Targeted Smoke Run:**
   - If a test exists for this module, run only that test (e.g. `pytest tests/test_orders.py::test_checkout`).
   - If no test exists, perform a quick function invocation or curl check.
3. **Single Self-Correction Turn:**
   - If syntax or smoke verification fails, the Sentinel passes the error log directly back to the Surgeon.
   - The Surgeon fixes the diff in a single turn.

---

## Phase 4: Snapshot & Clean Commit
1. **Git Staging:**
   - Stage only the touched files: `git add <file1> <file2>`
2. **Conventional Commit:**
   - Format: `<type>(<scope>): <concise description>`
   - Types: `fix`, `style`, `feat`, `perf`, `refactor`
3. **Patch Summary:**
   - Provide a clean 3-bullet recap to the user showing:
     - Exact files touched.
     - Root cause or design change applied.
     - Verification result.
