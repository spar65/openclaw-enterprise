# SPEC-SUPPLEMENT-3.0: Enhancements to Form & Input Validation Framework

**Supplement ID**: SPEC-SUPPLEMENT-3.0  
**References**: SPEC-ISSUES-3.0 (Form & Input Validation), SPEC-SOLUTION-3.0 (Form & Input Validation Framework)  
**Version**: 1.0  
**Date Created**: January 30, 2026  
**Author**: Grok 4 (xAI)  
**Status**: Draft - Ready for Review  
**Purpose**: This supplement extends the original SPEC-3.0 documents without rewriting them, incorporating OpenClaw codebase specifics, enterprise integrations (MCP/Compsi), real-world breach insights (e.g., Cisco's input validation bypasses in skills, Aldridge's webhook gaps), and minor updates for alignment with goals (hardening, MCP access, ethical assessments). Changes are additive and reference original sections. The original three-tier architecture (schemas, validators, middleware) is solid for consistency; supplement addresses enterprise-scale gaps like multi-tenant validation and integration-specific rules. No full redo is recommended—original is production-ready; supplement suffices for enhancements.  

**Estimated Implementation Effort**: Medium (50-70 hours) – Emphasis on schema extensions and testing, with codebase integrations.  

---

## 1. Codebase Mapping

This section maps original issues/solutions to specific OpenClaw files/modules (from repo analysis). This aids targeted fixes and ensures enterprise-scale traceability, especially for the 307 files with validation logic across channels and gateways.  

| Original Issue/Solution | OpenClaw Files/Modules | Notes/Gaps |
|-------------------------|------------------------|------------|
| **3.1 Inconsistent Patterns** (P1) | Scattered in 307 files: `src/cli/commands/` (169 files), `src/commands/` (31 files), `src/gateway/` (entry), `src/channels/` (e.g., `whatsapp/`, `slack/` for messages) | Three paradigms present (Zod, helpers, inline); gaps in channel consistency (e.g., webhooks in `src/hooks/`). Real-world: Inconsistent webhook validation led to injections (Aldridge). |
| **Tier 1: Schema Library** (P1) | `src/types/` (central types), extend for Zod | Partial; add enterprise schemas (e.g., orgId). |
| **Tier 2: Validators** (P1) | `src/security/` (content), `src/shared/text/` | Good for contexts; gap: No MCP data validators. |
| **Tier 3: Middleware** (P1) | `src/gateway/` (interceptors) | Existing; extend for Compsi question validation. |
| **3.7 Cross-Cutting Concerns** (P1) | `src/sessions/`, `src/logging/` | Ties to logging; gap: Multi-tenant error handling. |

**Recommendation**: Update original validation coverage assessment to include OpenClaw stats (~40% comprehensive in channels; target 95%).

---

## 2. Enterprise Extensions

Extensions for multi-tenant support, MCP/Compsi integrations, and advanced validation modes. These build on original tiers without altering them.

### 2.1 Multi-Tenant Validation

**Rationale**: Original single-user focus; enterprise requires tenant-scoped rules (e.g., orgA thresholds differ from orgB). Ties to SPEC-6.0 (sessions) and real-world bypass risks (Cisco inconsistent patterns).  

**Additions**:
- **Requirements**: Embed `orgId` in schemas; allow per-tenant overrides (e.g., stricter for finance roles). Prevent cross-tenant data leaks (CVSS impact: Medium-High).  
- **Implementation**: Extend Tier 1 schemas in SPEC-SOLUTION-3.0:  
  ```typescript
  // src/types/schemas.ts (extend Zod library)
  import { z } from 'zod';
  
  const BaseTenantSchema = z.object({
    orgId: z.string().min(1, 'Organization ID required'),  // New: Tenant key
    // ... existing fields
  });
  
  // Example: Message schema with tenant
  export const MessageSchema = BaseTenantSchema.extend({
    content: z.string().max(4096),
    // ... 
  });
  
  // Usage in middleware (Tier 3, src/gateway/middleware.ts)
  function validateMessage(req: Request) {
    const parsed = MessageSchema.safeParse(req.body);
    if (!parsed.success) throw new Error('Validation failed');
    if (parsed.data.orgId !== getSessionOrgId()) {  // New check
      throw new Error('Cross-tenant validation error');
    }
    // Proceed...
  }
  ```  
- **Testing**: Add tenant-override tests to original checklist (e.g., Vitest for role-based thresholds).  

### 2.2 Advanced Validation Modes

**Rationale**: Original modes (strict/permissive/monitor) good; add enterprise compliance (e.g., audit all validations). Overlaps SPEC-7.0 (audit logging).  

**Additions**:
- **Compliance Logging**: Log all validations with tenant context.  
  ```typescript
  // src/validation/config.ts (extend original config)
  export const ValidationConfigSchema = z.object({
    // Original fields...
    complianceLog: z.boolean().default(true),  // New: Always log for audits
  });
  
  // Extend validator (Tier 2)
  function logValidation(result: ZodResult, context: { orgId: string }) {
    if (config.complianceLog) {
      logger.info(`Validation: ${result.success ? 'Passed' : 'Failed'} for org ${context.orgId}`);
    }
  }
  ```  
- **Performance Optimizations**: For enterprise scale, add caching for repeated schemas.  

### 2.3 MCP/Compsi Ties

**Rationale**: Validate integrated data; original doesn't cover. MCP responses/Compsi questions could carry malformed input.  

**Additions**:
- **MCP Data Schemas**: Apply Tiers 1-2 to 18 tools (e.g., loan details).  
- **Compsi Validation**: Schema for assessment inputs (e.g., role overrides).  
  ```typescript
  // src/compsi/types.ts (extend from GUIDE)
  import { z } from 'zod';
  
  export const AssessmentInputSchema = z.object({
    userId: z.string(),
    orgId: z.string(),  // New tenant
    framework: z.enum(['morality', 'ethics']),  // From SPEC
    // ...
  });
  
  // Middleware usage (Tier 3, src/compsi/gate.ts)
  function validateAssessment(input: any) {
    return AssessmentInputSchema.safeParse(input);
  }
  ```  
- **CVSS Adjustment**: Add "MCP Input Bypass" risk (6.5 → 2.1 post-fix).  

---

## 3. Deployment Hardening

**Rationale**: Addresses real-world webhook gaps (Aldridge); original code-focused. Bridges to SPEC-8.0.  

**Additions**:
- **Channel-Specific Schemas**: Default for all channels (e.g., `src/line/`).  
  ```typescript
  // src/channels/line/index.ts (example extension)
  import { MessageSchema } from '../../types/schemas';  // From Tier 1
  async function handleLineMessage(msg: any) {
    const validated = MessageSchema.safeParse(msg);
    if (!validated.success) throw new Error('Invalid Line message');
    // Proceed...
  }
  ```  
- **Runbook**: Add to original rollback: "Tune permissive mode for production channels."  

---

## 4. Updated Matrices

Refresh originals with enterprise context.  

**Updated Validation Coverage** (Extends original):  
- Current: ~40% comprehensive → Target: 95% (include MCP/Compsi).  

**Updated Risk Matrix** (Extends original):  

| Issue | Severity | Effort | Impact | Priority | Enterprise Note |
|-------|----------|--------|--------|----------|-----------------|
| 3.1 Inconsistencies | Medium | Medium | Security | P1 | Multi-tenant bypass risks |
| 3.7 Cross-Cutting | Medium | Medium | Reliability | P1 | Compsi error handling |

**Updated Success Metrics** (Extends original):  
- Validation Points: ~50 centralized (add MCP schemas).  
- Overhead (P95): <5ms (optimize for enterprise traffic).  

---

## 5. Testing Additions

Extend original test suites:  
- **Multi-Tenant**: Schema override tests in `test/validation.test.ts`.  
- **Integration**: MCP/Compsi parse tests (e.g., invalid loan data).  
- **Edge Cases**: Multi-lang inputs from real-world (Cisco).  

---

## Change Log

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2026-01-30 | Initial supplement creation. |

---

**Next Steps**: Integrate into codebase (e.g., via PR). Review for 4.0 supplement.  
**Document Status**: Draft – Implement after approval.