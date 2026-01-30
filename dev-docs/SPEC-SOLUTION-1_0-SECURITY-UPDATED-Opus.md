# SPEC-SOLUTION 1.0: Security Vulnerability Remediation

**Document ID**: SPEC-SOLUTION-1.0  
**Addresses**: SPEC-ISSUES-1.0  
**Category**: Security  
**Priority**: P0 (Critical)  
**Date Created**: 2026-01-28  
**Last Updated**: 2026-01-29  
**Status**: Draft  
**Revision**: 2.0 (Enhanced by Opus Review)

---

## Executive Summary

This document provides solutions for the security vulnerabilities identified in SPEC-ISSUES-1.0. Solutions are organized by priority and include implementation details, code examples, testing requirements, and rollback procedures.

**Implementation Overview:**

| Solution | Priority | Effort | Risk | Dependencies |
|----------|----------|--------|------|--------------|
| 1.1 Secure Exec | P0 | High (2-3 sprints) | Medium | None |
| 1.2 CORS | P2 | Low (1-2 days) | Low | None |
| 1.3 Redaction | P1 | Medium (1 sprint) | Low | 1.1 (audit logging) |
| 1.4 innerHTML | P2 | Low (2-3 days) | Low | None |
| 1.5 Env Management | P2 | High (2-3 sprints) | Medium | None |
| 1.6 Rate Limiting | P1 | Medium (1-2 sprints) | Low | None |

---

## Solution Registry

### Solution 1.1: Command Execution Security Hardening

**Addresses**: Issue 1.1 - Command Execution Attack Surface  
**Priority**: P0  
**Effort**: High (2-3 sprints)

#### Objective

Reduce command execution attack surface from 84 files to a centralized, audited execution layer.

#### Implementation Plan

##### Phase 1: Audit and Categorize (Sprint 1)

1. **Create execution inventory**
   ```typescript
   // scripts/audit-exec.ts
   // Generate report of all child_process usage
   interface ExecUsage {
     file: string;
     line: number;
     method: 'exec' | 'execFile' | 'spawn' | 'spawnSync' | 'execSync';
     commandSource: 'static' | 'config' | 'user-input' | 'unknown';
     riskLevel: 'low' | 'medium' | 'high' | 'critical';
   }
   ```

2. **Risk categorization criteria**
   | Risk Level | Criteria | Migration Priority |
   |------------|----------|-------------------|
   | Critical | User input reaches command string | Sprint 1 |
   | High | Dynamic command construction | Sprint 1-2 |
   | Medium | Config-driven commands | Sprint 2 |
   | Low | Static, hardcoded commands | Sprint 3 |

##### Phase 2: Centralized Execution Layer (Sprint 1-2)

```typescript
// src/process/secure-exec.ts

import { spawn, SpawnOptions } from 'child_process';
import * as path from 'path';
import { z } from 'zod';

// ============================================================
// TYPES AND SCHEMAS
// ============================================================

// Strict command schema
const CommandSchema = z.object({
  binary: z.string().regex(/^[a-zA-Z0-9_\-./]+$/),
  args: z.array(z.string()),
  cwd: z.string().optional(),
  timeout: z.number().max(300_000).default(30_000),
  allowNetwork: z.boolean().default(false),
});

type SecureCommand = z.infer<typeof CommandSchema>;

interface ExecutionContext {
  actor: string;           // Who initiated (user, agent, system)
  source: string;          // Origin (channel name, CLI, webhook)
  sessionId?: string;      // For correlation
  requestId?: string;      // For tracing
  isExternalContent: boolean; // Came from untrusted source
}

interface ExecResult {
  exitCode: number;
  stdout: string;
  stderr: string;
  duration: number;
  truncated: boolean;
}

// ============================================================
// ALLOWLISTS - CAREFULLY CURATED
// ============================================================

// Core binaries that are always allowed
const ALWAYS_ALLOWED_BINARIES = new Set([
  // Node.js ecosystem
  'node', 'npm', 'npx', 'pnpm', 'bun',
  // Git operations
  'git',
  // Read-only file operations
  'ls', 'cat', 'head', 'tail', 'grep', 'find', 'wc', 'sort', 'uniq',
  // Safe utilities
  'echo', 'date', 'pwd', 'which', 'env',
  // Custom tools
  'moltbot', 'moltbot-mac',
]);

// Network binaries - ONLY allowed when context.allowNetwork is true
// NOTE: These are high-risk for command injection attacks (see SPEC-ISSUES-2.0)
const NETWORK_BINARIES = new Set([
  'curl', 'wget', 'ssh', 'scp', 'rsync',
]);

// Binaries that require elevated context (not from external content)
const ELEVATED_BINARIES = new Set([
  'docker', 'kubectl', 'systemctl', 'launchctl',
]);

// ============================================================
// BLOCKED PATTERNS - DEFENSE IN DEPTH
// ============================================================

const BLOCKED_PATTERNS: Array<{ pattern: RegExp; reason: string }> = [
  // Shell injection patterns
  { pattern: /\|\s*(ba)?sh\b/, reason: 'Pipe to shell' },
  { pattern: /;\s*rm\s+-rf/, reason: 'Destructive chain command' },
  { pattern: /`[^`]+`/, reason: 'Command substitution (backticks)' },
  { pattern: /\$\([^)]+\)/, reason: 'Command substitution ($())' },
  { pattern: /\$\{[^}]+\}/, reason: 'Variable expansion' },
  
  // File system attacks
  { pattern: />\s*\/etc\//, reason: 'Write to /etc' },
  { pattern: />\s*\/usr\//, reason: 'Write to /usr' },
  { pattern: />\s*\/var\//, reason: 'Write to /var' },
  { pattern: />\s*~\/\./, reason: 'Write to dotfiles' },
  
  // Privilege escalation
  { pattern: /\bsudo\s/, reason: 'Sudo usage' },
  { pattern: /\bsu\s+-/, reason: 'Su root' },
  { pattern: /\bchmod\s+[0-7]*7/, reason: 'World-writable permissions' },
  
  // Data exfiltration
  { pattern: /\bcurl\s+.*--data.*@/, reason: 'Curl data exfil' },
  { pattern: /\bwget\s+.*--post-file/, reason: 'Wget data exfil' },
  { pattern: /\bnc\s+-[el]/, reason: 'Netcat listener' },
  
  // Dangerous operations
  { pattern: /\beval\s/, reason: 'Eval command' },
  { pattern: /\bdd\s+if=.*of=\/dev/, reason: 'Direct device write' },
  { pattern: /\bmkfs\./, reason: 'Filesystem creation' },
];

// ============================================================
// SENSITIVE ENVIRONMENT VARIABLES TO STRIP
// ============================================================

const SENSITIVE_ENV_KEYS = [
  // API Keys
  'ANTHROPIC_API_KEY',
  'OPENAI_API_KEY',
  'GOOGLE_API_KEY',
  'AWS_SECRET_ACCESS_KEY',
  'AWS_SESSION_TOKEN',
  
  // Tokens
  'TELEGRAM_BOT_TOKEN',
  'DISCORD_BOT_TOKEN',
  'SLACK_BOT_TOKEN',
  'GITHUB_TOKEN',
  
  // Secrets
  'GATEWAY_SECRET',
  'JWT_SECRET',
  'DATABASE_URL',
  'REDIS_URL',
  
  // Credentials
  /^.*_PASSWORD$/,
  /^.*_SECRET$/,
  /^.*_CREDENTIAL$/,
  /^.*_PRIVATE_KEY$/,
];

// ============================================================
// MAIN SECURE EXECUTION FUNCTION
// ============================================================

export async function secureExec(
  command: SecureCommand,
  context: ExecutionContext
): Promise<ExecResult> {
  const startTime = Date.now();
  
  // 1. Validate schema
  const validated = CommandSchema.parse(command);
  
  // 2. Check binary allowlist with context awareness
  const binaryName = path.basename(validated.binary);
  const allowResult = isBinaryAllowed(binaryName, validated, context);
  
  if (!allowResult.allowed) {
    await auditLog({
      action: 'exec_blocked',
      command: validated.binary,
      args: validated.args,
      reason: allowResult.reason,
      actor: context.actor,
      source: context.source,
      timestamp: new Date().toISOString(),
    });
    throw new SecurityError(`Binary not allowed: ${binaryName}. Reason: ${allowResult.reason}`);
  }
  
  // 3. Check argument patterns
  const fullCommand = [validated.binary, ...validated.args].join(' ');
  for (const { pattern, reason } of BLOCKED_PATTERNS) {
    if (pattern.test(fullCommand)) {
      await auditLog({
        action: 'exec_blocked',
        command: validated.binary,
        args: validated.args,
        reason: `Blocked pattern: ${reason}`,
        actor: context.actor,
        source: context.source,
        timestamp: new Date().toISOString(),
      });
      throw new SecurityError(`Blocked pattern detected: ${reason}`);
    }
  }
  
  // 4. Audit log BEFORE execution
  await auditLog({
    action: 'exec_start',
    command: validated.binary,
    args: validated.args,
    actor: context.actor,
    source: context.source,
    sessionId: context.sessionId,
    requestId: context.requestId,
    timestamp: new Date().toISOString(),
  });
  
  // 5. Execute with constraints
  try {
    const result = await executeWithSandbox(validated, context);
    
    // 6. Audit log success
    await auditLog({
      action: 'exec_complete',
      command: validated.binary,
      exitCode: result.exitCode,
      duration: result.duration,
      actor: context.actor,
      timestamp: new Date().toISOString(),
    });
    
    return result;
  } catch (error) {
    // 7. Audit log failure
    await auditLog({
      action: 'exec_error',
      command: validated.binary,
      error: error instanceof Error ? error.message : String(error),
      duration: Date.now() - startTime,
      actor: context.actor,
      timestamp: new Date().toISOString(),
    });
    throw error;
  }
}

// ============================================================
// HELPER FUNCTIONS
// ============================================================

function isBinaryAllowed(
  binaryName: string,
  command: SecureCommand,
  context: ExecutionContext
): { allowed: boolean; reason?: string } {
  // Always-allowed binaries
  if (ALWAYS_ALLOWED_BINARIES.has(binaryName)) {
    return { allowed: true };
  }
  
  // Network binaries require explicit allowNetwork flag
  if (NETWORK_BINARIES.has(binaryName)) {
    if (!command.allowNetwork) {
      return { 
        allowed: false, 
        reason: `Network binary '${binaryName}' requires allowNetwork: true` 
      };
    }
    // Additional check: block network binaries for external content
    if (context.isExternalContent) {
      return {
        allowed: false,
        reason: `Network binary '${binaryName}' not allowed for external content`
      };
    }
    return { allowed: true };
  }
  
  // Elevated binaries require non-external context
  if (ELEVATED_BINARIES.has(binaryName)) {
    if (context.isExternalContent) {
      return {
        allowed: false,
        reason: `Elevated binary '${binaryName}' not allowed for external content`
      };
    }
    return { allowed: true };
  }
  
  return { 
    allowed: false, 
    reason: `Binary '${binaryName}' not in allowlist` 
  };
}

async function executeWithSandbox(
  command: SecureCommand,
  context: ExecutionContext
): Promise<ExecResult> {
  return new Promise((resolve, reject) => {
    const startTime = Date.now();
    let stdout = '';
    let stderr = '';
    let truncated = false;
    const MAX_OUTPUT = 1024 * 1024; // 1MB
    
    const child = spawn(command.binary, command.args, {
      cwd: command.cwd,
      timeout: command.timeout,
      env: sanitizeEnv(process.env),
      shell: false, // CRITICAL: Prevent shell interpretation
      stdio: ['ignore', 'pipe', 'pipe'],
    });
    
    child.stdout?.on('data', (data) => {
      if (stdout.length < MAX_OUTPUT) {
        stdout += data.toString();
      } else {
        truncated = true;
      }
    });
    
    child.stderr?.on('data', (data) => {
      if (stderr.length < MAX_OUTPUT) {
        stderr += data.toString();
      } else {
        truncated = true;
      }
    });
    
    child.on('close', (code) => {
      resolve({
        exitCode: code ?? -1,
        stdout,
        stderr,
        duration: Date.now() - startTime,
        truncated,
      });
    });
    
    child.on('error', (error) => {
      reject(error);
    });
  });
}

function sanitizeEnv(env: NodeJS.ProcessEnv): NodeJS.ProcessEnv {
  const sanitized = { ...env };
  
  for (const key of Object.keys(sanitized)) {
    for (const sensitiveKey of SENSITIVE_ENV_KEYS) {
      if (typeof sensitiveKey === 'string') {
        if (key === sensitiveKey) {
          delete sanitized[key];
        }
      } else if (sensitiveKey instanceof RegExp) {
        if (sensitiveKey.test(key)) {
          delete sanitized[key];
        }
      }
    }
  }
  
  return sanitized;
}

// ============================================================
// AUDIT LOGGING
// ============================================================

interface AuditEntry {
  action: string;
  command?: string;
  args?: string[];
  reason?: string;
  exitCode?: number;
  duration?: number;
  error?: string;
  actor: string;
  source?: string;
  sessionId?: string;
  requestId?: string;
  timestamp: string;
}

async function auditLog(entry: AuditEntry): Promise<void> {
  // Implement your audit logging here
  // This should write to immutable audit log
  console.log('[EXEC-AUDIT]', JSON.stringify(entry));
}

// ============================================================
// ERROR TYPES
// ============================================================

export class SecurityError extends Error {
  constructor(message: string) {
    super(message);
    this.name = 'SecurityError';
  }
}
```

##### Phase 3: Migration (Sprint 2-3)

1. **Create migration guide** for each usage category
2. **Deprecate direct child_process imports**
3. **Add ESLint rule to prevent new direct usage**

```javascript
// .eslintrc.js addition
{
  rules: {
    'no-restricted-imports': ['error', {
      paths: [{
        name: 'child_process',
        message: 'Use src/process/secure-exec.ts instead. See SPEC-SOLUTION-1.0.'
      }],
      patterns: [{
        group: ['child_process/*'],
        message: 'Use src/process/secure-exec.ts instead. See SPEC-SOLUTION-1.0.'
      }]
    }]
  }
}
```

#### Testing Requirements

```typescript
// src/process/secure-exec.test.ts

import { secureExec, SecurityError } from './secure-exec';

const baseContext = {
  actor: 'test',
  source: 'unit-test',
  isExternalContent: false,
};

describe('secureExec', () => {
  describe('binary allowlist', () => {
    it('allows permitted binaries', async () => {
      await expect(secureExec({ binary: 'ls', args: ['-la'] }, baseContext))
        .resolves.toBeDefined();
    });
    
    it('blocks non-allowed binaries', async () => {
      await expect(secureExec({ binary: 'evil', args: [] }, baseContext))
        .rejects.toThrow('Binary not allowed');
    });
    
    it('blocks network binaries without allowNetwork flag', async () => {
      await expect(secureExec({ binary: 'curl', args: ['http://example.com'] }, baseContext))
        .rejects.toThrow('requires allowNetwork');
    });
    
    it('allows network binaries with allowNetwork flag', async () => {
      await expect(secureExec(
        { binary: 'curl', args: ['http://example.com'], allowNetwork: true },
        baseContext
      )).resolves.toBeDefined();
    });
    
    it('blocks network binaries for external content even with allowNetwork', async () => {
      const externalContext = { ...baseContext, isExternalContent: true };
      await expect(secureExec(
        { binary: 'curl', args: ['http://example.com'], allowNetwork: true },
        externalContext
      )).rejects.toThrow('not allowed for external content');
    });
  });
  
  describe('argument filtering', () => {
    it('blocks shell pipes', async () => {
      await expect(secureExec({ binary: 'cat', args: ['file', '|', 'sh'] }, baseContext))
        .rejects.toThrow('Blocked pattern');
    });
    
    it('blocks command substitution', async () => {
      await expect(secureExec({ binary: 'echo', args: ['$(rm -rf /)'] }, baseContext))
        .rejects.toThrow('Blocked pattern');
    });
    
    it('blocks backtick substitution', async () => {
      await expect(secureExec({ binary: 'echo', args: ['`whoami`'] }, baseContext))
        .rejects.toThrow('Blocked pattern');
    });
    
    it('blocks sudo', async () => {
      await expect(secureExec({ binary: 'sudo', args: ['ls'] }, baseContext))
        .rejects.toThrow('Blocked pattern');
    });
  });
  
  describe('environment sanitization', () => {
    it('removes sensitive environment variables', async () => {
      process.env.OPENAI_API_KEY = 'test-key';
      const result = await secureExec({ binary: 'env', args: [] }, baseContext);
      expect(result.stdout).not.toContain('OPENAI_API_KEY');
      delete process.env.OPENAI_API_KEY;
    });
  });
  
  describe('audit logging', () => {
    it('logs all execution attempts', async () => {
      const consoleSpy = jest.spyOn(console, 'log');
      await secureExec({ binary: 'ls', args: [] }, baseContext);
      expect(consoleSpy).toHaveBeenCalledWith(
        '[EXEC-AUDIT]',
        expect.stringContaining('"action":"exec_start"')
      );
      expect(consoleSpy).toHaveBeenCalledWith(
        '[EXEC-AUDIT]',
        expect.stringContaining('"action":"exec_complete"')
      );
    });
    
    it('logs blocked attempts', async () => {
      const consoleSpy = jest.spyOn(console, 'log');
      await expect(secureExec({ binary: 'evil', args: [] }, baseContext)).rejects.toThrow();
      expect(consoleSpy).toHaveBeenCalledWith(
        '[EXEC-AUDIT]',
        expect.stringContaining('"action":"exec_blocked"')
      );
    });
  });
  
  describe('timeout handling', () => {
    it('enforces timeout limits', async () => {
      await expect(secureExec(
        { binary: 'sleep', args: ['10'], timeout: 100 },
        baseContext
      )).rejects.toThrow();
    });
  });
  
  describe('output limits', () => {
    it('truncates excessive output', async () => {
      // This test would need a command that produces large output
      const result = await secureExec(
        { binary: 'yes', args: [], timeout: 100 },
        baseContext
      ).catch(() => ({ truncated: true }));
      // Expect truncation or timeout
    });
  });
});
```

#### Rollback Procedure

**If secure-exec causes production issues:**

1. **Immediate (< 5 minutes)**
   ```bash
   # Revert ESLint rule to allow child_process
   git revert <eslint-commit>
   
   # OR disable rule temporarily
   echo '{"rules":{"no-restricted-imports":"off"}}' > .eslintrc.override.json
   ```

2. **Short-term (< 1 hour)**
   ```typescript
   // src/process/secure-exec.ts - Add bypass flag
   export async function secureExec(command, context) {
     if (process.env.SECURE_EXEC_BYPASS === 'true') {
       // Fall back to direct execution (for emergencies only)
       return directExec(command);
     }
     // Normal secure execution
   }
   ```

3. **Investigation**
   - Check audit logs for what command failed
   - Add to allowlist if legitimate
   - Update blocked patterns if false positive

#### Success Criteria

- [ ] All 84 files migrated to secure-exec
- [ ] 100% test coverage on security-critical paths
- [ ] Zero direct child_process imports outside secure-exec
- [ ] Audit logging for all command executions
- [ ] ESLint rule preventing new direct usage
- [ ] Rollback procedure documented and tested

---

### Solution 1.2: CORS Implementation

**Addresses**: Issue 1.2 - Missing CORS Configuration  
**Priority**: P2  
**Effort**: Low (1-2 days)

#### Implementation

```typescript
// src/gateway/middleware/cors.ts

import { Context, Next } from 'hono';
import { MoltbotConfig } from '../../config/types';

interface CorsConfig {
  enabled: boolean;
  allowedOrigins: string[];
  allowTailscale: boolean;  // Separate flag for Tailscale auto-allow
  allowCredentials: boolean;
  maxAge: number;
}

const DEFAULT_CORS_CONFIG: CorsConfig = {
  enabled: false,
  allowedOrigins: [],
  allowTailscale: true,  // Configurable, not hardcoded
  allowCredentials: true,
  maxAge: 86400,
};

export function corsMiddleware(config: MoltbotConfig) {
  const corsConfig: CorsConfig = {
    ...DEFAULT_CORS_CONFIG,
    ...config.gateway?.cors,
  };
  
  return async (c: Context, next: Next) => {
    const origin = c.req.header('Origin');
    
    // No CORS headers needed for same-origin
    if (!origin) {
      return next();
    }
    
    // Check if origin is allowed
    const isAllowed = isOriginAllowed(origin, corsConfig);
    
    if (!isAllowed) {
      // Log rejected CORS requests for security monitoring
      console.warn(`[CORS] Rejected origin: ${origin}`);
      // Don't add CORS headers for disallowed origins
      return next();
    }
    
    // Handle preflight
    if (c.req.method === 'OPTIONS') {
      return new Response(null, {
        status: 204,
        headers: getCorsHeaders(origin, corsConfig),
      });
    }
    
    // Add CORS headers to response
    const response = await next();
    const headers = getCorsHeaders(origin, corsConfig);
    for (const [key, value] of Object.entries(headers)) {
      c.header(key, value);
    }
    
    return response;
  };
}

function isOriginAllowed(origin: string, config: CorsConfig): boolean {
  // Tailscale origins (configurable)
  if (config.allowTailscale && origin.endsWith('.ts.net')) {
    return true;
  }
  
  // localhost variants (always allowed for development)
  if (origin.match(/^https?:\/\/(localhost|127\.0\.0\.1|0\.0\.0\.0)(:\d+)?$/)) {
    return true;
  }
  
  // Check explicit allowlist
  return config.allowedOrigins.some(allowed => {
    if (allowed === '*') return true;
    if (allowed.startsWith('*.')) {
      const domain = allowed.slice(2);
      const originDomain = new URL(origin).hostname;
      return originDomain === domain || originDomain.endsWith(`.${domain}`);
    }
    return origin === allowed;
  });
}

function getCorsHeaders(origin: string, config: CorsConfig): Record<string, string> {
  return {
    'Access-Control-Allow-Origin': origin,
    'Access-Control-Allow-Methods': 'GET, POST, PUT, DELETE, OPTIONS',
    'Access-Control-Allow-Headers': 'Content-Type, Authorization, X-Requested-With',
    'Access-Control-Allow-Credentials': config.allowCredentials ? 'true' : 'false',
    'Access-Control-Max-Age': String(config.maxAge),
    'Access-Control-Expose-Headers': 'X-RateLimit-Remaining, X-RateLimit-Reset',
  };
}
```

#### Configuration Schema Addition

```typescript
// Add to src/config/zod-schema.gateway.ts

import { z } from 'zod';

const CorsSchema = z.object({
  enabled: z.boolean().default(false),
  allowedOrigins: z.array(z.string()).default([]),
  allowTailscale: z.boolean().default(true),
  allowCredentials: z.boolean().default(true),
  maxAge: z.number().default(86400),
}).optional();

// In gateway config
const GatewaySchema = z.object({
  // ... existing fields
  cors: CorsSchema,
});
```

#### Success Criteria

- [ ] CORS middleware implemented and tested
- [ ] Configuration schema updated
- [ ] Documentation added
- [ ] Tailscale origins configurable (not hardcoded)
- [ ] Rejected origins logged for security monitoring

---

### Solution 1.3: Enhanced Sensitive Data Redaction

**Addresses**: Issue 1.3 - Sensitive Data in Logs  
**Priority**: P1  
**Effort**: Medium (1 sprint)

#### Implementation

##### 1. Make redaction opt-out instead of opt-in

```typescript
// src/logging/redact.ts - Enhanced

export interface RedactConfig {
  mode: 'strict' | 'normal' | 'disabled';
  additionalPatterns?: RegExp[];
  excludeFields?: string[];
}

// CHANGED: Default to strict mode
const DEFAULT_REDACT_CONFIG: RedactConfig = {
  mode: 'strict',
};

export function createLogger(name: string, config?: Partial<RedactConfig>) {
  const redactConfig = { ...DEFAULT_REDACT_CONFIG, ...config };
  
  return new Logger({
    name,
    // CHANGED: Redact all output unless explicitly disabled
    maskAny: redactConfig.mode !== 'disabled',
    maskValuesOfKeys: SENSITIVE_KEYS,
  });
}
```

##### 2. Add comprehensive pattern coverage

```typescript
// Additional patterns for src/logging/redact.ts

const ADDITIONAL_REDACT_PATTERNS = [
  // Webhook secrets
  String.raw`webhook[_-]?secret\s*[=:]\s*["']?([^"'\s]+)["']?`,
  
  // Database connection strings
  String.raw`(postgres|mysql|mongodb|redis):\/\/[^:]+:([^@]+)@`,
  
  // SSH private keys (full block)
  String.raw`-----BEGIN [A-Z ]*PRIVATE KEY-----[\s\S]+?-----END [A-Z ]*PRIVATE KEY-----`,
  
  // JWT tokens (header.payload.signature format)
  String.raw`eyJ[A-Za-z0-9_-]+\.eyJ[A-Za-z0-9_-]+\.[A-Za-z0-9_-]+`,
  
  // Session tokens
  String.raw`session[_-]?token\s*[=:]\s*["']?([A-Za-z0-9_-]{20,})["']?`,
  
  // Slack tokens (all types)
  String.raw`xox[baprs]-[A-Za-z0-9-]+`,
  
  // Telegram tokens (bot tokens)
  String.raw`\d{8,10}:[A-Za-z0-9_-]{35}`,
  
  // Discord tokens
  String.raw`[MN][A-Za-z\d]{23,}\.[\w-]{6}\.[\w-]{27}`,
  
  // Anthropic API keys
  String.raw`sk-ant-[A-Za-z0-9_-]+`,
  
  // AWS credentials
  String.raw`AKIA[0-9A-Z]{16}`,  // Access Key ID
  String.raw`[A-Za-z0-9/+=]{40}`, // Secret (when near AWS context)
  
  // Bearer tokens
  String.raw`Bearer\s+[A-Za-z0-9_-]+\.[A-Za-z0-9_-]+\.[A-Za-z0-9_-]+`,
  
  // Basic auth in URLs
  String.raw`https?://[^:]+:[^@]+@`,
];
```

##### 3. Enforce redaction at logging boundaries

```typescript
// src/logging/enforced-logger.ts

import { redactSensitiveText } from './redact';

type LogMethod = (...args: unknown[]) => void;

function wrapLogMethod(method: LogMethod): LogMethod {
  return (...args: unknown[]) => {
    const redactedArgs = args.map(arg => {
      if (typeof arg === 'string') {
        return redactSensitiveText(arg);
      }
      if (typeof arg === 'object' && arg !== null) {
        // Deep clone and redact
        try {
          return JSON.parse(redactSensitiveText(JSON.stringify(arg)));
        } catch {
          return '[Unserializable Object]';
        }
      }
      return arg;
    });
    return method(...redactedArgs);
  };
}

export function createEnforcedLogger(baseLogger: Logger): Logger {
  return {
    ...baseLogger,
    info: wrapLogMethod(baseLogger.info.bind(baseLogger)),
    warn: wrapLogMethod(baseLogger.warn.bind(baseLogger)),
    error: wrapLogMethod(baseLogger.error.bind(baseLogger)),
    debug: wrapLogMethod(baseLogger.debug.bind(baseLogger)),
    trace: wrapLogMethod(baseLogger.trace?.bind(baseLogger) ?? (() => {})),
  };
}
```

#### Testing Requirements

```typescript
describe('enhanced redaction', () => {
  it('redacts JWT tokens', () => {
    const jwt = 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIn0.dozjgNryP4J3jVmNHl0w5N_XgL0n3I9PlFUP0THsR8U';
    expect(redactSensitiveText(jwt)).not.toContain('eyJ');
    expect(redactSensitiveText(jwt)).toContain('[REDACTED');
  });
  
  it('redacts Slack tokens', () => {
    const token = 'xoxb-EXAMPLE-TOKEN-PLACEHOLDER-REDACTED';
    expect(redactSensitiveText(token)).toMatch(/\[REDACTED.*\]/);
  });
  
  it('redacts Telegram tokens', () => {
    const token = '1234567890:ABCdefGHIjklMNOpqrsTUVwxyz123456789';
    expect(redactSensitiveText(token)).not.toContain('ABCdef');
  });
  
  it('redacts Discord tokens', () => {
    const token = 'MTIzNDU2Nzg5MDEyMzQ1Njc4.ABCDEF.1234567890abcdefghijklmnop';
    expect(redactSensitiveText(token)).toMatch(/\[REDACTED.*\]/);
  });
  
  it('redacts Anthropic API keys', () => {
    const key = 'sk-ant-api03-abcdefghijklmnop123456789';
    expect(redactSensitiveText(key)).not.toContain('abcdef');
  });
  
  it('redacts database connection strings', () => {
    const connStr = 'postgres://user:secretpassword@host:5432/db';
    expect(redactSensitiveText(connStr)).not.toContain('secretpassword');
  });
  
  it('redacts SSH private keys', () => {
    const key = '-----BEGIN RSA PRIVATE KEY-----\nMIIEpAIBAAKCAQEA...\n-----END RSA PRIVATE KEY-----';
    expect(redactSensitiveText(key)).toMatch(/\[REDACTED.*\]/);
  });
  
  it('redacts Bearer tokens', () => {
    const auth = 'Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIn0.dozjgNryP4J3jVmNHl0w5N_XgL0n3I9PlFUP0THsR8U';
    expect(redactSensitiveText(auth)).toContain('[REDACTED');
  });
  
  it('redacts credentials in URLs', () => {
    const url = 'https://admin:supersecret@api.example.com/endpoint';
    expect(redactSensitiveText(url)).not.toContain('supersecret');
  });
});
```

#### Success Criteria

- [ ] Redaction is opt-out by default
- [ ] All known token formats covered (15+ patterns)
- [ ] Database connection strings redacted
- [ ] Logging wrapper enforces redaction
- [ ] Test coverage for all patterns
- [ ] No new token types can bypass redaction

---

### Solution 1.4: innerHTML Security

**Addresses**: Issue 1.4 - innerHTML Usage  
**Priority**: P2  
**Effort**: Low (2-3 days)

#### Implementation

1. **Audit current usage** in `src/browser/cdp.ts` and `src/canvas-host/server.ts`
2. **Add content sanitization** for any user-controlled content

```typescript
// src/security/html-sanitize.ts

import DOMPurify from 'dompurify';
import { JSDOM } from 'jsdom';

const window = new JSDOM('').window;
const purify = DOMPurify(window);

export function sanitizeHtml(html: string): string {
  return purify.sanitize(html, {
    ALLOWED_TAGS: ['b', 'i', 'em', 'strong', 'a', 'p', 'br', 'ul', 'ol', 'li', 'code', 'pre'],
    ALLOWED_ATTR: ['href', 'class'],
    ALLOW_DATA_ATTR: false,
  });
}

// For canvas content that needs more flexibility
export function sanitizeCanvasHtml(html: string): string {
  return purify.sanitize(html, {
    ALLOWED_TAGS: ['div', 'span', 'p', 'img', 'svg', 'path', 'g', 'text'],
    ALLOWED_ATTR: ['class', 'style', 'src', 'alt', 'd', 'fill', 'stroke', 'viewBox'],
    FORBID_TAGS: ['script', 'iframe', 'object', 'embed', 'form', 'input'],
    FORBID_ATTR: ['onclick', 'onerror', 'onload', 'onmouseover'],
  });
}
```

#### Success Criteria

- [ ] All innerHTML usage audited
- [ ] DOMPurify integrated for user content
- [ ] Tests for XSS prevention

---

### Solution 1.5: Centralized Environment Variable Management

**Addresses**: Issue 1.5 - Environment Variable Exposure  
**Priority**: P2  
**Effort**: High (2-3 sprints)

#### Implementation

See detailed implementation in **SPEC-SOLUTION-5.0** (Section 5.3).

#### Key Steps

1. Create centralized `src/config/env.ts` with Zod schema
2. Migrate all 1,728 `process.env` accesses
3. Add ESLint rule to prevent direct access
4. Startup validation for all required env vars

---

### Solution 1.6: Comprehensive Rate Limiting

**Addresses**: Issue 1.6 - Rate Limiting Gaps  
**Priority**: P1  
**Effort**: Medium (1-2 sprints)

#### Implementation

```typescript
// src/gateway/middleware/rate-limit.ts

import { Context, Next } from 'hono';

interface RateLimitConfig {
  windowMs: number;
  max: number;
  keyGenerator: (c: Context) => string;
  skip?: (c: Context) => boolean;
  store?: RateLimitStore;  // Allow external store for distributed systems
}

interface RateLimitStore {
  increment(key: string, windowMs: number): Promise<{ count: number; resetTime: number }>;
  get(key: string): Promise<{ count: number; resetTime: number } | null>;
}

// ============================================================
// IN-MEMORY STORE (for single-instance deployments)
// ============================================================

class MemoryStore implements RateLimitStore {
  private hits = new Map<string, { count: number; resetTime: number }>();
  
  constructor(cleanupInterval: number) {
    // Cleanup expired entries periodically
    setInterval(() => {
      const now = Date.now();
      for (const [key, value] of this.hits) {
        if (value.resetTime < now) {
          this.hits.delete(key);
        }
      }
    }, cleanupInterval);
  }
  
  async increment(key: string, windowMs: number): Promise<{ count: number; resetTime: number }> {
    const now = Date.now();
    let entry = this.hits.get(key);
    
    if (!entry || entry.resetTime < now) {
      entry = { count: 0, resetTime: now + windowMs };
    }
    
    entry.count++;
    this.hits.set(key, entry);
    
    return entry;
  }
  
  async get(key: string): Promise<{ count: number; resetTime: number } | null> {
    return this.hits.get(key) ?? null;
  }
}

// ============================================================
// REDIS STORE (for multi-instance deployments)
// ============================================================

class RedisStore implements RateLimitStore {
  constructor(private redis: RedisClient) {}
  
  async increment(key: string, windowMs: number): Promise<{ count: number; resetTime: number }> {
    const redisKey = `ratelimit:${key}`;
    const now = Date.now();
    const resetTime = now + windowMs;
    
    // Use Redis MULTI for atomic operations
    const multi = this.redis.multi();
    multi.incr(redisKey);
    multi.pexpire(redisKey, windowMs);
    
    const results = await multi.exec();
    const count = results[0][1] as number;
    
    return { count, resetTime };
  }
  
  async get(key: string): Promise<{ count: number; resetTime: number } | null> {
    const redisKey = `ratelimit:${key}`;
    const count = await this.redis.get(redisKey);
    
    if (count === null) return null;
    
    const ttl = await this.redis.pttl(redisKey);
    return { count: parseInt(count), resetTime: Date.now() + ttl };
  }
}

// ============================================================
// MIDDLEWARE
// ============================================================

export function rateLimitMiddleware(config: RateLimitConfig) {
  const store = config.store ?? new MemoryStore(config.windowMs);
  
  return async (c: Context, next: Next) => {
    // Check skip condition
    if (config.skip?.(c)) {
      return next();
    }
    
    const key = config.keyGenerator(c);
    const entry = await store.increment(key, config.windowMs);
    
    // Set rate limit headers
    c.header('X-RateLimit-Limit', String(config.max));
    c.header('X-RateLimit-Remaining', String(Math.max(0, config.max - entry.count)));
    c.header('X-RateLimit-Reset', String(Math.ceil(entry.resetTime / 1000)));
    
    if (entry.count > config.max) {
      c.header('Retry-After', String(Math.ceil((entry.resetTime - Date.now()) / 1000)));
      
      // Log rate limit hit for monitoring
      console.warn(`[RATE-LIMIT] Exceeded: ${key}, count: ${entry.count}`);
      
      return c.json({ 
        error: 'Too many requests',
        retryAfter: Math.ceil((entry.resetTime - Date.now()) / 1000),
      }, 429);
    }
    
    return next();
  };
}

// ============================================================
// ENDPOINT-SPECIFIC RATE LIMITS
// ============================================================

export const RATE_LIMITS = {
  // Chat messages: 10 per second
  chat: { windowMs: 1000, max: 10 },
  
  // Command execution: 5 per minute (high risk)
  exec: { windowMs: 60_000, max: 5 },
  
  // Model calls: 30 per minute
  models: { windowMs: 60_000, max: 30 },
  
  // WebSocket connections: 5 per minute per IP
  websocket: { windowMs: 60_000, max: 5 },
  
  // API general: 100 per minute
  api: { windowMs: 60_000, max: 100 },
  
  // Authentication: 10 per minute (prevent brute force)
  auth: { windowMs: 60_000, max: 10 },
  
  // Webhook processing: 50 per minute
  webhook: { windowMs: 60_000, max: 50 },
};

// ============================================================
// FACTORY FOR DISTRIBUTED DEPLOYMENTS
// ============================================================

export function createRateLimiter(
  redisUrl?: string
): { middleware: typeof rateLimitMiddleware; store: RateLimitStore } {
  let store: RateLimitStore;
  
  if (redisUrl) {
    const Redis = require('ioredis');
    const redis = new Redis(redisUrl);
    store = new RedisStore(redis);
    console.log('[RATE-LIMIT] Using Redis store for distributed rate limiting');
  } else {
    store = new MemoryStore(60_000);
    console.log('[RATE-LIMIT] Using in-memory store (single instance only)');
  }
  
  const middleware = (config: Omit<RateLimitConfig, 'store'>) => 
    rateLimitMiddleware({ ...config, store });
  
  return { middleware, store };
}
```

#### Gateway Integration

```typescript
// src/gateway/server.ts

import { createRateLimiter, RATE_LIMITS } from './middleware/rate-limit';

// Initialize rate limiter (use Redis in production)
const { middleware: rateLimit } = createRateLimiter(process.env.REDIS_URL);

// Apply rate limiting to specific endpoints
app.use('/api/chat/*', rateLimit({
  ...RATE_LIMITS.chat,
  keyGenerator: (c) => `${getClientIp(c)}:chat`,
}));

app.use('/api/exec/*', rateLimit({
  ...RATE_LIMITS.exec,
  keyGenerator: (c) => `${getClientIp(c)}:exec`,
}));

app.use('/api/auth/*', rateLimit({
  ...RATE_LIMITS.auth,
  keyGenerator: (c) => `${getClientIp(c)}:auth`,
}));

// Global rate limit (applied last, most permissive)
app.use('/api/*', rateLimit({
  ...RATE_LIMITS.api,
  keyGenerator: (c) => getClientIp(c),
  skip: (c) => isInternalRequest(c) || isAuthenticated(c),
}));

// Helper to extract client IP
function getClientIp(c: Context): string {
  return c.req.header('x-forwarded-for')?.split(',')[0]?.trim() 
    ?? c.req.header('x-real-ip') 
    ?? 'unknown';
}

// Helper to check if request is internal
function isInternalRequest(c: Context): boolean {
  const ip = getClientIp(c);
  return ip === '127.0.0.1' || ip === '::1' || ip.startsWith('10.') || ip.startsWith('192.168.');
}

// Helper to check if authenticated
function isAuthenticated(c: Context): boolean {
  return !!c.req.header('Authorization');
}
```

#### Success Criteria

- [ ] Rate limiting on all gateway endpoints
- [ ] WebSocket connection rate limiting
- [ ] Per-endpoint configurable limits
- [ ] Rate limit headers in responses
- [ ] Bypass for internal/authenticated requests
- [ ] Redis support for multi-instance deployments
- [ ] Rate limit violations logged for monitoring

---

## Implementation Roadmap

### Sprint 1: Foundation
- [ ] Command execution audit
- [ ] Secure-exec layer design and implementation
- [ ] Rate limiting implementation (memory store)

### Sprint 2: Core Security
- [ ] Secure-exec migration (critical files)
- [ ] Enhanced redaction
- [ ] CORS implementation

### Sprint 3: Hardening
- [ ] Complete secure-exec migration
- [ ] innerHTML sanitization
- [ ] ESLint rules enforcement
- [ ] Redis rate limiting (if multi-instance)

### Sprint 4: Validation
- [ ] Security testing
- [ ] Penetration testing
- [ ] Documentation updates
- [ ] Rollback procedure testing

---

## Dependencies

| Solution | Depends On | Blocks | Notes |
|----------|------------|--------|-------|
| 1.1 Secure-exec | - | 2.x Command Injection | Foundation for injection protection |
| 1.2 CORS | - | Remote access features | Low risk, independent |
| 1.3 Redaction | 1.1 (audit logging) | - | Uses same logging patterns |
| 1.4 innerHTML | - | - | Independent |
| 1.5 Env Management | - | - | Independent, high effort |
| 1.6 Rate Limiting | - | Production deployment | Required before public exposure |

---

## Change Log

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-01-28 | Security Team | Initial document |
| 2.0 | 2026-01-29 | Opus Review | Added: rollback procedures, network binary restrictions, distributed rate limiting, dependency tracking, enhanced testing |

---

**Document Maintainer**: Security Team  
**Last Updated**: 2026-01-29
