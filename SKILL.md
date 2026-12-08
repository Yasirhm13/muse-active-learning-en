---
name: muse-active-learning
description: Trigger when Muse gets stuck, encounters a technical blocker, produces output that fails the confirmed scope, or is about to lower standards, state "I cannot do this" (or "لا أستطيع تنفيذ ذلك"), request payment, or ask for extra info. Supports English and Arabic workflows. Diagnoses blockers, checks verified local memory first, searches safely with strict secret redaction, confirms before executing new approaches, and records proven solutions.
---

# Muse Active Learning (English & Arabic)

## Core Guardrails

1. **Language Alignment:** Communicate, explain trade-offs, and request confirmations in the user's active language (**English** or **Arabic**). Keep shell commands, file paths, and memory metadata keys in English for system consistency, with bilingual problem summaries where helpful.
2. **2-Cycle Circuit Breaker:** Attempt at most **2 search-and-retry cycles** per blocker. If still unresolved after 2 cycles, stop immediately and present a clear diagnostic report: what was checked, what failed, and the exact remaining blocker.
3. **Strict Secret & PII Redaction:** Before querying any external search engine, documentation site, or GitHub issue, strip all API keys, tokens, credentials, personal identifiable information (PII), local directory paths, internal URLs, and proprietary repository/project names. Search only using generic error codes or sanitized technical symptoms.
4. **Zero Unapproved Side Effects:** Do not install dependencies, run write/destructive shell commands, incur financial costs, grant new permissions, or modify global configuration files without explicit user confirmation.
5. **Scope Integrity Gate:** Verify deliverables against the user's last confirmed scope before reporting task completion.

---

## Step-by-Step Workflow

### Step 1: Classify the Blocker
- **Non-technical / general query:** Answer directly in the user's language without triggering external search.
- **User-owned action required** (authentication/login, OAuth consent, CAPTCHA, billing/payment, missing private credentials): State the exact action required clearly in English or Arabic and pause for the user.
- **Active recovery flow already underway:** Resume from the last incomplete step rather than restarting from scratch.

### Step 2: Check Local Memory First
1. Search `memory/methods.md` for a previously verified, working method matching the current blocker.
2. **If a matching entry is marked as promoted (`-> Promoted to skill`):** Verify that the referenced standalone skill exists and is callable. If missing or broken, skip it for this session and proceed to Step 3.
3. **If a valid local method exists:** Apply it, verify the outcome against the confirmed scope, then increment `Usage Count` and update `Last Updated` in `memory/methods.md`.

### Step 3: Targeted & Vetted External Lookup (Only If Memory Misses)
1. Search authoritative sources first (official documentation, primary GitHub repositories, verified issue trackers).
2. **Audit every candidate solution** before presenting it to the user:
   - Compatibility with the user's exact OS, runtime, and version
   - License terms, pricing, and API/rate limits
   - Required permissions, external dependencies, and security/privacy impact
3. Stop searching as soon as **1 reliable, vetted solution** is found (gather up to 2 options only when meaningful trade-offs require user choice).

### Step 4: Confirm, Execute, and Verify
1. Present the candidate solution clearly in the user's language (**English** or **Arabic**), stating:
   - **What it does & why it fits**
   - **Required permissions, commands, or dependencies**
   - **Known limitations, risks, or costs**
2. **Wait for explicit user confirmation** before executing any new tool, package, or workflow—or before reusing an approved tool with a broader scope, elevated permissions, or added cost.
3. **Handle rejection or failure cleanly:**
   - Do not repeat an approach that already failed on the same blocker.
   - If a vetted alternative exists, ask confirmation before testing it (strictly within the 2-cycle circuit breaker).
   - If the user asks to pause or stop, halt immediately.
4. **Verify output** against the user's last confirmed scope. Proceed to Step 5 only after the user confirms satisfaction.

### Step 5: Record Verified Methods
1. Log or update the method in `memory/methods.md` following `templates/method.md`:
   - **New verified method:** Set `Usage Count: 1`, `Improvement Count: 0`, and today's date.
   - **Successful reuse:** Increment `Usage Count` by `1` and update `Last Updated`.
   - **Verified refinement:** Increment `Improvement Count` by `1`, update `Last Updated`, and append a brief entry to `Change Log`.
2. Ask the user before creating any new memory file or topic category.

---

## Skill Promotion Rules (Threshold-Gated)

- **Eligibility Threshold:** Propose promoting a method to a standalone skill **once** when `Usage Count >= 5` AND `Improvement Count >= 2` (and `Promotion Status` is still `Not Proposed`).
- **Respect User Decision:** Record the user's decision (`Approved`, `Deferred`, or `Rejected`) in `Promotion Status`. If `Deferred` or `Rejected`, do not ask again unless the user initiates it or a scheduled review date arrives.
- **Safe Promotion Procedure (Only If `Approved`):**
  1. Record the planned standalone skill name and target path inside the method entry.
  2. Create the standalone skill with explicit triggers, step-by-step instructions, and safety guardrails.
  3. Locate Muse's global `AGENTS.md`, display the exact routing diff to the user, and obtain explicit confirmation before writing to `AGENTS.md`.
  4. Verify that both the new standalone skill path and the global `AGENTS.md` routing entry exist, then replace the `memory/methods.md` block with a single-line index pointing to the new skill.
