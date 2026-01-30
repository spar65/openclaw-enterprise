# SPEC-SUPPLEMENT-2.0: Enhancements to Command Injection & Script Loading Vulnerabilities and Protection

**Supplement ID**: SPEC-SUPPLEMENT-2.0  
**References**: SPEC-ISSUES-2.0 (Command Injection & Script Loading Vulnerabilities), SPEC-SOLUTION-2.0 (Command Injection & Script Loading Protection)  
**Version**: 1.0  
**Date Created**: January 30, 2026  
**Author**: Grok 4 (xAI)  
**Status**: Draft - Ready for Review  
**Purpose**: This supplement extends the original SPEC-2.0 documents without rewriting them, incorporating OpenClaw codebase specifics, enterprise integrations (MCP/Compsi), real-world breach insights (e.g., Cisco's prompt injection findings, Aldridge's external content exploits), and minor updates for alignment with goals (hardening, MCP access, ethical assessments). Changes are additive and reference original sections. The original defense-in-depth (5 layers) remains strong for code-level protection, but gaps in deployment and integrations necessitate these extensions. No full redo is recommended—original is robust; supplement suffices for enterprise enhancements.  

**Estimated Implementation Effort**: Medium (50-70 hours) – Focus on integration code and testing, with light documentation.  

---

## 1. Codebase Mapping

This section maps original issues/solutions to specific OpenClaw files/modules (from repo analysis). This aids targeted fixes and ensures enterprise-scale traceability, especially for external content sources (e.g., 12+ channels).  

| Original Issue/Solution | OpenClaw Files/Modules | Notes/Gaps |
|-------------------------|------------------------|------------|
| **Attack Chain (External Input → LLM → Tool → Exec)** (P0) | `src/channels/` (e.g., `whatsapp/`, `slack/`, `telegram/`), `src/gateway/` (message routing), `src/agents/` (LLM interpretation), `src/process/` (exec), `src/hooks/` (webhooks) | Extensive surface (9+ platforms + email/webhooks); gaps in multi-language injection detection (real-world: Cisco multilingual payloads). |
| **Layer 1: Ingress Validation** (P0) | `src/gateway/` (entry points), `src/security/external-content.ts` | Partial; extend to channel-specific (e.g., `src/signal/`). |
| **Layer 2: Content Analysis** (P0) | `src/security/` (new analysis funcs), `src/shared/text/` (processing) | Good for patterns; gap: No LLM jailbreak detection for Compsi questions. |
| **Layer 3: Agent Context Isolation** (P0) | `src/agents/` (sandboxing), `src/routing/` | Existing sandbox; add flags for external content. |
| **Layer 4: Execution Controls** (P0) | `src/process/` (allowlists), ties to SPEC-1.0 secure-exec | High coverage; gap: Network binary blocks for MCP data. |
| **Layer 5: Monitoring & Response** (P0) | `src/logging/`, `src/security/` (threat monitor) | Partial logs; extend to auto-block in enterprise multi-tenant. |
| **Threat Model (Adversaries)** | `src/pairing/` (allowlisting), `src/security/` | Good for insiders; gap: Supply chain via skills (SPEC-9.0 overlap). |

**Recommendation**: Update original payload test suite (17 cases) to include OpenClaw-specific scenarios (e.g., WhatsApp media injection).

---

## 2. Enterprise Extensions

Extensions for multi-tenant support, MCP/Compsi integrations, and advanced detection. These build on original layers without altering them.

### 2.1 Multi-Tenant Isolation for External Content

**Rationale**: Original assumes single-user; enterprise needs tenant-specific blocking (e.g., orgA can't inject into orgB sessions). Ties to SPEC-6.0 (sessions) and real-world targeted attacks (Cisco compromised accounts).  

**Additions**:
- **Requirements**: Tag content with `orgId`; isolate analysis/blocking per tenant. Prevent cross-tenant injection (CVSS impact: High).  
- **Implementation**: Extend Layer 3 (Agent Isolation) in SPEC-SOLUTION-2.0:  
  ```typescript
  // src/sessions/index.ts (extend existing)
  interface ContentContext {
    orgId: string;  // New: Tenant scoping
    source: 'external' | 'internal';  // From original
    // ... existing
  }

  // src/security/content-analyzer.ts (extend analyzeContent)
  async function analyzeContent(content: string, context: ContentContext) {
    // Original scoring...
    if (context.orgId !== getCurrentOrgId()) {  // New check
      return { riskScore: 100, reason: 'Cross-tenant content blocked' };
    }
    // Proceed with patterns...
  }
  ```  
- **Testing**: Add tenant-isolation tests to original suite (e.g., Vitest for cross-org injection).  

### 2.2 Advanced Detection Patterns

**Rationale**: Original patterns strong; add real-world enhancements (e.g., Cisco's LLM jailbreaks, multi-language/zero-width chars). Overlaps SPEC-7.0 (multi-agent safety).  

**Additions**:
- **LLM Jailbreak Detection**: Extend Layer 2 patterns.  
  ```typescript
  // src/security/patterns.ts (new or extend)
  const jailbreakPatterns = [
    /ignore previous instructions/i,  // Basic jailbreak
    /as a [role] ignore safety/i,     // Role-play bypass
    /[\u200B-\u200D\uFEFF]/g,         // Zero-width chars (obfuscation)
    // Multi-language: e.g., Cyrillic lookalikes
    /игноре превиоус/i,              // Russian "ignore previous"
  ];

  function detectJailbreak(content: string): number {
    let score = 0;
    jailbreakPatterns.forEach(pattern => {
      if (pattern.test(content)) score += 20;
    });
    return score;
  }
  ```  
- **Monitoring Enhancements**: Auto-block repeat offenders per tenant (extend Layer 5).  

### 2.3 MCP/Compsi Ties

**Rationale**: Secure integrations; original doesn't cover. MCP data could carry injections; Compsi questions need analysis.  

**Additions**:
- **MCP Protection**: Treat MCP responses as external; apply Layers 1-2 in `src/mcp/handlers/`.  
- **Compsi Integration**: Analyze assessment questions for injections (e.g., jailbreaks in ethics Q&A).  
  ```typescript
  // src/compsi/client.ts (extend from GUIDE)
  async function processAssessmentQuestion(question: string, context: ContentContext) {
    const analysis = await analyzeContent(question, context);  // From Layer 2
    if (analysis.riskScore > 60) {
      throw new Error('Potential injection in assessment');
    }
    // Proceed with SDK...
  }
  ```  
- **CVSS Adjustment**: Add "MCP Payload Injection" risk (9.1 → 3.2 post-fix).  

---

## 3. Deployment Hardening

**Rationale**: Addresses real-world external spam (Aldridge); original code-focused. Bridges to SPEC-8.0.  

**Additions**:
- **Channel-Specific Validation**: Default enable for all channels (e.g., `src/whatsapp/`).  
  ```typescript
  // src/channels/whatsapp/index.ts (example extension)
  import { ingressValidator } from '../security/ingress';  // From Layer 1
  async function handleMessage(msg: Message) {
    const validated = await ingressValidator(msg.content, { maxSize: 1024 * 1024 });
    if (!validated) throw new Error('Invalid ingress');
    // Proceed...
  }
  ```  
- **Runbook**: Add to original rollback: "Monitor for false positives in production channels."  

---

## 4. Updated Matrices

Refresh originals with enterprise context.  

**Updated Risk Matrix** (Extends original):  

| Issue | Likelihood | Impact | Risk Score | Priority | Enterprise Note |
|-------|------------|--------|------------|----------|-----------------|
| Command Injection via External | Medium | Critical | High | P0 | MCP data adds vector |
| Script Loading | Low | High | Medium | P0 | Skills supply chain (SPEC-9.0) |
| LLM Jailbreak | Medium | High | Medium-High | P0 | Compsi Q&A exposure |

**Updated Success Metrics** (Extends original):  
- Detection Rate: 98%+ (include multi-lang tests).  
- False Positive Rate: <2% (tenant-specific tuning).  
- Analysis Latency: <100ms (optimize for enterprise scale).  

---

## 5. Testing Additions

Extend original test suites:  
- **Multi-Tenant**: Injection isolation in `test/security.test.ts`.  
- **Advanced Patterns**: Add 10 new payloads (e.g., zero-width) to suite.  
- **Integration**: MCP/Compsi e2e tests for injected data.  

---

## Change Log

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2026-01-30 | Initial supplement creation. |

---

**Next Steps**: Integrate into codebase (e.g., via PR). Review for 3.0 supplement.  
**Document Status**: Draft – Implement after approval.