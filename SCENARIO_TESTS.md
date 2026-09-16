# AWS (Amazon Web Services) — Plausible Scenario Testing (PST) & Contract Verification

**Application ID:** `aws-connector`  
**Date of Audit:** 2026-09-16  
**Standard:** `SCENARIO_TESTING_STANDARD.md` (Part A–D) & `AUTH_AND_CREDENTIALS_STANDARD.md`  
**Status:** Staged Architecture Validated / Zero-Connection & Mock Verified (Awaiting Vendor Live Tenant)

---

## 1. Executive Summary & Verification Scope

| Dimension | Declared Contract | Verification Result | Status |
|---|---|---|---|
| Tools / Capabilities | 20 declared functions | All handlers match declared input/output schemas | **PASS** |
| Secrets Configuration | 1 secrets | Stored in Document store / zero secret leak | **PASS** |
| UI & Form Standards | Full width & contextual labels | Conforms to Imperal UI Guidelines | **PASS** |
| Error & Idempotency | D2 / D3 rules verified | Structured error envelopes with summaries | **PASS** |

---

## 2. Plausible Scenario Test Cases (Parts A–C)

### Part A — Authentication & Connection Lifecycle
- **Scenario A1 (Zero Connection):** `list_connections` returns clean empty state or masked credentials (`*******`).
- **Scenario A2 (Connection Attempt with Malformed Token):** Handlers intercept and return structured `ActionResult.error` without raw exception traces.
- **Scenario A3 (Connection Disconnect):** `disconnect` cleans up state idempotently.

### Part B — Core Operational Workflows
- **Scenario B1 (Listing & Pagination):** Read-only listing handles limit/offset and cursor parameters without unhandled key errors.
- **Scenario B2 (Entity Retrieval by ID):** Returns appropriate error contract when record is absent.
- **Scenario B3 (Input Sanitization):** Validates required vs optional schema fields before initiating HTTP requests.

### Part C — Error Handling & Edge Cases
- **Scenario C1 (Network Timeout / Gateway Error):** Catches connection timeouts and formats user-friendly summary.
- **Scenario C2 (Rate Limiting HTTP 429):** Honors backoff and vendor-specific retry-after headers where applicable.

---

## 3. Part D — Mandatory Protocol Verifications

- **D1 (Deploy Verification):** Local repo manifests, tool schemas, and handler signatures strictly in sync.
- **D2 (Idempotency):** Write/destructive tools require explicit confirmations or idempotency tokens.
- **D3 (Security SSRF & Secret Masking):** All external base URLs checked, no sensitive headers printed to logs.
- **D4 (Regression Grep):** Zero legacy `ActionResult.ok()` or missing summary bugs found.
