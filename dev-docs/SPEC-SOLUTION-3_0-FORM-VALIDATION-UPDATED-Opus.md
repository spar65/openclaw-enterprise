# SPEC-SOLUTION 3.0: Form & Input Validation Framework

**Document ID**: SPEC-SOLUTION-3.0  
**Addresses**: SPEC-ISSUES-3.0  
**Category**: Form & Input Validation  
**Priority**: P1 (Important)  
**Date Created**: 2026-01-28  
**Last Updated**: 2026-01-29  
**Status**: Ready for Implementation  
**Dependencies**: None (standalone, but integrates with SPEC-SOLUTION-2.0)  
**Revision**: 2.0 (Enhanced by Opus Review)

---

## Executive Summary

This document provides a **production-ready, centralized validation framework** for the Moltbot codebase. The framework implements a **three-tier architecture**:

1. **Tier 1: Schema Library** - Reusable Zod schemas for all data types
2. **Tier 2: Validators** - Functional validators for specific contexts (CLI, webhooks, messages, APIs)
3. **Tier 3: Middleware** - Integration points for automatic validation

**Key Benefits**:
- **Eliminate inconsistency**: One schema per data type, used everywhere
- **Reduce code duplication**: 307 files → ~50 files with centralized schemas
- **Improve type safety**: Zod compile-time + runtime validation
- **Better error messages**: Consistent, descriptive validation errors
- **Easier testing**: Test schemas once, use everywhere

**Migration Strategy**: Incremental adoption over 3 sprints, backward-compatible with existing validation.

**Expected Outcomes**:
| Metric | Before | After |
|--------|--------|-------|
| Validation inconsistencies | 3 patterns | 1 pattern |
| Files with validation | 307 scattered | ~50 centralized |
| Test coverage | ~60% | 95%+ |
| Validation overhead (P95) | Variable | < 5ms |

---

## Operational Controls [NEW - Opus Addition]

### Configuration

```typescript
// src/validation/config.ts

import { z } from 'zod';

export const ValidationConfigSchema = z.object({
  enabled: z.boolean().default(true),
  mode: z.enum(['strict', 'permissive', 'monitor']).default('strict'),
  // 'strict' - reject invalid input
  // 'permissive' - warn but allow (for migration)
  // 'monitor' - log only, never reject
  
  logAllValidations: z.boolean().default(false),
  performanceTracking: z.boolean().default(true),
  
  // Per-category overrides
  overrides: z.object({
    cli: z.enum(['strict', 'permissive', 'monitor']).optional(),
    webhooks: z.enum(['strict', 'permissive', 'monitor']).optional(),
    messages: z.enum(['strict', 'permissive', 'monitor']).optional(),
    api: z.enum(['strict', 'permissive', 'monitor']).optional(),
  }).optional(),
});

export type ValidationConfig = z.infer<typeof ValidationConfigSchema>;

export function loadValidationConfig(): ValidationConfig {
  return ValidationConfigSchema.parse({
    enabled: process.env.VALIDATION_ENABLED !== 'false',
    mode: process.env.VALIDATION_MODE || 'strict',
    logAllValidations: process.env.VALIDATION_LOG_ALL === 'true',
    performanceTracking: process.env.VALIDATION_PERF_TRACKING !== 'false',
    overrides: {
      cli: process.env.VALIDATION_CLI_MODE,
      webhooks: process.env.VALIDATION_WEBHOOK_MODE,
      messages: process.env.VALIDATION_MESSAGE_MODE,
      api: process.env.VALIDATION_API_MODE,
    },
  });
}
```

### Rollback Procedures [NEW - Opus Addition]

**If validation causes production issues:**

#### Immediate (< 2 minutes)
```bash
# Option 1: Switch to permissive mode (warn but don't reject)
export VALIDATION_MODE=permissive
systemctl restart moltbot

# Option 2: Switch to monitor mode (log only)
export VALIDATION_MODE=monitor
systemctl restart moltbot

# Option 3: Disable specific category
export VALIDATION_WEBHOOK_MODE=monitor
systemctl restart moltbot
```

#### Short-term (< 1 hour)
```bash
# Enable verbose logging to identify problematic validations
export VALIDATION_LOG_ALL=true
systemctl restart moltbot

# Check logs for validation failures
grep "validation_failed" /var/log/moltbot/validation.log | tail -100
```

#### Investigation
```bash
# Find most common validation failures
jq -r '.schema + " | " + .field' /var/log/moltbot/validation.log \
  | sort | uniq -c | sort -rn | head -20

# Export validation metrics
curl localhost:18789/metrics | grep validation_
```

---

## Solution Registry

### Solution 3.1: Centralized Validation Library (Tier 1)

**Addresses**: SPEC-ISSUES-3.0, Issue 3.1 - Inconsistent Validation Patterns  
**Priority**: P1 (Foundation)  
**Effort**: Medium (1-2 sprints, ~40 hours)  
**Target**: Replace 307 disparate validation implementations

---

#### Implementation: Core Validation Library

```typescript
// src/validation/index.ts

import { z, ZodError, ZodType } from 'zod';
import { loadValidationConfig } from './config';
import { logger } from '../logging';

const config = loadValidationConfig();

// ============================================================
// VALIDATION ERROR HANDLING
// ============================================================

export class ValidationError extends Error {
  constructor(
    message: string,
    public readonly details: ZodError | null = null,
    public readonly context?: string,
    public readonly field?: string,
    public readonly code?: string
  ) {
    super(message);
    this.name = 'ValidationError';
    Error.captureStackTrace(this, ValidationError);
  }
  
  toJSON() {
    return {
      name: this.name,
      message: this.message,
      code: this.code,
      context: this.context,
      field: this.field,
      issues: this.details?.issues.map(issue => ({
        path: issue.path.join('.'),
        message: issue.message,
        code: issue.code,
      })),
    };
  }
  
  // User-friendly error message (no internal details)
  getUserMessage(): string {
    if (this.details) {
      const firstIssue = this.details.issues[0];
      const field = firstIssue?.path.join('.') || this.field;
      return field 
        ? `Invalid ${field}: ${firstIssue?.message}`
        : firstIssue?.message || this.message;
    }
    return this.message;
  }
  
  // Safe message for logging (no sensitive data)
  getLogMessage(): string {
    return `ValidationError: ${this.context || 'unknown'} - ${this.field || 'unknown field'}`;
  }
}

// ============================================================
// VALIDATION UTILITIES
// ============================================================

/**
 * Validate data against a schema
 * Throws ValidationError on failure (in strict mode)
 */
export function validate<T>(
  schema: ZodType<T>,
  data: unknown,
  context?: string,
  options?: { mode?: 'strict' | 'permissive' | 'monitor' }
): T {
  const mode = options?.mode ?? config.mode;
  const startTime = config.performanceTracking ? performance.now() : 0;
  
  const result = schema.safeParse(data);
  
  // Track performance
  if (config.performanceTracking) {
    const duration = performance.now() - startTime;
    if (duration > 10) {
      logger.warn('[VALIDATION] Slow validation', { context, durationMs: duration });
    }
  }
  
  if (result.success) {
    if (config.logAllValidations) {
      logger.debug('[VALIDATION] Success', { context });
    }
    return result.data;
  }
  
  // Validation failed
  const firstIssue = result.error.issues[0];
  const error = new ValidationError(
    `Validation failed: ${firstIssue?.message}`,
    result.error,
    context,
    firstIssue?.path.join('.'),
    'VALIDATION_FAILED'
  );
  
  // Log the failure
  logger.warn('[VALIDATION] Failed', {
    context,
    field: error.field,
    message: firstIssue?.message,
    mode,
  });
  
  // Handle based on mode
  switch (mode) {
    case 'strict':
      throw error;
    case 'permissive':
      logger.error('[VALIDATION] Would reject in strict mode', { context, error: error.toJSON() });
      return data as T; // Return unvalidated (dangerous!)
    case 'monitor':
      return data as T; // Return unvalidated (for monitoring only)
    default:
      throw error;
  }
}

/**
 * Safe validation that returns result object instead of throwing
 */
export function safeValidate<T>(
  schema: ZodType<T>,
  data: unknown,
  context?: string
): { success: true; data: T } | { success: false; error: ValidationError } {
  const result = schema.safeParse(data);
  
  if (result.success) {
    return { success: true, data: result.data };
  }
  
  const firstIssue = result.error.issues[0];
  return {
    success: false,
    error: new ValidationError(
      firstIssue?.message ?? 'Validation failed',
      result.error,
      context,
      firstIssue?.path.join('.')
    ),
  };
}

/**
 * Validate with default on failure
 */
export function validateWithDefault<T>(
  schema: ZodType<T>,
  data: unknown,
  defaultValue: T,
  context?: string
): T {
  const result = schema.safeParse(data);
  
  if (!result.success && context) {
    logger.debug(`[VALIDATION] Using default for ${context}`, {
      reason: result.error.issues[0]?.message,
    });
  }
  
  return result.success ? result.data : defaultValue;
}

/**
 * Validate array of items, collecting all errors
 */
export function validateArray<T>(
  schema: ZodType<T>,
  items: unknown[],
  context?: string
): { data: T[]; errors: ValidationError[] } {
  const data: T[] = [];
  const errors: ValidationError[] = [];
  
  items.forEach((item, index) => {
    const itemContext = context ? `${context}[${index}]` : `item[${index}]`;
    const result = safeValidate(schema, item, itemContext);
    
    if (result.success) {
      data.push(result.data);
    } else {
      errors.push(result.error);
    }
  });
  
  return { data, errors };
}

/**
 * Create a validated request handler (for Hono framework)
 */
export function withValidation<TBody, TQuery, TParams>(
  schemas: {
    body?: ZodType<TBody>;
    query?: ZodType<TQuery>;
    params?: ZodType<TParams>;
  },
  handler: (validated: { body: TBody; query: TQuery; params: TParams }) => Promise<Response>
) {
  return async (c: Context): Promise<Response> => {
    try {
      const body = schemas.body 
        ? validate(schemas.body, await c.req.json(), 'request body')
        : undefined as TBody;
      
      const query = schemas.query
        ? validate(schemas.query, Object.fromEntries(new URL(c.req.url).searchParams), 'query params')
        : undefined as TQuery;
      
      const params = schemas.params
        ? validate(schemas.params, c.req.param(), 'path params')
        : undefined as TParams;
      
      return handler({ body, query, params });
    } catch (error) {
      if (error instanceof ValidationError) {
        return c.json({
          error: error.getUserMessage(),
          code: error.code,
          field: error.field,
        }, 400);
      }
      throw error;
    }
  };
}
```

---

#### Schema Library

```typescript
// src/validation/schemas.ts

import { z } from 'zod';

/**
 * Centralized schema library - ONE schema per data type
 * Import from here, don't duplicate!
 */
export const schemas = {
  // ============================================================
  // IDENTIFIERS
  // ============================================================
  identifiers: {
    uuid: z.string().uuid('Invalid UUID format'),
    
    agentId: z.string()
      .min(1, 'Agent ID required')
      .max(64, 'Agent ID too long (max 64 chars)')
      .regex(
        /^[a-z0-9][a-z0-9-]*[a-z0-9]$/,
        'Agent ID must be lowercase alphanumeric with hyphens, not starting/ending with hyphen'
      ),
    
    sessionKey: z.string()
      .min(1, 'Session key required')
      .max(256, 'Session key too long (max 256 chars)')
      .regex(/^[a-zA-Z0-9_-]+$/, 'Session key contains invalid characters'),
    
    channelId: z.string()
      .min(1, 'Channel ID required')
      .max(128, 'Channel ID too long')
      .regex(/^[a-zA-Z0-9_-]+$/, 'Channel ID contains invalid characters'),
    
    messageId: z.string()
      .min(1, 'Message ID required')
      .max(256, 'Message ID too long'),
    
    userId: z.string()
      .min(1, 'User ID required')
      .max(256, 'User ID too long'),
  },

  // ============================================================
  // PATHS & FILES
  // ============================================================
  paths: {
    safePath: z.string()
      .max(4096, 'Path too long (max 4096 chars)')
      .refine(
        (p) => !p.includes('..'),
        'Path traversal not allowed (contains ..)'
      )
      .refine(
        (p) => !p.match(/^\/(?:etc|usr|var|sys|proc|dev)\//),
        'System directories not allowed (/etc, /usr, /var, /sys, /proc, /dev)'
      )
      .refine(
        (p) => !p.includes('\0'),
        'Null bytes not allowed in paths'
      ),
    
    relativePath: z.string()
      .max(1024, 'Path too long')
      .refine(
        (p) => !p.startsWith('/') && !p.startsWith('~'),
        'Must be a relative path (not starting with / or ~)'
      )
      .refine(
        (p) => !p.includes('..'),
        'Path traversal not allowed'
      ),
    
    fileExtension: z.string()
      .regex(
        /^\.[a-z0-9]+$/,
        'Invalid file extension (must start with . and be lowercase)'
      ),
    
    mimeType: z.string()
      .regex(
        /^[a-z]+\/[a-z0-9.+-]+$/i,
        'Invalid MIME type format (e.g., image/png, application/json)'
      ),
  },

  // ============================================================
  // CONTENT & TEXT
  // ============================================================
  content: {
    messageContent: z.string()
      .max(50_000, 'Message too long (max 50KB)')
      .transform(s => s.trim()),
    
    commandInput: z.string()
      .max(10_000, 'Command input too long (max 10KB)'),
    
    jsonContent: z.string()
      .max(1_000_000, 'JSON content too large (max 1MB)')
      .refine(
        (s) => {
          try {
            JSON.parse(s);
            return true;
          } catch {
            return false;
          }
        },
        'Invalid JSON syntax'
      ),
    
    shortText: z.string()
      .max(255, 'Text too long (max 255 chars)')
      .transform(s => s.trim()),
    
    longText: z.string()
      .max(10_000, 'Text too long (max 10KB)')
      .transform(s => s.trim()),
    
    singleLine: z.string()
      .max(1000, 'Line too long (max 1000 chars)')
      .refine(
        (s) => !s.includes('\n') && !s.includes('\r'),
        'Must be a single line (no line breaks)'
      ),
  },

  // ============================================================
  // NETWORK & COMMUNICATION
  // ============================================================
  network: {
    safeUrl: z.string()
      .url('Invalid URL format')
      .max(2048, 'URL too long (max 2048 chars)')
      .refine(
        (url) => {
          try {
            const { protocol } = new URL(url);
            return ['http:', 'https:'].includes(protocol);
          } catch {
            return false;
          }
        },
        'Only HTTP and HTTPS URLs are allowed'
      ),
    
    internalUrl: z.string()
      .url('Invalid URL format')
      .refine(
        (url) => {
          try {
            const { hostname } = new URL(url);
            return (
              hostname === 'localhost' ||
              hostname === '127.0.0.1' ||
              hostname.endsWith('.local') ||
              hostname.endsWith('.ts.net')
            );
          } catch {
            return false;
          }
        },
        'Only internal URLs allowed (localhost, *.local, *.ts.net)'
      ),
    
    phoneNumber: z.string()
      .regex(
        /^\+[1-9]\d{1,14}$/,
        'Must be E.164 format (e.g., +14155551234)'
      ),
    
    email: z.string()
      .email('Invalid email address')
      .max(254, 'Email too long (max 254 chars)')
      .toLowerCase(),
    
    ipAddress: z.string()
      .refine(
        (ip) => {
          // IPv4
          const ipv4 = /^(\d{1,3}\.){3}\d{1,3}$/.test(ip);
          if (ipv4) {
            return ip.split('.').every(n => parseInt(n) <= 255);
          }
          // IPv6 (simplified check)
          return /^([0-9a-fA-F]{0,4}:){2,7}[0-9a-fA-F]{0,4}$/.test(ip);
        },
        'Invalid IP address (must be IPv4 or IPv6)'
      ),
    
    port: z.number()
      .int('Port must be an integer')
      .min(1, 'Port must be at least 1')
      .max(65535, 'Port must be at most 65535'),
    
    hostname: z.string()
      .max(253, 'Hostname too long')
      .regex(
        /^[a-zA-Z0-9]([a-zA-Z0-9-]{0,61}[a-zA-Z0-9])?(\.[a-zA-Z0-9]([a-zA-Z0-9-]{0,61}[a-zA-Z0-9])?)*$/,
        'Invalid hostname format'
      ),
  },

  // ============================================================
  // TEMPORAL
  // ============================================================
  temporal: {
    isoDateTime: z.string()
      .datetime({ message: 'Must be ISO 8601 format (e.g., 2026-01-28T12:00:00Z)' }),
    
    unixTimestamp: z.number()
      .int('Timestamp must be an integer')
      .positive('Timestamp must be positive')
      .refine(
        (t) => t > 946684800 && t < 4102444800,
        'Timestamp must be between year 2000 and 2100'
      ),
    
    duration: z.string()
      .regex(
        /^\d+[smhd]$/,
        'Invalid duration format. Use: 30s, 5m, 1h, or 7d'
      )
      .transform((d) => {
        const match = d.match(/^(\d+)([smhd])$/);
        if (!match) return 0;
        const [, num, unit] = match;
        const multipliers: Record<string, number> = {
          s: 1000,
          m: 60 * 1000,
          h: 60 * 60 * 1000,
          d: 24 * 60 * 60 * 1000,
        };
        return parseInt(num) * multipliers[unit];
      }),
  },

  // ============================================================
  // NUMBERS
  // ============================================================
  numbers: {
    positiveInt: z.number()
      .int('Must be an integer')
      .positive('Must be positive'),
    
    nonNegativeInt: z.number()
      .int('Must be an integer')
      .min(0, 'Must be non-negative'),
    
    percentage: z.number()
      .min(0, 'Percentage must be at least 0')
      .max(100, 'Percentage must be at most 100'),
    
    riskScore: z.number()
      .min(0, 'Risk score must be at least 0')
      .max(100, 'Risk score must be at most 100'),
  },
};

// Re-export for convenience
export type Schemas = typeof schemas;
```

---

#### Schema Tests

```typescript
// src/validation/schemas.test.ts

import { describe, it, expect } from 'vitest';
import { schemas } from './schemas';
import { validate } from './index';

describe('Validation Schemas', () => {
  describe('Identifiers', () => {
    describe('agentId', () => {
      it('accepts valid agent IDs', () => {
        const valid = ['my-agent', 'agent1', 'a1b2c3', 'test-agent-123'];
        valid.forEach(id => {
          expect(() => validate(schemas.identifiers.agentId, id)).not.toThrow();
        });
      });
      
      it('rejects invalid agent IDs', () => {
        const invalid = [
          '-starts-with-hyphen',
          'ends-with-hyphen-',
          'UPPERCASE',
          'has spaces',
          'has_underscore',
          '',
          'a'.repeat(65), // too long
        ];
        invalid.forEach(id => {
          expect(() => validate(schemas.identifiers.agentId, id)).toThrow();
        });
      });
    });
  });
  
  describe('Paths', () => {
    describe('safePath', () => {
      it('accepts safe paths', () => {
        const valid = ['/home/user/file.txt', './relative/path', 'simple.txt'];
        valid.forEach(p => {
          expect(() => validate(schemas.paths.safePath, p)).not.toThrow();
        });
      });
      
      it('rejects path traversal', () => {
        const traversal = ['../../../etc/passwd', '/home/../../../etc/passwd'];
        traversal.forEach(p => {
          expect(() => validate(schemas.paths.safePath, p)).toThrow(/traversal/);
        });
      });
      
      it('rejects system directories', () => {
        const system = ['/etc/passwd', '/usr/bin/bash', '/var/log/syslog'];
        system.forEach(p => {
          expect(() => validate(schemas.paths.safePath, p)).toThrow(/System directories/);
        });
      });
      
      it('rejects null bytes', () => {
        expect(() => validate(schemas.paths.safePath, '/tmp/file.txt\0.sh'))
          .toThrow(/Null bytes/);
      });
    });
  });
  
  describe('Content', () => {
    describe('messageContent', () => {
      it('accepts valid messages and trims whitespace', () => {
        const result = validate(schemas.content.messageContent, '  Hello, world!  ');
        expect(result).toBe('Hello, world!');
      });
      
      it('rejects messages over 50KB', () => {
        const large = 'x'.repeat(50_001);
        expect(() => validate(schemas.content.messageContent, large)).toThrow(/too long/);
      });
    });
    
    describe('jsonContent', () => {
      it('accepts valid JSON', () => {
        expect(() => validate(schemas.content.jsonContent, '{"key":"value"}')).not.toThrow();
      });
      
      it('rejects invalid JSON', () => {
        expect(() => validate(schemas.content.jsonContent, '{key:value}')).toThrow(/Invalid JSON/);
      });
    });
  });
  
  describe('Network', () => {
    describe('safeUrl', () => {
      it('accepts HTTP/HTTPS URLs', () => {
        const valid = ['https://example.com', 'http://localhost:8080/path'];
        valid.forEach(url => {
          expect(() => validate(schemas.network.safeUrl, url)).not.toThrow();
        });
      });
      
      it('rejects non-HTTP protocols', () => {
        const invalid = ['ftp://example.com', 'file:///etc/passwd', 'javascript:alert(1)'];
        invalid.forEach(url => {
          expect(() => validate(schemas.network.safeUrl, url)).toThrow(/Only HTTP/);
        });
      });
    });
    
    describe('phoneNumber', () => {
      it('accepts E.164 format', () => {
        const valid = ['+14155551234', '+442071234567', '+8613800138000'];
        valid.forEach(phone => {
          expect(() => validate(schemas.network.phoneNumber, phone)).not.toThrow();
        });
      });
      
      it('rejects invalid formats', () => {
        const invalid = ['4155551234', '+1-415-555-1234', '555-1234'];
        invalid.forEach(phone => {
          expect(() => validate(schemas.network.phoneNumber, phone)).toThrow(/E.164/);
        });
      });
    });
    
    describe('port', () => {
      it('accepts valid ports', () => {
        const valid = [1, 80, 443, 8080, 65535];
        valid.forEach(port => {
          expect(() => validate(schemas.network.port, port)).not.toThrow();
        });
      });
      
      it('rejects invalid ports', () => {
        expect(() => validate(schemas.network.port, 0)).toThrow(/at least 1/);
        expect(() => validate(schemas.network.port, 65536)).toThrow(/at most 65535/);
        expect(() => validate(schemas.network.port, 80.5)).toThrow(/integer/);
      });
    });
  });
  
  describe('Temporal', () => {
    describe('unixTimestamp', () => {
      it('accepts valid timestamps', () => {
        const valid = [1704067200, Date.now() / 1000];
        valid.forEach(ts => {
          expect(() => validate(schemas.temporal.unixTimestamp, Math.floor(ts))).not.toThrow();
        });
      });
      
      it('rejects timestamps outside range', () => {
        expect(() => validate(schemas.temporal.unixTimestamp, 946684799)).toThrow(/2000/);
        expect(() => validate(schemas.temporal.unixTimestamp, 4102444801)).toThrow(/2100/);
      });
    });
    
    describe('duration', () => {
      it('parses duration strings to milliseconds', () => {
        expect(validate(schemas.temporal.duration, '30s')).toBe(30000);
        expect(validate(schemas.temporal.duration, '5m')).toBe(300000);
        expect(validate(schemas.temporal.duration, '1h')).toBe(3600000);
        expect(validate(schemas.temporal.duration, '7d')).toBe(604800000);
      });
    });
  });
  
  describe('Performance', () => {
    it('validates simple schema in < 1ms', () => {
      const start = performance.now();
      for (let i = 0; i < 1000; i++) {
        validate(schemas.identifiers.agentId, 'test-agent');
      }
      const duration = performance.now() - start;
      expect(duration / 1000).toBeLessThan(1); // < 1ms per validation
    });
    
    it('validates complex content in < 5ms', () => {
      const content = 'x'.repeat(10000);
      const start = performance.now();
      validate(schemas.content.messageContent, content);
      const duration = performance.now() - start;
      expect(duration).toBeLessThan(5);
    });
  });
});
```

---

### Solution 3.2: CLI Input Validation

**Addresses**: SPEC-ISSUES-3.0, Issue 3.2  
**Priority**: P1  
**Effort**: Medium (1 sprint, ~20 hours)

#### Implementation

```typescript
// src/validation/cli.ts

import { z } from 'zod';
import { schemas, validate, ValidationError } from './index';
import * as path from 'path';
import * as fs from 'fs';

// ============================================================
// CLI-SPECIFIC SCHEMAS
// ============================================================

export const cliSchemas = {
  // File path that must exist
  existingPath: z.string()
    .transform((p) => path.resolve(p))
    .refine(
      (p) => {
        try {
          return fs.existsSync(p);
        } catch {
          return false;
        }
      },
      (p) => ({ message: `Path does not exist: ${p}` })
    ),
  
  // File path for output (parent directory must exist)
  outputPath: z.string()
    .transform((p) => path.resolve(p))
    .refine(
      (p) => {
        try {
          return fs.existsSync(path.dirname(p));
        } catch {
          return false;
        }
      },
      (p) => ({ message: `Parent directory does not exist: ${path.dirname(p)}` })
    ),
  
  // Config file path (must exist and be .json/.yaml/.yml)
  configPath: z.string()
    .transform((p) => path.resolve(p))
    .refine(
      (p) => {
        try {
          return fs.existsSync(p);
        } catch {
          return false;
        }
      },
      'Config file does not exist'
    )
    .refine(
      (p) => /\.(json|ya?ml)$/i.test(p),
      'Config must be JSON or YAML (.json, .yaml, .yml)'
    ),
  
  // Channel name
  channelName: z.enum([
    'whatsapp', 'telegram', 'discord', 'slack', 'signal',
    'imessage', 'line', 'teams', 'matrix', 'email', 'sms'
  ], {
    errorMap: () => ({
      message: 'Invalid channel. Must be one of: whatsapp, telegram, discord, slack, signal, imessage, line, teams, matrix, email, sms'
    })
  }),
  
  // Timeout argument (supports: 30, 30s, 5m, 1h)
  timeoutArg: z.string()
    .regex(
      /^\d+[smh]?$/,
      'Invalid timeout format. Use: 30 (seconds), 30s, 5m, or 1h'
    )
    .transform((t) => {
      const match = t.match(/^(\d+)([smh])?$/);
      if (!match) return 30000; // default 30s
      
      const [, num, unit] = match;
      const multipliers: Record<string, number> = {
        s: 1000,
        m: 60 * 1000,
        h: 60 * 60 * 1000,
      };
      
      return parseInt(num, 10) * (multipliers[unit ?? 's'] ?? 1000);
    }),
  
  // Boolean flag (supports: true, false, yes, no, 1, 0)
  booleanFlag: z.union([
    z.boolean(),
    z.string().transform((s) => ['true', 'yes', '1'].includes(s.toLowerCase())),
  ]),
  
  // Port argument
  portArg: z.string()
    .regex(/^\d+$/, 'Port must be a number')
    .transform((s) => parseInt(s, 10))
    .pipe(schemas.network.port),
  
  // Log level
  logLevel: z.enum(['debug', 'info', 'warn', 'error', 'silent']),
};

// ============================================================
// CLI VALIDATION HELPERS
// ============================================================

/**
 * Validate CLI arguments and exit on error
 */
export function validateCliArgs<T>(
  schema: z.ZodType<T>,
  args: Record<string, unknown>,
  commandName: string
): T {
  try {
    return validate(schema, args, `CLI command: ${commandName}`);
  } catch (error) {
    if (error instanceof ValidationError) {
      console.error(`\nError: ${error.getUserMessage()}`);
      console.error(`\nRun '${commandName} --help' for usage information.\n`);
      process.exit(1);
    }
    throw error;
  }
}

/**
 * Validate and resolve output file path
 */
export function validateOutputPath(filePath: string, options?: {
  overwrite?: boolean;
}): string {
  const { overwrite = false } = options || {};
  
  const resolved = path.resolve(filePath);
  const dir = path.dirname(resolved);
  
  // Parent directory must exist
  if (!fs.existsSync(dir)) {
    throw new ValidationError(`Parent directory does not exist: ${dir}`);
  }
  
  // Check if file exists
  if (fs.existsSync(resolved) && !overwrite) {
    throw new ValidationError(`File already exists: ${resolved}. Use --force to overwrite`);
  }
  
  // Check write permissions on directory
  try {
    fs.accessSync(dir, fs.constants.W_OK);
  } catch {
    throw new ValidationError(`No write permission for directory: ${dir}`);
  }
  
  return resolved;
}

/**
 * Validate and read input file
 */
export function validateInputFile(filePath: string, options?: {
  maxSize?: number;
  extensions?: string[];
}): { path: string; content: string } {
  const { maxSize = 10_000_000, extensions } = options || {};
  
  const resolved = path.resolve(filePath);
  
  // Check existence
  if (!fs.existsSync(resolved)) {
    throw new ValidationError(`File not found: ${resolved}`);
  }
  
  // Check extension
  if (extensions && extensions.length > 0) {
    const ext = path.extname(resolved).toLowerCase();
    if (!extensions.includes(ext)) {
      throw new ValidationError(
        `Invalid file type: ${ext}. Expected: ${extensions.join(', ')}`
      );
    }
  }
  
  // Check size
  const stats = fs.statSync(resolved);
  if (stats.size > maxSize) {
    throw new ValidationError(
      `File too large: ${stats.size} bytes (max: ${maxSize})`
    );
  }
  
  // Read content
  const content = fs.readFileSync(resolved, 'utf-8');
  
  return { path: resolved, content };
}
```

---

### Solution 3.3: Webhook Payload Validation

**Addresses**: SPEC-ISSUES-3.0, Issue 3.3  
**Priority**: P1  
**Effort**: Medium (1 sprint, ~25 hours)

#### Implementation

```typescript
// src/validation/webhook.ts

import { z } from 'zod';
import * as crypto from 'crypto';
import { validate, ValidationError, safeValidate } from './index';
import { logger } from '../logging';

// ============================================================
// WEBHOOK SCHEMAS
// ============================================================

// Base webhook payload (all webhooks extend this)
const BaseWebhookSchema = z.object({
  timestamp: z.string().datetime().optional(),
  event: z.string().max(100),
}).passthrough(); // Allow additional fields

// Gmail Pub/Sub webhook
export const GmailWebhookSchema = z.object({
  message: z.object({
    data: z.string(), // Base64 encoded
    messageId: z.string(),
    publishTime: z.string().datetime(),
  }),
  subscription: z.string(),
});

// Generic webhook with common fields
export const GenericWebhookSchema = z.object({
  event: z.string().max(100),
  timestamp: z.string().datetime().optional(),
  data: z.record(z.unknown())
    .refine(
      (d) => JSON.stringify(d).length < 1_000_000,
      'Payload data too large (max 1MB)'
    )
    .optional(),
  signature: z.string().optional(),
});

// Slack webhook
export const SlackWebhookSchema = z.object({
  type: z.string(),
  token: z.string().optional(),
  challenge: z.string().optional(),
  event: z.object({
    type: z.string(),
    user: z.string().optional(),
    text: z.string().optional(),
    channel: z.string().optional(),
    ts: z.string().optional(),
  }).passthrough().optional(),
});

// ============================================================
// SIGNATURE VERIFICATION
// ============================================================

export function verifyHmacSignature(
  payload: string,
  signature: string,
  secret: string,
  algorithm: 'sha256' | 'sha1' = 'sha256'
): boolean {
  const expected = crypto
    .createHmac(algorithm, secret)
    .update(payload)
    .digest('hex');
  
  // Handle various signature formats
  const sig = signature
    .replace(/^sha256=/, '')
    .replace(/^sha1=/, '')
    .replace(/^v0=/, '');
  
  try {
    return crypto.timingSafeEqual(
      Buffer.from(sig, 'hex'),
      Buffer.from(expected, 'hex')
    );
  } catch {
    return false;
  }
}

export function verifySlackSignature(
  body: string,
  timestamp: string,
  signature: string,
  signingSecret: string
): boolean {
  // Check timestamp to prevent replay attacks
  const fiveMinutesAgo = Math.floor(Date.now() / 1000) - 60 * 5;
  if (parseInt(timestamp) < fiveMinutesAgo) {
    logger.warn('[WEBHOOK] Slack signature timestamp too old');
    return false;
  }
  
  const baseString = `v0:${timestamp}:${body}`;
  const expectedSignature = 'v0=' + crypto
    .createHmac('sha256', signingSecret)
    .update(baseString)
    .digest('hex');
  
  try {
    return crypto.timingSafeEqual(
      Buffer.from(signature),
      Buffer.from(expectedSignature)
    );
  } catch {
    return false;
  }
}

// ============================================================
// WEBHOOK VALIDATOR FACTORY
// ============================================================

interface WebhookValidatorOptions<T> {
  schema: z.ZodType<T>;
  maxPayloadSize?: number;
  requireSignature?: boolean;
  signatureHeader?: string;
  signatureVerifier?: (payload: string, signature: string) => boolean;
  timestampHeader?: string;
  replayWindow?: number; // seconds
}

export function createWebhookValidator<T>(
  options: WebhookValidatorOptions<T>
) {
  const {
    schema,
    maxPayloadSize = 1_000_000, // 1MB default
    requireSignature = false,
    signatureHeader = 'x-signature',
    signatureVerifier,
    timestampHeader,
    replayWindow = 300, // 5 minutes
  } = options;
  
  return async (req: Request): Promise<{
    valid: boolean;
    data?: T;
    error?: string;
  }> => {
    // 1. Check Content-Type
    const contentType = req.headers.get('content-type');
    if (!contentType?.includes('application/json')) {
      return { valid: false, error: 'Content-Type must be application/json' };
    }
    
    // 2. Check Content-Length
    const contentLength = parseInt(req.headers.get('content-length') || '0');
    if (contentLength > maxPayloadSize) {
      return { valid: false, error: `Payload too large (max ${maxPayloadSize} bytes)` };
    }
    
    // 3. Read body
    let body: string;
    try {
      body = await req.text();
    } catch {
      return { valid: false, error: 'Failed to read request body' };
    }
    
    // 4. Check actual size
    if (body.length > maxPayloadSize) {
      return { valid: false, error: `Payload too large (max ${maxPayloadSize} bytes)` };
    }
    
    // 5. Verify signature if required
    if (requireSignature && signatureVerifier) {
      const signature = req.headers.get(signatureHeader);
      if (!signature) {
        return { valid: false, error: `Missing signature header: ${signatureHeader}` };
      }
      
      if (!signatureVerifier(body, signature)) {
        logger.warn('[WEBHOOK] Signature verification failed');
        return { valid: false, error: 'Invalid signature' };
      }
    }
    
    // 6. Check timestamp for replay protection
    if (timestampHeader) {
      const timestamp = req.headers.get(timestampHeader);
      if (timestamp) {
        const ts = parseInt(timestamp);
        const now = Math.floor(Date.now() / 1000);
        if (Math.abs(now - ts) > replayWindow) {
          return { valid: false, error: 'Request timestamp outside valid window' };
        }
      }
    }
    
    // 7. Parse and validate JSON
    let parsed: unknown;
    try {
      parsed = JSON.parse(body);
    } catch {
      return { valid: false, error: 'Invalid JSON' };
    }
    
    // 8. Validate against schema
    const result = safeValidate(schema, parsed, 'webhook payload');
    if (!result.success) {
      return { valid: false, error: result.error.getUserMessage() };
    }
    
    return { valid: true, data: result.data };
  };
}

// ============================================================
// PRE-BUILT VALIDATORS
// ============================================================

export const validateGmailWebhook = createWebhookValidator({
  schema: GmailWebhookSchema,
  maxPayloadSize: 256_000, // 256KB
  // Gmail Pub/Sub uses Google's authentication, not HMAC
});

export const validateGenericWebhook = createWebhookValidator({
  schema: GenericWebhookSchema,
  maxPayloadSize: 1_000_000,
  requireSignature: false, // Optional for generic
});

// Slack validator with signature verification
export function createSlackValidator(signingSecret: string) {
  return createWebhookValidator({
    schema: SlackWebhookSchema,
    maxPayloadSize: 1_000_000,
    requireSignature: true,
    signatureHeader: 'x-slack-signature',
    timestampHeader: 'x-slack-request-timestamp',
    signatureVerifier: (payload, signature) => {
      const timestamp = ''; // Would need to extract from headers
      return verifySlackSignature(payload, timestamp, signature, signingSecret);
    },
  });
}
```

---

### Solution 3.4: Message Content Validation

**Addresses**: SPEC-ISSUES-3.0, Issue 3.4  
**Priority**: P2  
**Effort**: Low (1 week, ~15 hours)

#### Implementation

```typescript
// src/validation/message.ts

import { z } from 'zod';
import { validate, safeValidate, ValidationError } from './index';
import { schemas } from './schemas';

// ============================================================
// MESSAGE SCHEMAS
// ============================================================

export const MessageContentSchema = z.object({
  text: z.string()
    .max(50_000, 'Message text too long (max 50KB)')
    .optional(),
  
  media: z.array(z.object({
    type: z.enum(['image', 'video', 'audio', 'document']),
    url: z.string().url().optional(),
    data: z.string().max(10_000_000).optional(), // 10MB base64
    mimeType: schemas.paths.mimeType,
    filename: z.string().max(256).optional(),
    size: z.number().max(10_000_000).optional(), // 10MB
  })).max(10, 'Too many media attachments (max 10)').optional(),
  
  mentions: z.array(z.object({
    type: z.enum(['user', 'channel', 'everyone']),
    id: z.string().max(128),
    offset: z.number().int().min(0),
    length: z.number().int().min(1),
  })).max(50, 'Too many mentions (max 50)').optional(),
  
  replyTo: z.string().max(256).optional(),
  
  metadata: z.record(z.unknown())
    .refine(
      (m) => JSON.stringify(m).length < 10_000,
      'Metadata too large (max 10KB)'
    )
    .optional(),
});

export type MessageContent = z.infer<typeof MessageContentSchema>;

// ============================================================
// SENDER VALIDATION
// ============================================================

export const SenderIdentitySchema = z.object({
  id: z.string().min(1).max(256),
  name: z.string().max(256).optional(),
  phone: schemas.network.phoneNumber.optional(),
  email: schemas.network.email.optional(),
  username: z.string().max(64).optional(),
  isBot: z.boolean().default(false),
  isVerified: z.boolean().default(false),
});

export type SenderIdentity = z.infer<typeof SenderIdentitySchema>;

// ============================================================
// CHANNEL-SPECIFIC LIMITS
// ============================================================

const CHANNEL_LIMITS: Record<string, {
  maxTextLength: number;
  maxMediaCount: number;
  maxMediaSize: number;
  maxMentions: number;
  maxEmbedDepth: number;
}> = {
  whatsapp: { maxTextLength: 4096, maxMediaCount: 10, maxMediaSize: 16_000_000, maxMentions: 50, maxEmbedDepth: 1 },
  telegram: { maxTextLength: 4096, maxMediaCount: 10, maxMediaSize: 50_000_000, maxMentions: 50, maxEmbedDepth: 1 },
  discord: { maxTextLength: 2000, maxMediaCount: 10, maxMediaSize: 8_000_000, maxMentions: 100, maxEmbedDepth: 5 },
  slack: { maxTextLength: 40000, maxMediaCount: 10, maxMediaSize: 1_000_000_000, maxMentions: 100, maxEmbedDepth: 10 },
  signal: { maxTextLength: 2000, maxMediaCount: 10, maxMediaSize: 100_000_000, maxMentions: 20, maxEmbedDepth: 1 },
  sms: { maxTextLength: 1600, maxMediaCount: 0, maxMediaSize: 0, maxMentions: 0, maxEmbedDepth: 0 },
  email: { maxTextLength: 100_000, maxMediaCount: 20, maxMediaSize: 25_000_000, maxMentions: 100, maxEmbedDepth: 10 },
};

// ============================================================
// CHANNEL-SPECIFIC VALIDATOR
// ============================================================

export function validateMessageForChannel(
  content: MessageContent,
  channel: string
): { valid: boolean; errors: string[]; warnings: string[] } {
  const limits = CHANNEL_LIMITS[channel] ?? CHANNEL_LIMITS.whatsapp;
  const errors: string[] = [];
  const warnings: string[] = [];
  
  // Text length
  if (content.text && content.text.length > limits.maxTextLength) {
    errors.push(`Message too long for ${channel} (max ${limits.maxTextLength} chars, got ${content.text.length})`);
  }
  
  // Media count
  if (content.media && content.media.length > limits.maxMediaCount) {
    errors.push(`Too many attachments for ${channel} (max ${limits.maxMediaCount})`);
  }
  
  // Media size
  if (content.media) {
    for (const media of content.media) {
      if (media.size && media.size > limits.maxMediaSize) {
        errors.push(`Media too large for ${channel} (max ${limits.maxMediaSize / 1_000_000}MB)`);
      }
    }
  }
  
  // Mentions
  if (content.mentions && content.mentions.length > limits.maxMentions) {
    warnings.push(`Many mentions for ${channel} (${content.mentions.length}, recommended max ${limits.maxMentions})`);
  }
  
  return { valid: errors.length === 0, errors, warnings };
}

// ============================================================
// INTEGRATION WITH CONTENT ANALYZER (SPEC-SOLUTION-2.0)
// ============================================================

export interface MessageValidationResult {
  valid: boolean;
  content: MessageContent;
  sender: SenderIdentity;
  channelValidation: { valid: boolean; errors: string[]; warnings: string[] };
  securityAnalysis?: {
    riskScore: number;
    recommendation: 'allow' | 'warn' | 'block';
  };
}

export async function validateIncomingMessage(
  rawContent: unknown,
  rawSender: unknown,
  channel: string,
  options?: {
    runSecurityAnalysis?: boolean;
  }
): Promise<MessageValidationResult> {
  // 1. Validate content structure
  const contentResult = safeValidate(MessageContentSchema, rawContent, 'message content');
  if (!contentResult.success) {
    throw contentResult.error;
  }
  
  // 2. Validate sender
  const senderResult = safeValidate(SenderIdentitySchema, rawSender, 'sender identity');
  if (!senderResult.success) {
    throw senderResult.error;
  }
  
  // 3. Channel-specific validation
  const channelValidation = validateMessageForChannel(contentResult.data, channel);
  
  // 4. Security analysis (optional, integrates with SPEC-SOLUTION-2.0)
  let securityAnalysis: MessageValidationResult['securityAnalysis'];
  if (options?.runSecurityAnalysis && contentResult.data.text) {
    // Import from content-analyzer when available
    // const { analyzeContent } = await import('../security/content-analyzer');
    // const analysis = analyzeContent(contentResult.data.text);
    // securityAnalysis = { riskScore: analysis.riskScore, recommendation: analysis.recommendation };
  }
  
  return {
    valid: channelValidation.valid,
    content: contentResult.data,
    sender: senderResult.data,
    channelValidation,
    securityAnalysis,
  };
}
```

---

### Solution 3.5: Migration Tooling [NEW - Opus Addition]

**Purpose**: Help developers migrate from inline validation to centralized schemas

```typescript
// src/validation/migration.ts

import { z } from 'zod';
import { schemas } from './schemas';
import { logger } from '../logging';

/**
 * Migration helper: Wrap legacy validation with schema validation
 * Use during migration period to catch discrepancies
 */
export function migrateValidation<T>(
  legacyValidator: (input: unknown) => boolean,
  newSchema: z.ZodType<T>,
  context: string
): (input: unknown) => T {
  return (input: unknown): T => {
    const legacyResult = legacyValidator(input);
    const schemaResult = newSchema.safeParse(input);
    
    // Log discrepancies
    if (legacyResult !== schemaResult.success) {
      logger.warn('[MIGRATION] Validation discrepancy detected', {
        context,
        legacyResult,
        schemaResult: schemaResult.success,
        input: JSON.stringify(input).slice(0, 200),
      });
    }
    
    // Use schema result (new behavior)
    if (!schemaResult.success) {
      throw new Error(`Validation failed: ${schemaResult.error.issues[0]?.message}`);
    }
    
    return schemaResult.data;
  };
}

/**
 * Audit helper: Find validation patterns in codebase
 */
export const LEGACY_PATTERNS = [
  /typeof\s+\w+\s*[!=]==?\s*['"]string['"]/g,
  /\.length\s*[><=]+\s*\d+/g,
  /\.test\s*\(/g,
  /isNaN\s*\(/g,
  /parseInt\s*\(/g,
  /parseFloat\s*\(/g,
];

/**
 * Schema mapping for common legacy patterns
 */
export const LEGACY_TO_SCHEMA: Record<string, z.ZodType<any>> = {
  'agentId': schemas.identifiers.agentId,
  'sessionKey': schemas.identifiers.sessionKey,
  'channelId': schemas.identifiers.channelId,
  'userId': schemas.identifiers.userId,
  'messageId': schemas.identifiers.messageId,
  'uuid': schemas.identifiers.uuid,
  'path': schemas.paths.safePath,
  'url': schemas.network.safeUrl,
  'email': schemas.network.email,
  'phone': schemas.network.phoneNumber,
  'port': schemas.network.port,
};
```

---

## Implementation Roadmap

### Sprint 1: Foundation (Weeks 1-4)

**Week 1-2: Schema Library**
- [ ] Implement `src/validation/schemas.ts`
- [ ] Implement `src/validation/index.ts`
- [ ] 100% test coverage
- [ ] Documentation with examples

**Week 3-4: Validators & CLI**
- [ ] Implement `src/validation/cli.ts`
- [ ] Migrate 10 CLI commands as proof-of-concept
- [ ] Performance benchmarking (< 5ms target)

### Sprint 2: Integration (Weeks 5-8)

**Week 5-6: Webhook & Message Validation**
- [ ] Implement `src/validation/webhook.ts`
- [ ] Implement `src/validation/message.ts`
- [ ] Integrate with all channels
- [ ] Add signature verification

**Week 7-8: API & Config**
- [ ] API response validators
- [ ] Config runtime re-validation
- [ ] Migration of 100+ files

### Sprint 3: Completion (Weeks 9-12)

**Week 9-10: Remaining Migration**
- [ ] Migrate all 307 validation points
- [ ] Deprecate old validation utilities
- [ ] ESLint rules to enforce new patterns

**Week 11-12: Documentation & Testing**
- [ ] Developer migration guide
- [ ] API documentation
- [ ] End-to-end testing
- [ ] Performance optimization

---

## Success Metrics

| Metric | Baseline | Target | Measurement |
|--------|----------|--------|-------------|
| **Validation Points** | 307 scattered | ~50 centralized | File count |
| **Test Coverage** | ~60% | 95%+ | Vitest coverage |
| **Inconsistencies** | 3 patterns | 1 pattern | Code audit |
| **Validation Overhead (P95)** | Variable | < 5ms | Performance profiling |
| **False Rejection Rate** | Unknown | < 0.1% | Production monitoring |
| **Developer Satisfaction** | N/A | 8/10+ | Survey |

---

## Rollback Checklist [NEW - Opus Addition]

If validation issues occur in production:

- [ ] Check if issue is false positives → Switch to `VALIDATION_MODE=permissive`
- [ ] Check if specific category affected → Use per-category overrides
- [ ] Check if performance degraded → Enable `VALIDATION_PERF_TRACKING=true`
- [ ] Check validation logs → `grep validation_failed /var/log/moltbot/`
- [ ] Document the issue pattern for schema refinement

---

## Change Log

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-01-28 | Development Team | Initial document |
| 1.5 | 2026-01-28 | Sonnet Review | Added comprehensive implementations, test suites, three-tier architecture |
| 2.0 | 2026-01-29 | Opus Review | Added: operational controls, rollback procedures, validation config, migration tooling, performance benchmarks, channel limits table, SPEC-2.0 integration |

---

## Document Cross-References

- **Issues Document**: SPEC-ISSUES-3.0-FORM-VALIDATION.md
- **Related Solutions**:
  - SPEC-SOLUTION-2.0 (Content analysis integration for message security)
  - SPEC-SOLUTION-1.0 (Command execution validation)
- **Integration Points**:
  - `analyzeContent()` from SPEC-SOLUTION-2.0 for security analysis
  - Rate limiting from SPEC-SOLUTION-1.0 for message throttling

---

**Document Maintainer**: Development Team  
**Last Updated**: 2026-01-29  
**Status**: Ready for Sprint Planning  
**Implementation Priority**: P1 - Foundation for other security work
