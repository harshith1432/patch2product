# 📋 Surgical Patch Plan

**Target Problem:** [Brief 1-line description of the bug or modification]  
**Trigger Mode:** [UI Polish | Bug Fix | Feature Slice | Performance | Security Shielding (Helmet / Rate Limiting)]  
**Estimated Time:** < 30 seconds  

---

### 1. Blast Radius & Target Files
* **Primary File:** `path/to/file.ext` (Lines `XX`-`YY`)
* **Secondary File:** `path/to/secondary.ext` (Optional)
* **Untouched Files (Frozen):** All other workspace files.

---

### 2. Surgical Diff Plan
* **File:** `path/to/file.ext`
  * **Target Line Range:** `XX`-`YY`
  * **Action:** [Add null check | Update CSS flex alignment | Insert missing route]

---

### 3. Verification Protocol
* **Syntax Check:** `[python -m py_compile | node --check]`
* **Targeted Smoke Run:** `[pytest tests/test_specific.py | quick curl call]`

---

### 4. Patch Release Status
* [ ] Scout localized files
* [ ] Atomic diff applied
* [ ] Smoke / syntax check passed
* [ ] Committed to git
