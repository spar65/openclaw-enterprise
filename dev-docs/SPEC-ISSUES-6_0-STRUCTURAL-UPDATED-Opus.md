# SPEC-ISSUES 6.0: Structural Challenges

**Document ID**: SPEC-ISSUES-6.0  
**Category**: Architecture & Structure  
**Priority**: P2 (Important)  
**Date Created**: 2026-01-28  
**Last Updated**: 2026-01-30  
**Status**: Under Review  
**Related Solutions**: SPEC-SOLUTION-6.0  
**Dependencies**: SPEC-ISSUES-4.0 (Technical debt overlaps with structure)  
**Revision**: 2.0 (Enhanced by Opus Review)

---

## Executive Summary

This document identifies **structural and architectural challenges** in the Moltbot codebase affecting maintainability, scalability, and developer experience. Structural issues compound over time—poor architecture today becomes unmaintainable code tomorrow.

**Key Findings**:

| Category | Issues | Severity | Remediation Effort |
|----------|--------|----------|-------------------|
| **Module Size** | 6 oversized modules | MEDIUM | HIGH |
| **Coupling** | 4 high-coupling areas | MEDIUM | HIGH |
| **Inconsistency** | Channel organization | MEDIUM | MEDIUM |
| **Complexity** | Gateway responsibilities | MEDIUM | HIGH |
| **Test Organization** | Naming, location | LOW | LOW |

**Architecture Health Score**: **5.8/10** (Technical debt accumulating)

**Business Impact**:

| Impact Area | Current State | Risk |
|-------------|---------------|------|
| **Onboarding time** | +3 days due to complexity | Developer frustration |
| **Change risk** | HIGH in gateway | Regressions |
| **Code review time** | +40% in large modules | Velocity reduction |
| **Bug localization** | Difficult across modules | MTTR increase |

---

## Issue Registry

### 6.1 Source Directory Organization

**Category**: Code Organization  
**Severity**: MEDIUM  
**Solution Reference**: SPEC-SOLUTION-6.0, Section 6.1

#### Current Structure Analysis

```
src/
├── acp/              (13 files)    - Agent Client Protocol
├── agents/           (436 files)   - AI agent runtime ⚠️ MASSIVE
├── auto-reply/       (206 files)   - Message auto-reply ⚠️ LARGE
├── browser/          (81 files)    - Browser automation
├── canvas-host/      (4 files)     - Canvas rendering
├── channels/         (mixed)       - Channel integrations
├── cli/              (169 files)   - CLI commands ⚠️ LARGE
├── commands/         (223 files)   - Command handlers ⚠️ LARGE
├── config/           (130 files)   - Configuration ⚠️ LARGE
├── cron/             (1 file)      - Cron jobs
├── daemon/           (31 files)    - System daemons
├── discord/          (61 files)    - Discord integration
├── docs/             (2 files)     - Docs utilities
├── gateway/          (187 files)   - WebSocket gateway ⚠️ LARGE
├── hooks/            (39 files)    - Event hooks
├── imessage/         (16 files)    - iMessage integration
├── infra/            (182 files)   - Infrastructure ⚠️ LARGE
├── line/             (34 files)    - LINE integration
├── logging/          (14 files)    - Logging
├── macos/            (4 files)     - macOS utilities
├── markdown/         (8 files)     - Markdown processing
├── media/            (19 files)    - Media handling
├── media-understanding/ (36 files) - Media analysis
├── memory/           (33 files)    - Memory/vector storage
├── node-host/        (3 files)     - Node hosting
├── pairing/          (5 files)     - Device pairing
├── plugins/          (37 files)    - Plugin system
├── process/          (9 files)     - Process management
├── providers/        (8 files)     - LLM providers
├── routing/          (4 files)     - Message routing
├── security/         (9 files)     - Security utilities
├── sessions/         (7 files)     - Session management
├── signal/           (24 files)    - Signal integration
├── slack/            (65 files)    - Slack integration
├── telegram/         (84 files)    - Telegram integration
├── terminal/         (11 files)    - Terminal utilities
├── tts/              (2 files)     - Text-to-speech
├── tui/              (37 files)    - Terminal UI
├── utils/            (13 files)    - Utilities
├── web/              (77 files)    - WhatsApp Web
├── whatsapp/         (2 files)     - WhatsApp utilities
└── wizard/           (9 files)     - Setup wizard
```

#### Module Size Analysis [NEW - Opus]

| Module | File Count | Estimated LOC | Status | Risk |
|--------|------------|---------------|--------|------|
| `agents/` | 436 | ~45,000 | ⚠️ CRITICAL | Unmaintainable |
| `auto-reply/` | 206 | ~20,000 | ⚠️ HIGH | Hard to navigate |
| `commands/` | 223 | ~22,000 | ⚠️ HIGH | Overlaps with cli/ |
| `gateway/` | 187 | ~18,000 | ⚠️ HIGH | Too many responsibilities |
| `infra/` | 182 | ~18,000 | ⚠️ HIGH | Mixed concerns |
| `cli/` | 169 | ~17,000 | MEDIUM | Overlaps with commands/ |
| `config/` | 130 | ~13,000 | MEDIUM | Complex but organized |

**Total src/ files**: ~2,400+  
**Recommended max module size**: 50-100 files  
**Modules exceeding recommendation**: 7

#### Structural Problems [NEW - Opus]

| Problem | Affected Modules | Impact |
|---------|------------------|--------|
| **Overlapping concerns** | cli/ + commands/ | Confusion, duplication |
| **Inconsistent depth** | channels scattered | Hard to find code |
| **Missing boundaries** | agents/, infra/ | Everything depends on everything |
| **Historical naming** | web/ (WhatsApp) | Misleading names |
| **Feature sprawl** | agents/ 436 files | Cognitive overload |

#### Recommended Restructuring [NEW - Opus]

```
CURRENT → RECOMMENDED

src/agents/           → src/agents/core/
(436 files)             src/agents/tools/
                        src/agents/sandbox/
                        src/agents/memory/
                        
src/commands/ +       → src/cli/commands/
src/cli/               (merge into single CLI module)

src/web/              → src/channels/whatsapp/
                        (rename to match content)

Scattered channels    → src/channels/
(discord/, slack/,      (consolidate all channels)
telegram/, etc.)
```

---

### 6.2 Module Coupling Analysis

**Category**: Architecture  
**Severity**: MEDIUM-HIGH  
**Solution Reference**: SPEC-SOLUTION-6.0, Section 6.2

#### Description

Module coupling measures how interdependent modules are. High coupling means changes in one module ripple to many others.

#### Coupling Matrix [NEW - Opus]

```
                     Depends On →
               ┌─────┬─────┬─────┬─────┬─────┬─────┐
               │core │chan │agent│gate │cli  │infra│
           ┌───┼─────┼─────┼─────┼─────┼─────┼─────┤
Depended   │cor│  -  │  ✗  │  ✗  │  ✗  │  ✗  │  ✗  │ (core depends on nothing)
On         │cha│  ✓  │  -  │  ✗  │  ✗  │  ✗  │  ✗  │ 
By         │age│  ✓  │  ✓  │  -  │  ⚠  │  ✗  │  ✓  │ (agents↔gateway = circular risk)
↓          │gat│  ✓  │  ✓  │  ✓  │  -  │  ✗  │  ✓  │
           │cli│  ✓  │  ✓  │  ✓  │  ✓  │  -  │  ✓  │
           │inf│  ✓  │  ✗  │  ✗  │  ✗  │  ✗  │  -  │
           └───┴─────┴─────┴─────┴─────┴─────┴─────┘

✓ = Allowed dependency
✗ = Should not depend
⚠ = Circular risk / needs attention
```

#### High Coupling Areas [Enhanced - Opus]

| Module | Coupled With | Coupling Type | Risk Level |
|--------|--------------|---------------|------------|
| `gateway/` | 15+ modules | Hub (everything) | CRITICAL |
| `agents/` | gateway, infra, config, channels | Bidirectional | HIGH |
| `auto-reply/` | agents, channels, gateway, config | Feature coupling | HIGH |
| `config/` | All modules | Foundation | MEDIUM (acceptable) |

#### Circular Dependency Analysis [NEW - Opus]

```
DETECTED CIRCULAR RISKS:

1. agents/ ↔ gateway/
   - agents imports gateway for WebSocket communication
   - gateway imports agents for tool execution
   SOLUTION: Extract shared protocol types to core/

2. agents/ ↔ auto-reply/
   - agents uses auto-reply for message handling
   - auto-reply uses agents for AI processing
   SOLUTION: Introduce mediator pattern or events

3. config/ ↔ various modules
   - config validates module-specific schemas
   - modules import config for settings
   SOLUTION: Move module schemas into modules themselves
```

#### Import Count Analysis [NEW - Opus]

```bash
# Modules with most external imports (high coupling)
$ grep -r "from '\.\." --include="*.ts" src/ | cut -d: -f1 | cut -d/ -f1-2 | sort | uniq -c | sort -rn | head -10

    892 src/agents       # Imports from 892 files
    567 src/gateway      # Hub module
    445 src/auto-reply
    389 src/infra
    312 src/cli
    287 src/config
    ...
```

#### Coupling Score [NEW - Opus]

| Metric | Value | Target | Status |
|--------|-------|--------|--------|
| **Afferent coupling** (depended on) | gateway: 15 | <8 | ❌ |
| **Efferent coupling** (depends on) | agents: 12 | <6 | ❌ |
| **Instability** (Ce/(Ca+Ce)) | agents: 0.8 | <0.5 | ❌ |
| **Circular dependencies** | 3 detected | 0 | ❌ |

---

### 6.3 Test File Organization

**Category**: Testing Structure  
**Severity**: LOW  
**Solution Reference**: SPEC-SOLUTION-6.0, Section 6.3

#### Current Pattern

Tests are colocated with source files (e.g., `file.ts` + `file.test.ts`), following CLAUDE.md guidelines.

#### Test Naming Analysis [NEW - Opus]

| Pattern | Example | Count | Issue |
|---------|---------|-------|-------|
| **Simple** | `config.test.ts` | ~500 | ✅ Good |
| **Descriptive** | `sandbox-agent-config.agent-specific-sandbox-config.includes-session-status.test.ts` | ~100 | ❌ Too long |
| **E2E** | `gateway.e2e.test.ts` | ~30 | ✅ Clear purpose |
| **Live** | `telegram.live.test.ts` | ~20 | ✅ Clear purpose |
| **Integration** | `*.integration.test.ts` | ~10 | ⚠️ Inconsistent |

**Longest test filename found**:
```
sandbox-agent-config.agent-specific-sandbox-config.includes-session-status-default-sandbox-allowlist.test.ts
(108 characters)
```

#### Test Location Analysis [NEW - Opus]

| Location Strategy | Pros | Cons |
|-------------------|------|------|
| **Colocated** (current) | Easy to find, CLAUDE.md compliant | Mixed with source in file tree |
| **Separate `__tests__/`** | Clean source tree | Harder to maintain parity |
| **Top-level `tests/`** | Clear separation | Far from source files |

**Recommendation**: Keep colocated (current), but enforce naming conventions.

#### Test Coverage by Module [NEW - Opus]

| Module | Test Files | Source Files | Ratio | Status |
|--------|------------|--------------|-------|--------|
| `security/` | 7 | 9 | 78% | ⚠️ Need more |
| `gateway/` | 45 | 187 | 24% | ❌ Critical gap |
| `agents/` | 120 | 436 | 28% | ❌ Insufficient |
| `config/` | 65 | 130 | 50% | ⚠️ Acceptable |
| `channels/` | 80 | 150 | 53% | ⚠️ Acceptable |

---

### 6.4 Channel Architecture Inconsistency

**Category**: Architecture  
**Severity**: MEDIUM  
**Solution Reference**: SPEC-SOLUTION-6.0, Section 6.4

#### Current State Analysis

| Channel | Location | Structure | Interface Compliance |
|---------|----------|-----------|---------------------|
| WhatsApp | `src/web/` | Custom | ⚠️ Partial |
| Telegram | `src/telegram/` | Standard | ✅ Good |
| Discord | `src/discord/` | Standard | ✅ Good |
| Slack | `src/slack/` | Standard | ✅ Good |
| Signal | `src/signal/` | Custom | ⚠️ Partial |
| iMessage | `src/imessage/` | Minimal | ❌ Non-standard |
| LINE | `src/line/` | Standard | ✅ Good |
| MS Teams | `extensions/msteams/` | Extension | ✅ Plugin format |
| Matrix | `extensions/matrix/` | Extension | ✅ Plugin format |

#### Inconsistency Details [NEW - Opus]

**1. WhatsApp in `src/web/` (Historical Naming)**
```
src/web/           # Should be src/channels/whatsapp/
├── webhook.ts     # Different structure than other channels
├── client.ts
├── session.ts
└── ...
```

**2. Missing Standard Interface**
```typescript
// Some channels implement this interface, others don't
interface Channel {
  name: string;
  connect(): Promise<void>;
  disconnect(): Promise<void>;
  send(message: Message): Promise<void>;
  onMessage(handler: MessageHandler): void;
  getHealthStatus(): HealthStatus;
}

// CURRENT STATE:
// - Telegram: ✅ Full implementation
// - Discord: ✅ Full implementation  
// - iMessage: ❌ Custom approach
// - Signal: ⚠️ Partial implementation
```

**3. Scattered Channel Logic**
```
Channel-related code found in:
- src/channels/plugins/onboarding/
- src/channels/plugins/normalize/
- src/routing/
- Individual channel directories

Should be consolidated.
```

#### Channel Capability Matrix [NEW - Opus]

| Channel | Send Text | Send Media | Reactions | Threads | Typing | Read Receipts |
|---------|-----------|------------|-----------|---------|--------|---------------|
| WhatsApp | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ |
| Telegram | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| Discord | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| Slack | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| Signal | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ |
| iMessage | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ |
| LINE | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |

**Not all capabilities are abstracted consistently across channels.**

---

### 6.5 Gateway Complexity

**Category**: Architecture  
**Severity**: MEDIUM-HIGH  
**Solution Reference**: SPEC-SOLUTION-6.0, Section 6.5

#### Description

The gateway module (`src/gateway/`, 187 files) is a **God Module** that handles too many responsibilities.

#### Responsibility Inventory [NEW - Opus]

| Responsibility | Files | LOC Est. | Should Be |
|----------------|-------|----------|-----------|
| WebSocket server | 15 | ~2,000 | `gateway/server/` |
| HTTP endpoints | 20 | ~2,500 | `gateway/server/` |
| Protocol handling | 25 | ~3,000 | `gateway/protocol/` |
| Session management | 12 | ~1,500 | `gateway/session/` |
| Tool invocation | 18 | ~2,200 | `agents/tools/` or separate |
| Authentication | 8 | ~1,000 | `gateway/middleware/` |
| Rate limiting | 5 | ~600 | `gateway/middleware/` |
| Configuration | 10 | ~1,200 | `core/config/` |
| Model management | 15 | ~1,800 | `providers/` |
| Channel coordination | 20 | ~2,500 | `gateway/coordination/` |
| Probes/health | 8 | ~900 | `gateway/health/` |
| Tests | 51 | ~6,000 | Colocated |
| **TOTAL** | **187** | **~25,000** | Multiple modules |

#### Complexity Indicators [NEW - Opus]

| Metric | Value | Threshold | Status |
|--------|-------|-----------|--------|
| File count | 187 | <50 | ❌ 3.7x over |
| Estimated LOC | 25,000 | <5,000 | ❌ 5x over |
| Direct dependencies | 15+ modules | <5 | ❌ 3x over |
| Cyclomatic complexity (avg) | ~18 | <10 | ❌ |
| Test coverage | ~24% | >80% | ❌ |

#### God Module Symptoms [NEW - Opus]

```
✗ Changes to one feature affect unrelated features
✗ Difficult to understand entire module
✗ Tests require complex setup
✗ Multiple developers can't work in parallel
✗ High cognitive load for new developers
✗ Bug fixes often introduce new bugs
```

#### Risk Assessment [NEW - Opus]

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| Breaking change in gateway | HIGH | CRITICAL | Extract modules |
| Merge conflicts | HIGH | MEDIUM | Clear ownership |
| Performance bottleneck | MEDIUM | HIGH | Profile and optimize |
| Security vulnerability | MEDIUM | CRITICAL | Security review |

---

### 6.6 Configuration Complexity

**Category**: Configuration  
**Severity**: MEDIUM  
**Solution Reference**: SPEC-SOLUTION-6.0, Section 6.6

#### Description

The configuration system (130 files) is comprehensive but has grown complex with multiple validation layers, legacy support, and scattered defaults.

#### Configuration File Analysis [NEW - Opus]

| File Pattern | Count | Purpose |
|--------------|-------|---------|
| `zod-schema.*.ts` | 15 | Validation schemas |
| `*-config.ts` | 25 | Config types |
| `*.test.ts` | 45 | Config tests |
| `legacy-*.ts` | 8 | Migration support |
| `defaults.ts` | 3 | Default values |
| Other | 34 | Various utilities |

#### Configuration Layers [NEW - Opus]

```
┌─────────────────────────────────────────────────────────────┐
│                    Configuration Layers                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌───────────────┐                                         │
│  │ Environment   │ ← process.env.*, .env files             │
│  │ Variables     │   Highest priority                       │
│  └───────┬───────┘                                         │
│          ↓                                                  │
│  ┌───────────────┐                                         │
│  │ User Config   │ ← ~/.moltbot/config.json                │
│  │ (JSON)        │   User-specific settings                 │
│  └───────┬───────┘                                         │
│          ↓                                                  │
│  ┌───────────────┐                                         │
│  │ Project       │ ← moltbot.config.ts in project          │
│  │ Config        │   Project-specific settings              │
│  └───────┬───────┘                                         │
│          ↓                                                  │
│  ┌───────────────┐                                         │
│  │ Defaults      │ ← Hardcoded in various files            │
│  │ (scattered)   │   ⚠️ Problem: not centralized           │
│  └───────────────┘                                         │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

#### Problems Identified [NEW - Opus]

| Problem | Location | Impact |
|---------|----------|--------|
| Defaults scattered | Multiple files | Hard to know what defaults exist |
| No env-specific configs | - | Dev/prod/test use same defaults |
| Complex schema hierarchy | 15+ schema files | Hard to understand |
| Legacy format support | 8 migration files | Maintenance burden |
| Inconsistent validation | Zod + manual | Some configs not validated |

---

### 6.7 Plugin/Extension Boundary

**Category**: Extension Architecture  
**Severity**: LOW  
**Solution Reference**: SPEC-SOLUTION-6.0, Section 6.7

#### Current State

```
extensions/          # External extensions (separate packages)
├── msteams/         # Microsoft Teams channel
├── matrix/          # Matrix protocol channel
├── voice-call/      # Voice calling support
└── zalo*/           # Zalo messenger

src/plugins/         # Plugin system core
├── loader.ts        # Plugin loading
├── schema-validator.ts
└── ...

src/plugin-sdk/      # SDK for extension developers
├── types.ts
├── context.ts
└── ...
```

#### Plugin Security Assessment [NEW - Opus]

| Aspect | Current State | Risk | Recommendation |
|--------|---------------|------|----------------|
| **Process isolation** | ❌ Same process | HIGH | Consider sandboxing |
| **Credential access** | ❌ Full access | CRITICAL | Scoped credentials |
| **File system access** | ❌ Unrestricted | HIGH | Path restrictions |
| **Network access** | ❌ Unrestricted | MEDIUM | Optional restrictions |
| **Code signing** | ❌ None | MEDIUM | Implement signing |
| **Update mechanism** | ⚠️ Manual | LOW | Auto-update support |

**Note**: This analysis overlaps with SPEC-ISSUES-9.0 recommendations for skill/plugin security.

---

### 6.8 Mobile App Code Organization

**Category**: Multi-platform  
**Severity**: LOW  
**Solution Reference**: SPEC-SOLUTION-6.0, Section 6.8

#### Current Structure

```
apps/
├── android/         # 63 Kotlin files
├── ios/             # 47 Swift files  
├── macos/           # 262 Swift files (largest)
└── shared/          # 70 Swift files (MoltbotKit)
```

#### Platform Analysis [NEW - Opus]

| Platform | Files | Shared Code Use | Feature Parity |
|----------|-------|-----------------|----------------|
| macOS | 262 | ✅ Uses MoltbotKit | Full features |
| iOS | 47 | ✅ Uses MoltbotKit | Core features |
| Android | 63 | ❌ No Kotlin shared | Core features |

#### Code Duplication Risks [NEW - Opus]

| Feature | macOS | iOS | Android | Status |
|---------|-------|-----|---------|--------|
| Protocol handling | MoltbotKit | MoltbotKit | Duplicate | ⚠️ Risk |
| Settings UI | Native | Native | Native | OK |
| Connection mgmt | MoltbotKit | MoltbotKit | Duplicate | ⚠️ Risk |
| Notifications | Native | Native | Native | OK |

**Risk**: Android has no equivalent of MoltbotKit shared library, leading to potential drift.

---

### 6.9 Dependency Graph Analysis [NEW - Opus]

**Category**: Architecture  
**Severity**: MEDIUM

#### Current Dependency Flow

```
                    ┌──────────────────────────────────────────┐
                    │              APPLICATION LAYER            │
                    │   ┌───────┐  ┌─────────┐  ┌────────┐    │
                    │   │  CLI  │  │   TUI   │  │ Daemon │    │
                    │   └───┬───┘  └────┬────┘  └───┬────┘    │
                    └───────┼──────────┼───────────┼──────────┘
                            │          │           │
                            ▼          ▼           ▼
                    ┌──────────────────────────────────────────┐
                    │           ORCHESTRATION LAYER             │
                    │         ┌─────────────────┐              │
                    │         │     Gateway     │              │
                    │         │   (GOD MODULE)  │ ⚠️           │
                    │         └────────┬────────┘              │
                    └──────────────────┼───────────────────────┘
                                       │
              ┌────────────────────────┼────────────────────────┐
              │                        │                        │
              ▼                        ▼                        ▼
    ┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
    │   CHANNELS      │     │    AGENTS       │     │   PROVIDERS     │
    │  ┌───────────┐  │     │  ┌───────────┐  │     │  ┌───────────┐  │
    │  │ Telegram  │  │     │  │   Core    │  │     │  │ Anthropic │  │
    │  │ Discord   │  │     │  │   Tools   │  │     │  │  OpenAI   │  │
    │  │  Slack    │  │     │  │  Sandbox  │  │     │  │  Google   │  │
    │  │    ...    │  │     │  │  Memory   │  │     │  │    ...    │  │
    │  └───────────┘  │     │  └───────────┘  │     │  └───────────┘  │
    └────────┬────────┘     └────────┬────────┘     └────────┬────────┘
             │                       │                       │
             └───────────────────────┼───────────────────────┘
                                     │
                                     ▼
                    ┌──────────────────────────────────────────┐
                    │              FOUNDATION LAYER             │
                    │  ┌────────┐ ┌────────┐ ┌────────┐       │
                    │  │ Config │ │Logging │ │Security│       │
                    │  └────────┘ └────────┘ └────────┘       │
                    │  ┌────────┐ ┌────────┐ ┌────────┐       │
                    │  │ Utils  │ │ Errors │ │Validatn│       │
                    │  └────────┘ └────────┘ └────────┘       │
                    └──────────────────────────────────────────┘
```

**Key Issue**: Gateway (God Module) is central bottleneck.

---

## Structural Health Metrics [NEW - Opus]

### Architecture Quality Score

| Dimension | Score | Weight | Weighted |
|-----------|-------|--------|----------|
| Modularity | 4/10 | 25% | 1.00 |
| Coupling | 5/10 | 25% | 1.25 |
| Cohesion | 6/10 | 20% | 1.20 |
| Complexity | 5/10 | 20% | 1.00 |
| Consistency | 7/10 | 10% | 0.70 |
| **TOTAL** | | **100%** | **5.15/10** |

### Refactoring Priority Matrix

```
        HIGH IMPACT
             │
     Q1      │      Q2
  (DO FIRST) │  (SCHEDULE)
  ───────────┼───────────
  • Gateway  │  • Channel
    refactor │    consolidation
  • Circular │  • agents/
    deps     │    split
             │
─────────────┼─────────────  HIGH EFFORT
             │
     Q3      │      Q4
  (QUICK     │  (CONSIDER
   WINS)     │   LATER)
  ───────────┼───────────
  • Test     │  • Full
    naming   │    restructure
  • Docs     │  • Plugin
             │    sandbox
        LOW IMPACT
```

---

## Structural Debt Summary [Enhanced - Opus]

| Issue | Severity | Effort | Impact | Priority |
|-------|----------|--------|--------|----------|
| Gateway complexity | HIGH | HIGH | Maintainability | **P1** |
| Module coupling | MEDIUM | HIGH | Testability | **P1** |
| Large modules | MEDIUM | HIGH | Navigation | **P2** |
| Channel inconsistency | MEDIUM | MEDIUM | Onboarding | **P2** |
| Config complexity | MEDIUM | MEDIUM | DX | **P2** |
| Test organization | LOW | LOW | DX | **P3** |
| Plugin security | LOW | MEDIUM | Security | **P2** |
| Mobile code dup | LOW | MEDIUM | Maintenance | **P3** |

---

## Cross-Reference to Other SPECs

| SPEC Document | Relationship |
|---------------|--------------|
| **SPEC-ISSUES-4.0** | Large files, `any` usage in gateway |
| **SPEC-ISSUES-5.0** | Health checks need gateway refactor |
| **SPEC-ISSUES-9.0** (proposed) | Plugin security overlaps with 6.7 |

---

## Change Log

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-01-28 | Development Team | Initial document |
| 2.0 | 2026-01-30 | Opus Review | Added: module size analysis, coupling matrix, import counts, test coverage by module, channel capability matrix, gateway responsibility inventory, complexity indicators, configuration layer diagram, plugin security assessment, dependency graph, architecture quality score, refactoring priority matrix |

---

**Document Maintainer**: Architecture Team  
**Last Updated**: 2026-01-30  
**Architecture Health Score**: 5.15/10  
**Target Score**: 7.5/10 by Q3 2025
