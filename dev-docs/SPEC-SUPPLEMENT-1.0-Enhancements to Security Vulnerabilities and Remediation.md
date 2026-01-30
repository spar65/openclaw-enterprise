# SPEC-SUPPLEMENT-1.0: Enhancements to Security Vulnerabilities and Remediation

**Supplement ID**: SPEC-SUPPLEMENT-1.0  
**References**: SPEC-ISSUES-1.0 (Security Vulnerabilities), SPEC-SOLUTION-1.0 (Security Vulnerability Remediation)  
**Version**: 1.0  
**Date Created**: January 30, 2026  
**Author**: Grok 4 (xAI)  
**Status**: Draft - Ready for Review  
**Purpose**: This supplement extends the original SPEC-1.0 documents without rewriting them, incorporating OpenClaw codebase specifics, enterprise integrations (MCP/Compsi), real-world breach insights (e.g., Aldridge/Cisco reports), and minor updates for alignment with goals (hardening, MCP access, ethical assessments). Changes are additive and reference original sections.

**Estimated Implementation Effort**: Medium (40-60 hours) – Primarily documentation integration with targeted code updates in `src/`.

---

## 1. Codebase Mapping

This section maps original issues/solutions to specific OpenClaw files/modules (from repo analysis). This aids targeted fixes and ensures enterprise-scale traceability.

| Original Issue/Solution                       | OpenClaw Files/Modules                                                                                                                                                                                                                                                                                                           | Notes/Gaps                                                                                                                                                   |
| --------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **1.1 Command Execution Attack Surface** (P0) | `src/process/child-process-bridge.ts`, `src/process/spawn-utils.ts`, `src/infra/ssh-tunnel.ts`, `src/infra/tailscale.ts`, `src/infra/restart.ts`, `src/daemon/launchd.ts`, `src/daemon/systemd.ts`, `src/daemon/schtasks.ts`, `src/agents/bash-process-registry.ts`, `src/browser/chrome.ts` (and ~71 more with static commands) | High-risk dynamic commands in `infra/` and `daemon/` – Tie to secure-exec layer. Gap: No explicit checks for elevated privileges (real-world breach vector). |
| **1.2 Missing CORS Configuration** (P2)       | `src/gateway/index.ts` (server setup)                                                                                                                                                                                                                                                                                            | No CORS middleware; add for Tailscale remote access.                                                                                                         |
| **1.3 Sensitive Data in Logs** (P1)           | `src/logging/` (all files), scattered in 784+ locations (e.g., `src/config/`, `src/gateway/`)                                                                                                                                                                                                                                    | Redaction partial; extend to MCP/Compsi logs (e.g., DB creds).                                                                                               |
| **1.4 innerHTML Usage** (P2)                  | Likely `src/markdown/` or `src/ui/` (2 instances)                                                                                                                                                                                                                                                                                | Sanitize for enterprise UI (e.g., A2UI canvas).                                                                                                              |
| **1.5 Environment Variable Exposure** (P2)    | `src/config/` (252 files), `.env.example`                                                                                                                                                                                                                                                                                        | Direct `process.env` accesses; centralize per SPEC-5.0.                                                                                                      |
| **1.6 Rate Limiting Gaps** (P1)               | `src/gateway/` (endpoints), `src/hooks/` (webhooks)                                                                                                                                                                                                                                                                              | Missing; critical for DoS in enterprise multi-instance setups.                                                                                               |

**Recommendation**: Update original audit scripts (e.g., `scripts/audit-exec.ts`) to scan these paths dynamically.

---

## 2. Enterprise Extensions

Extensions for multi-tenant support, MCP/Compsi integrations, and operational hardening. These build on original solutions without altering them.

### 2.1 Multi-Tenant Isolation

**Rationale**: Original focuses on single-user; enterprise needs org/user isolation (e.g., for sessions in MCP queries). Ties to SPEC-6.0 (sessions refactoring).

**Additions**:

- **Requirements**: Scope all state (e.g., sessions, creds) by `orgId` and `userId`. Prevent cross-tenant exec (CVSS impact: High).
- **Implementation**: Extend secure-exec in SPEC-SOLUTION-1.0 Section 1.1:

  ```typescript
  // src/sessions/index.ts (extend existing)
  interface Session {
    orgId: string; // New: Required for enterprise
    userId: string;
    // ... existing fields
  }

  // src/security/secure-exec.ts (extend secureExec function)
  function secureExec(
    command: string,
    options: ExecOptions,
    context: { orgId: string; userId: string },
  ) {
    // Original allowlist/validation...
    if (!isTenantIsolated(context.orgId)) {
      // New check
      throw new Error("Cross-tenant execution blocked");
    }
    // Proceed with exec...
  }
  ```

- **Testing**: Add multi-tenant tests to original checklist (e.g., Vitest for isolation breaches).

### 2.2 Credential Enhancements

**Rationale**: Original redaction good, but real-world infostealer attacks (Hudson Rock) require encryption at rest. Overlaps SPEC-7.0 (credentials).

**Additions**:

- **OS Keychain Integration**: Store sensitive creds (e.g., API keys, DB passwords for MCP).

  ```typescript
  // src/config/credentials.ts (new or extend)
  import keytar from "keytar"; // Add dep if not present (pnpm add keytar)

  export async function storeCredential(
    service: string,
    account: string,
    password: string,
  ): Promise<void> {
    await keytar.setPassword(service, account, password);
  }

  export async function getCredential(
    service: string,
    account: string,
  ): Promise<string | null> {
    return await keytar.getPassword(service, account);
  }

  // Usage example (e.g., for MCP DB creds in src/mcp/config.ts)
  await storeCredential(
    "openclaw-mcp",
    "db-prod",
    process.env.DB_PASSWORD || "",
  );
  const dbPass = await getCredential("openclaw-mcp", "db-prod");
  ```

- **Rotation Tracking**: Add alerts for keys >90 days (per SPEC-7.0).
- **MCP/Compsi Specific**: Encrypt health check keys (`COMPSI_HEALTH_CHECK_KEY`) and MCP shared keys.

### 2.3 MCP/Compsi Ties

**Rationale**: Secure enterprise integrations; original doesn't cover.

**Additions**:

- **MCP Security**: Audit all MCP calls (18 tools) in `src/mcp/handlers/`. Extend audit logging (SPEC-SOLUTION-1.0 Section 1.3).
- **Compsi Gating**: Block AI/MCP access if assessment fails (tie to `src/gateway/gate.ts`).
  ```typescript
  // src/gateway/gate.ts (extend from Compsi impl)
  async function assessmentGate(req: Request, context: { userId: string }) {
    const status = await compsiStateMachine.getStatus(context.userId);
    if (status !== "PASSED") {
      throw new Error("Ethical assessment required"); // Block MCP/AI
    }
    // Proceed...
  }
  ```
- **CVSS Adjustment**: Add "MCP Data Leak" risk (9.8 → 4.2 post-fix).

---

## 3. Deployment Hardening

**Rationale**: Bridges to SPEC-8.0; addresses Aldridge's exposed panels (1,862 instances). Original is code-focused.

**Additions**:

- **Default Localhost Binding**: Prevent public exposure.
  ```typescript
  // src/gateway/index.ts (update server setup)
  import { app } from "./app"; // Assuming Hono or Express-like
  const bindHost = process.env.BIND_HOST || "127.0.0.1"; // Default local
  app.listen({ host: bindHost, port: process.env.PORT || 3000 });
  ```
- **Mandatory Auth**: Require JWT/API keys for endpoints (extend SPEC-SOLUTION-1.0 Section 1.2).
- **Runbook**: Add to original rollback checklist: "Verify bindHost in production logs."

---

## 4. Updated Matrices

Refresh originals with enterprise context.

**Updated Risk Matrix** (Extends original):

| Issue                 | Likelihood | Impact   | Risk Score  | Priority | Enterprise Note               |
| --------------------- | ---------- | -------- | ----------- | -------- | ----------------------------- |
| 1.1 Command Execution | Medium     | Critical | High        | P0       | MCP handlers add surface      |
| 1.2 Missing CORS      | Low        | Medium   | Low         | P2       | Tailscale remote increases    |
| 1.3 Sensitive Logs    | Medium     | High     | Medium-High | P1       | Include MCP/Compsi audits     |
| 1.4 innerHTML         | Low        | Medium   | Low         | P2       | A2UI canvas exposure          |
| 1.5 Env Variables     | Medium     | Medium   | Medium      | P2       | Multi-tenant scoping          |
| 1.6 Rate Limiting     | High       | Medium   | Medium-High | P1       | Distributed (Redis) for scale |

**Updated Success Criteria** (Extends original):

- Security: 100% creds encrypted (new).
- Functionality: All MCP tools audited (new).
- Operations: Default localhost binding verified (new).

---

## 5. Testing Additions

Extend original test suites:

- **Multi-Tenant**: Isolation tests in `test/sessions.test.ts`.
- **Credential**: Keychain mocks in `test/config.test.ts`.
- **Integration**: MCP/Compsi end-to-end in `test/integration.test.ts`.

---

## Change Log

| Version | Date       | Changes                      |
| ------- | ---------- | ---------------------------- |
| 1.0     | 2026-01-30 | Initial supplement creation. |

---

**Next Steps**: Integrate into codebase (e.g., via PR). Review for 2.0 supplement.  
**Document Status**: Draft – Implement after approval.

_(Save this as a .md file and import into Word if needed, or use an online converter like Pandoc for .docx.)_
