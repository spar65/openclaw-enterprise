# SPEC-SOLUTION 4.0: Technical Debt Reduction

**Document ID**: SPEC-SOLUTION-4.0  
**Addresses**: SPEC-ISSUES-4.0  
**Category**: Technical Debt  
**Priority**: P2 (Important)  
**Date Created**: 2026-01-28  
**Last Updated**: 2026-01-29  
**Status**: Ready for Implementation  
**Dependencies**: None (foundational)  
**Revision**: 2.0 (Enhanced by Opus Review)

---

## Executive Summary

This document provides **systematic strategies and production-ready solutions** for reducing technical debt in the Moltbot codebase. The approach emphasizes:

1. **Automated detection** - CI/CD gates that prevent new debt
2. **Incremental migration** - Low-risk, measurable progress
3. **Rollback capability** - Every change can be reverted safely
4. **Business alignment** - Priorities based on risk and ROI

**Expected Outcomes**:

| Metric | Current | Target (Q2 2025) | ROI |
|--------|---------|------------------|-----|
| Technical Debt Score | 6.2/10 | 3.4/10 | 45% reduction |
| `any` occurrences | 295 | <100 | 66% reduction |
| Test coverage (security) | ~70% | 95% | 36% improvement |
| Bug introduction rate | 2/sprint | <1/sprint | 50% reduction |
| Debugging time | +40% overhead | Baseline | 40% savings |

**Investment Required**: ~160 developer hours over 6 sprints  
**Expected Savings**: ~240 hours/year in reduced debugging and maintenance

---

## Operational Controls [NEW - Opus]

### Configuration

```typescript
// src/debt-reduction/config.ts

export interface DebtReductionConfig {
  // Type safety enforcement
  typescript: {
    strictMode: boolean;
    noImplicitAny: boolean;
    allowedAnyLocations: string[];  // Files exempt from any rules
  };
  
  // File operations
  fileOps: {
    requireAtomicWrites: boolean;
    requireErrorHandling: boolean;
    maxFileSizeBytes: number;
  };
  
  // Coverage requirements
  coverage: {
    global: number;
    security: number;
    core: number;
    tests: number;
  };
  
  // Enforcement mode
  enforcement: 'strict' | 'warn' | 'off';
}

export const defaultConfig: DebtReductionConfig = {
  typescript: {
    strictMode: true,
    noImplicitAny: true,
    allowedAnyLocations: [
      'src/**/*.test.ts',      // Tests can use any (temporarily)
      'src/types/vendor/*.ts', // Vendor type definitions
    ],
  },
  fileOps: {
    requireAtomicWrites: true,
    requireErrorHandling: true,
    maxFileSizeBytes: 10_000_000, // 10MB
  },
  coverage: {
    global: 70,
    security: 95,
    core: 85,
    tests: 60,
  },
  enforcement: 'strict',
};
```

### Rollback Procedures [NEW - Opus]

**If debt reduction changes cause issues:**

#### Immediate (< 5 minutes)
```bash
# Revert to last known good commit
git revert HEAD --no-commit
git checkout HEAD~1 -- src/affected-module/

# Or disable enforcement temporarily
export DEBT_ENFORCEMENT=off
pnpm dev
```

#### Short-term (< 1 hour)
```bash
# Check which rules are failing
pnpm lint:debt --verbose

# Disable specific rule
# In .eslintrc.js, change 'error' to 'warn'
```

#### Investigation
```bash
# Find recently introduced issues
git log --oneline -20 --stat | grep "any"
pnpm type-check --listFilesOnly
```

---

## Solution Registry

### Solution 4.1: Type Safety Improvement

**Addresses**: Issue 4.1 - Excessive `any` Usage (295 occurrences)  
**Priority**: P1 (Security modules), P2 (Others)  
**Effort**: High (3 sprints for 66% reduction)

---

#### Phase 1: Automated Detection & Prevention

```javascript
// .eslintrc.js - Type safety rules

module.exports = {
  parser: '@typescript-eslint/parser',
  parserOptions: {
    project: './tsconfig.json',
    tsconfigRootDir: __dirname,
  },
  plugins: ['@typescript-eslint'],
  rules: {
    // Core any prevention
    '@typescript-eslint/no-explicit-any': ['error', {
      fixToUnknown: true,
      ignoreRestArgs: false,
    }],
    '@typescript-eslint/no-unsafe-assignment': 'error',
    '@typescript-eslint/no-unsafe-member-access': 'error',
    '@typescript-eslint/no-unsafe-call': 'error',
    '@typescript-eslint/no-unsafe-return': 'error',
    '@typescript-eslint/no-unsafe-argument': 'error',
    
    // Strict null checks
    '@typescript-eslint/strict-boolean-expressions': 'warn',
    '@typescript-eslint/no-unnecessary-condition': 'warn',
  },
  overrides: [
    {
      // Relaxed rules for tests (temporary)
      files: ['**/*.test.ts', '**/*.spec.ts'],
      rules: {
        '@typescript-eslint/no-explicit-any': 'warn',
        '@typescript-eslint/no-unsafe-assignment': 'warn',
      },
    },
    {
      // Strict rules for security modules
      files: ['src/security/**/*.ts', 'src/agents/bash-tools*.ts'],
      rules: {
        '@typescript-eslint/no-explicit-any': 'error',
        '@typescript-eslint/no-unsafe-assignment': 'error',
        '@typescript-eslint/no-unsafe-member-access': 'error',
      },
    },
  ],
};
```

---

#### Phase 2: Type Replacement Patterns

```typescript
// src/utils/type-safety.ts

import { z } from 'zod';

// ============================================================
// PATTERN 1: Replace `any` with `unknown` + Type Guard
// ============================================================

// ❌ BEFORE (unsafe)
function processData(data: any): string {
  return data.name; // No type checking
}

// ✅ AFTER (safe)
function processData(data: unknown): string {
  if (!isValidData(data)) {
    throw new TypeError('Invalid data structure');
  }
  return data.name; // Type-safe after guard
}

interface ValidData {
  name: string;
  id: number;
}

function isValidData(data: unknown): data is ValidData {
  return (
    typeof data === 'object' &&
    data !== null &&
    'name' in data &&
    'id' in data &&
    typeof (data as ValidData).name === 'string' &&
    typeof (data as ValidData).id === 'number'
  );
}

// ============================================================
// PATTERN 2: Zod Schema Validation (Preferred for External Data)
// ============================================================

// ❌ BEFORE
async function fetchUser(id: string): Promise<any> {
  const res = await fetch(`/api/users/${id}`);
  return res.json(); // Unknown structure!
}

// ✅ AFTER
const UserSchema = z.object({
  id: z.string().uuid(),
  name: z.string().min(1).max(100),
  email: z.string().email(),
  role: z.enum(['admin', 'user', 'guest']),
  createdAt: z.string().datetime(),
});

type User = z.infer<typeof UserSchema>;

async function fetchUser(id: string): Promise<User> {
  const res = await fetch(`/api/users/${id}`);
  const data = await res.json();
  return UserSchema.parse(data); // Throws if invalid
}

// Safe version that doesn't throw
async function fetchUserSafe(id: string): Promise<User | null> {
  const res = await fetch(`/api/users/${id}`);
  const data = await res.json();
  const result = UserSchema.safeParse(data);
  return result.success ? result.data : null;
}

// ============================================================
// PATTERN 3: Generic Types (For Reusable Functions)
// ============================================================

// ❌ BEFORE
function wrapValue(value: any): { value: any; timestamp: number } {
  return { value, timestamp: Date.now() };
}

// ✅ AFTER
function wrapValue<T>(value: T): { value: T; timestamp: number } {
  return { value, timestamp: Date.now() };
}

// With constraints
function wrapSerializable<T extends Record<string, unknown>>(
  value: T
): { value: T; serialized: string } {
  return { value, serialized: JSON.stringify(value) };
}

// ============================================================
// PATTERN 4: Assertion Functions (For Runtime Checks)
// ============================================================

// ❌ BEFORE
const config = loadConfig() as any;
const port = config.port as number;

// ✅ AFTER
function assertNumber(value: unknown, name: string): number {
  if (typeof value !== 'number' || Number.isNaN(value)) {
    throw new TypeError(`Expected ${name} to be a number, got ${typeof value}`);
  }
  return value;
}

function assertString(value: unknown, name: string): string {
  if (typeof value !== 'string') {
    throw new TypeError(`Expected ${name} to be a string, got ${typeof value}`);
  }
  return value;
}

function assertDefined<T>(value: T | null | undefined, name: string): T {
  if (value === null || value === undefined) {
    throw new TypeError(`Expected ${name} to be defined`);
  }
  return value;
}

const config = loadConfig();
const port = assertNumber(config.port, 'config.port');

// ============================================================
// PATTERN 5: Record Types (For Dynamic Objects)
// ============================================================

// ❌ BEFORE
function processHeaders(headers: any) {
  for (const key in headers) {
    console.log(key, headers[key]);
  }
}

// ✅ AFTER
function processHeaders(headers: Record<string, string>) {
  for (const [key, value] of Object.entries(headers)) {
    console.log(key, value);
  }
}

// For unknown structure
function processUnknownObject(obj: Record<string, unknown>) {
  for (const [key, value] of Object.entries(obj)) {
    if (typeof value === 'string') {
      console.log(`String: ${key} = ${value}`);
    } else if (typeof value === 'number') {
      console.log(`Number: ${key} = ${value}`);
    }
  }
}

// ============================================================
// PATTERN 6: Discriminated Unions (For Variant Types)
// ============================================================

// ❌ BEFORE
function handleEvent(event: any) {
  if (event.type === 'message') {
    processMessage(event.text);
  } else if (event.type === 'reaction') {
    processReaction(event.emoji);
  }
}

// ✅ AFTER
type MessageEvent = {
  type: 'message';
  text: string;
  sender: string;
};

type ReactionEvent = {
  type: 'reaction';
  emoji: string;
  messageId: string;
};

type AppEvent = MessageEvent | ReactionEvent;

function handleEvent(event: AppEvent) {
  switch (event.type) {
    case 'message':
      processMessage(event.text); // TypeScript knows event.text exists
      break;
    case 'reaction':
      processReaction(event.emoji); // TypeScript knows event.emoji exists
      break;
  }
}
```

---

#### Phase 3: Security Module Migration (Priority)

```typescript
// src/security/audit.ts - BEFORE/AFTER

// ============================================================
// BEFORE: Unsafe audit logging
// ============================================================

// ❌ OLD CODE
function logSecurityEvent(event: any) {
  const entry = {
    timestamp: Date.now(),
    ...event,  // Spread unknown object - dangerous!
  };
  writeAuditLog(JSON.stringify(entry));
}

// ============================================================
// AFTER: Type-safe audit logging
// ============================================================

import { z } from 'zod';

// Define all possible security event types
const SecurityEventSchema = z.discriminatedUnion('type', [
  z.object({
    type: z.literal('authentication'),
    userId: z.string(),
    success: z.boolean(),
    method: z.enum(['password', 'token', 'oauth']),
    ip: z.string().ip().optional(),
  }),
  z.object({
    type: z.literal('authorization'),
    userId: z.string(),
    resource: z.string(),
    action: z.enum(['read', 'write', 'delete', 'execute']),
    allowed: z.boolean(),
  }),
  z.object({
    type: z.literal('command_execution'),
    userId: z.string(),
    command: z.string(),
    allowed: z.boolean(),
    riskScore: z.number().min(0).max(100),
  }),
  z.object({
    type: z.literal('rate_limit'),
    userId: z.string(),
    endpoint: z.string(),
    blocked: z.boolean(),
  }),
]);

type SecurityEvent = z.infer<typeof SecurityEventSchema>;

interface AuditEntry {
  id: string;
  timestamp: number;
  event: SecurityEvent;
  metadata: {
    version: string;
    environment: string;
  };
}

// ✅ NEW CODE - Fully type-safe
function logSecurityEvent(event: SecurityEvent): void {
  // Validate at runtime (defense in depth)
  const validated = SecurityEventSchema.parse(event);
  
  const entry: AuditEntry = {
    id: crypto.randomUUID(),
    timestamp: Date.now(),
    event: validated,
    metadata: {
      version: process.env.APP_VERSION ?? 'unknown',
      environment: process.env.NODE_ENV ?? 'development',
    },
  };
  
  writeAuditLog(JSON.stringify(entry));
}

// Type-safe event creators
export function authenticationEvent(
  userId: string,
  success: boolean,
  method: 'password' | 'token' | 'oauth',
  ip?: string
): SecurityEvent {
  return { type: 'authentication', userId, success, method, ip };
}

export function commandExecutionEvent(
  userId: string,
  command: string,
  allowed: boolean,
  riskScore: number
): SecurityEvent {
  return { type: 'command_execution', userId, command, allowed, riskScore };
}
```

---

#### Migration Tracking Script [NEW - Opus]

```typescript
// scripts/track-any-usage.ts

import { execSync } from 'child_process';
import * as fs from 'fs';

interface AnyUsageReport {
  date: string;
  total: number;
  byCategory: {
    security: number;
    core: number;
    external: number;
    tests: number;
    other: number;
  };
  byFile: Array<{ file: string; count: number; category: string }>;
}

function categorizeFile(file: string): string {
  if (file.includes('/security/')) return 'security';
  if (file.includes('.test.ts') || file.includes('.spec.ts')) return 'tests';
  if (file.includes('/agents/') || file.includes('/gateway/')) return 'core';
  if (file.includes('/api/') || file.includes('/external/')) return 'external';
  return 'other';
}

function generateReport(): AnyUsageReport {
  const output = execSync(
    'grep -rn "any" --include="*.ts" src/ | grep -E "(: any|as any|<any>)"',
    { encoding: 'utf-8' }
  ).trim();
  
  const lines = output.split('\n').filter(Boolean);
  const byFile: Map<string, number> = new Map();
  
  for (const line of lines) {
    const file = line.split(':')[0];
    byFile.set(file, (byFile.get(file) ?? 0) + 1);
  }
  
  const categoryCounts = { security: 0, core: 0, external: 0, tests: 0, other: 0 };
  const fileReports: AnyUsageReport['byFile'] = [];
  
  for (const [file, count] of byFile) {
    const category = categorizeFile(file);
    categoryCounts[category as keyof typeof categoryCounts] += count;
    fileReports.push({ file, count, category });
  }
  
  return {
    date: new Date().toISOString().split('T')[0],
    total: lines.length,
    byCategory: categoryCounts,
    byFile: fileReports.sort((a, b) => b.count - a.count),
  };
}

// Generate and save report
const report = generateReport();
const historyPath = 'metrics/any-usage-history.json';

let history: AnyUsageReport[] = [];
if (fs.existsSync(historyPath)) {
  history = JSON.parse(fs.readFileSync(historyPath, 'utf-8'));
}
history.push(report);
fs.writeFileSync(historyPath, JSON.stringify(history, null, 2));

console.log(`
╔════════════════════════════════════════════╗
║        ANY USAGE REPORT - ${report.date}        ║
╠════════════════════════════════════════════╣
║ Total: ${report.total.toString().padStart(3)}                                  ║
║                                            ║
║ By Category:                               ║
║   Security: ${report.byCategory.security.toString().padStart(3)} ${report.byCategory.security === 0 ? '✅' : '⚠️'}                          ║
║   Core:     ${report.byCategory.core.toString().padStart(3)}                            ║
║   External: ${report.byCategory.external.toString().padStart(3)}                            ║
║   Tests:    ${report.byCategory.tests.toString().padStart(3)}                            ║
║   Other:    ${report.byCategory.other.toString().padStart(3)}                            ║
╠════════════════════════════════════════════╣
║ Top 5 Files:                               ║
${report.byFile.slice(0, 5).map(f => 
  `║   ${f.count.toString().padStart(2)} - ${f.file.slice(0, 35).padEnd(35)} ║`
).join('\n')}
╚════════════════════════════════════════════╝
`);
```

---

### Solution 4.2: Safe File Write Operations

**Addresses**: Issue 4.2 - File Write Operations (540 occurrences)  
**Priority**: P2  
**Effort**: Medium (1.5 sprints)

---

#### Core Implementation

```typescript
// src/utils/safe-file-ops.ts

import * as fs from 'fs/promises';
import * as fsSync from 'fs';
import * as path from 'path';
import { randomUUID } from 'crypto';
import { logger } from '../logging';

// ============================================================
// TYPES
// ============================================================

export interface WriteOptions {
  atomic?: boolean;           // Write to temp then rename (default: true)
  backup?: boolean;           // Create backup before overwrite
  mode?: number;              // File permissions (default: 0o644)
  encoding?: BufferEncoding;  // Default: utf-8
  fsync?: boolean;            // Force sync to disk (slower but safer)
}

export interface WriteResult {
  success: boolean;
  path: string;
  bytesWritten: number;
  backupPath?: string;
  error?: Error;
}

const DEFAULT_OPTIONS: Required<WriteOptions> = {
  atomic: true,
  backup: false,
  mode: 0o644,
  encoding: 'utf-8',
  fsync: false,
};

// ============================================================
// SAFE WRITE IMPLEMENTATIONS
// ============================================================

/**
 * Safely write file with atomic operation and error recovery
 */
export async function safeWriteFile(
  filePath: string,
  content: string | Buffer,
  options: WriteOptions = {}
): Promise<WriteResult> {
  const opts = { ...DEFAULT_OPTIONS, ...options };
  const resolvedPath = path.resolve(filePath);
  const dir = path.dirname(resolvedPath);
  const bytesWritten = Buffer.byteLength(content);
  
  let backupPath: string | undefined;
  
  try {
    // 1. Ensure directory exists
    await fs.mkdir(dir, { recursive: true });
    
    // 2. Create backup if requested
    if (opts.backup) {
      try {
        const stat = await fs.stat(resolvedPath);
        if (stat.isFile()) {
          backupPath = `${resolvedPath}.backup.${Date.now()}`;
          await fs.copyFile(resolvedPath, backupPath);
          logger.debug('Created backup', { backupPath });
        }
      } catch (error) {
        if ((error as NodeJS.ErrnoException).code !== 'ENOENT') {
          throw error;
        }
      }
    }
    
    // 3. Write file (atomic or direct)
    if (opts.atomic) {
      await atomicWrite(resolvedPath, content, opts);
    } else {
      await fs.writeFile(resolvedPath, content, {
        encoding: opts.encoding,
        mode: opts.mode,
      });
    }
    
    // 4. Force sync if requested
    if (opts.fsync) {
      const fd = await fs.open(resolvedPath, 'r');
      await fd.sync();
      await fd.close();
    }
    
    return {
      success: true,
      path: resolvedPath,
      bytesWritten,
      backupPath,
    };
  } catch (error) {
    logger.error('File write failed', {
      path: resolvedPath,
      error: error instanceof Error ? error.message : String(error),
    });
    
    // Attempt to restore from backup if available
    if (backupPath) {
      try {
        await fs.copyFile(backupPath, resolvedPath);
        logger.info('Restored from backup', { backupPath });
      } catch (restoreError) {
        logger.error('Backup restore failed', { backupPath });
      }
    }
    
    return {
      success: false,
      path: resolvedPath,
      bytesWritten: 0,
      backupPath,
      error: error instanceof Error ? error : new Error(String(error)),
    };
  }
}

/**
 * Atomic write: write to temp file, then rename
 */
async function atomicWrite(
  targetPath: string,
  content: string | Buffer,
  opts: Required<WriteOptions>
): Promise<void> {
  const dir = path.dirname(targetPath);
  const tempPath = path.join(
    dir,
    `.${path.basename(targetPath)}.${randomUUID()}.tmp`
  );
  
  try {
    // Write to temp file
    await fs.writeFile(tempPath, content, {
      encoding: opts.encoding,
      mode: opts.mode,
    });
    
    // Sync temp file to disk
    if (opts.fsync) {
      const fd = await fs.open(tempPath, 'r');
      await fd.sync();
      await fd.close();
    }
    
    // Atomic rename (POSIX guarantees atomicity)
    await fs.rename(tempPath, targetPath);
  } catch (error) {
    // Clean up temp file on failure
    try {
      await fs.unlink(tempPath);
    } catch {
      // Ignore cleanup errors
    }
    throw error;
  }
}

/**
 * Safely write JSON file with pretty printing option
 */
export async function safeWriteJSON<T>(
  filePath: string,
  data: T,
  options: WriteOptions & { pretty?: boolean } = {}
): Promise<WriteResult> {
  const { pretty = true, ...writeOptions } = options;
  
  let content: string;
  try {
    content = pretty
      ? JSON.stringify(data, null, 2)
      : JSON.stringify(data);
  } catch (error) {
    return {
      success: false,
      path: filePath,
      bytesWritten: 0,
      error: new Error(`JSON serialization failed: ${error}`),
    };
  }
  
  return safeWriteFile(filePath, content, writeOptions);
}

/**
 * Safely append to file with size limits
 */
export async function safeAppendFile(
  filePath: string,
  content: string,
  options: {
    maxSize?: number;
    createIfMissing?: boolean;
    encoding?: BufferEncoding;
  } = {}
): Promise<WriteResult> {
  const { maxSize, createIfMissing = true, encoding = 'utf-8' } = options;
  const resolvedPath = path.resolve(filePath);
  
  try {
    // Check current size if limit specified
    if (maxSize) {
      try {
        const stat = await fs.stat(resolvedPath);
        if (stat.size + content.length > maxSize) {
          return {
            success: false,
            path: resolvedPath,
            bytesWritten: 0,
            error: new Error(`File would exceed max size of ${maxSize} bytes`),
          };
        }
      } catch (error) {
        if ((error as NodeJS.ErrnoException).code !== 'ENOENT') {
          throw error;
        }
        if (!createIfMissing) {
          throw error;
        }
      }
    }
    
    await fs.appendFile(resolvedPath, content, { encoding });
    
    return {
      success: true,
      path: resolvedPath,
      bytesWritten: Buffer.byteLength(content, encoding),
    };
  } catch (error) {
    return {
      success: false,
      path: resolvedPath,
      bytesWritten: 0,
      error: error instanceof Error ? error : new Error(String(error)),
    };
  }
}

// ============================================================
// FILE LOCKING (For concurrent access)
// ============================================================

const locks = new Map<string, Promise<void>>();

/**
 * Execute operation with file lock
 */
export async function withFileLock<T>(
  filePath: string,
  operation: () => Promise<T>
): Promise<T> {
  const key = path.resolve(filePath);
  
  // Wait for existing lock
  while (locks.has(key)) {
    await locks.get(key);
  }
  
  // Create new lock
  let resolve: () => void;
  const lockPromise = new Promise<void>((r) => { resolve = r; });
  locks.set(key, lockPromise);
  
  try {
    return await operation();
  } finally {
    locks.delete(key);
    resolve!();
  }
}

// Usage example
export async function safeReadModifyWrite<T>(
  filePath: string,
  modifier: (data: T) => T,
  schema: { parse: (data: unknown) => T }
): Promise<WriteResult> {
  return withFileLock(filePath, async () => {
    const content = await fs.readFile(filePath, 'utf-8');
    const data = schema.parse(JSON.parse(content));
    const modified = modifier(data);
    return safeWriteJSON(filePath, modified);
  });
}
```

---

#### Migration Helper [NEW - Opus]

```typescript
// scripts/migrate-file-writes.ts

/**
 * Find all file write operations and suggest migrations
 */

import { execSync } from 'child_process';

const PATTERNS = [
  { pattern: 'fs.writeFile(', replacement: 'safeWriteFile(' },
  { pattern: 'fs.writeFileSync(', replacement: 'safeWriteFile( // TODO: await' },
  { pattern: 'writeFile(', replacement: 'safeWriteFile(' },
  { pattern: 'JSON.stringify(.*writeFile', replacement: 'safeWriteJSON(' },
];

function findUnsafeWrites(): void {
  console.log('Searching for unsafe file write operations...\n');
  
  const output = execSync(
    'grep -rn "writeFile" --include="*.ts" src/ | grep -v "safeWriteFile" | grep -v ".test.ts"',
    { encoding: 'utf-8' }
  ).trim();
  
  const lines = output.split('\n').filter(Boolean);
  
  console.log(`Found ${lines.length} potentially unsafe writes:\n`);
  
  for (const line of lines.slice(0, 20)) {
    const [location, ...codeParts] = line.split(':');
    const code = codeParts.join(':').trim();
    console.log(`  ${location}`);
    console.log(`    Current: ${code.slice(0, 60)}...`);
    console.log(`    Action:  Import and use safeWriteFile/safeWriteJSON\n`);
  }
  
  if (lines.length > 20) {
    console.log(`  ... and ${lines.length - 20} more\n`);
  }
}

findUnsafeWrites();
```

---

### Solution 4.3: Large File Refactoring

**Addresses**: Issue 4.3 - Large Files Exceeding LOC Guidelines  
**Priority**: P3  
**Effort**: Medium (ongoing)

---

#### Refactoring Strategy

```typescript
// BEFORE: src/agents/bash-tools.exec.ts (~1,200 LOC)
// Single file with all command execution logic

// AFTER: Split into focused modules

// src/agents/command-execution/index.ts (main export)
export { executeCommand, type CommandResult } from './executor';
export { validateCommand } from './validator';
export { CommandSandbox } from './sandbox';
export { CommandAudit } from './audit';

// src/agents/command-execution/executor.ts (~300 LOC)
// Core command execution

// src/agents/command-execution/validator.ts (~200 LOC)
// Command validation and allowlist checking

// src/agents/command-execution/sandbox.ts (~250 LOC)
// Sandboxing and isolation

// src/agents/command-execution/audit.ts (~150 LOC)
// Audit logging

// src/agents/command-execution/types.ts (~100 LOC)
// Shared types and interfaces
```

#### File Size Monitoring [NEW - Opus]

```typescript
// scripts/check-file-sizes.ts

import * as fs from 'fs';
import * as path from 'path';
import { glob } from 'glob';

const MAX_LOC = 700;
const WARNING_LOC = 500;

interface FileReport {
  file: string;
  lines: number;
  status: 'ok' | 'warning' | 'exceeded';
}

async function checkFileSizes(): Promise<void> {
  const files = await glob('src/**/*.ts', { ignore: ['**/*.test.ts', '**/*.d.ts'] });
  const reports: FileReport[] = [];
  
  for (const file of files) {
    const content = fs.readFileSync(file, 'utf-8');
    const lines = content.split('\n').length;
    
    reports.push({
      file: path.relative(process.cwd(), file),
      lines,
      status: lines > MAX_LOC ? 'exceeded' : lines > WARNING_LOC ? 'warning' : 'ok',
    });
  }
  
  const exceeded = reports.filter(r => r.status === 'exceeded');
  const warnings = reports.filter(r => r.status === 'warning');
  
  console.log('\n📏 FILE SIZE REPORT\n');
  
  if (exceeded.length > 0) {
    console.log(`❌ EXCEEDED (>${MAX_LOC} LOC):`);
    for (const r of exceeded.sort((a, b) => b.lines - a.lines)) {
      console.log(`   ${r.lines.toString().padStart(5)} LOC - ${r.file}`);
    }
    console.log();
  }
  
  if (warnings.length > 0) {
    console.log(`⚠️  WARNING (>${WARNING_LOC} LOC):`);
    for (const r of warnings.sort((a, b) => b.lines - a.lines)) {
      console.log(`   ${r.lines.toString().padStart(5)} LOC - ${r.file}`);
    }
    console.log();
  }
  
  console.log(`✅ ${reports.length - exceeded.length - warnings.length} files within guidelines\n`);
  
  // Exit with error if any exceeded
  if (exceeded.length > 0) {
    process.exit(1);
  }
}

checkFileSizes();
```

---

### Solution 4.4: Test Coverage Improvement

**Addresses**: Issue 4.4 - Test Coverage Gaps  
**Priority**: P1 (Security modules), P2 (Others)  
**Effort**: High (ongoing)

---

#### Coverage Configuration

```typescript
// vitest.config.ts

import { defineConfig } from 'vitest/config';

export default defineConfig({
  test: {
    coverage: {
      provider: 'v8',
      reporter: ['text', 'json', 'html'],
      reportsDirectory: './coverage',
      
      // Global thresholds
      thresholds: {
        lines: 70,
        functions: 70,
        branches: 70,
        statements: 70,
      },
      
      // Per-module thresholds (stricter for security)
      // Note: Vitest doesn't support this natively, use custom check
    },
  },
});
```

```typescript
// scripts/check-coverage.ts

import * as fs from 'fs';

interface CoverageReport {
  [file: string]: {
    lines: { total: number; covered: number; pct: number };
    functions: { total: number; covered: number; pct: number };
    branches: { total: number; covered: number; pct: number };
  };
}

const THRESHOLDS: Record<string, number> = {
  'src/security/': 95,
  'src/agents/bash-tools': 95,
  'src/gateway/': 90,
  'src/validation/': 90,
  'src/config/': 85,
  'src/channels/': 80,
  'src/cli/': 70,
  'default': 70,
};

function getThreshold(file: string): number {
  for (const [pattern, threshold] of Object.entries(THRESHOLDS)) {
    if (file.startsWith(pattern)) return threshold;
  }
  return THRESHOLDS.default;
}

function checkCoverage(): void {
  const report: CoverageReport = JSON.parse(
    fs.readFileSync('coverage/coverage-final.json', 'utf-8')
  );
  
  const failures: string[] = [];
  
  for (const [file, coverage] of Object.entries(report)) {
    const threshold = getThreshold(file);
    const lineCoverage = coverage.lines.pct;
    
    if (lineCoverage < threshold) {
      failures.push(
        `${file}: ${lineCoverage.toFixed(1)}% < ${threshold}% required`
      );
    }
  }
  
  if (failures.length > 0) {
    console.error('❌ Coverage check failed:\n');
    failures.forEach(f => console.error(`   ${f}`));
    process.exit(1);
  }
  
  console.log('✅ All coverage thresholds met');
}

checkCoverage();
```

---

### Solution 4.5: Standardized Error Handling

**Addresses**: Issue 4.6 - Inconsistent Error Handling  
**Priority**: P2  
**Effort**: Medium (1.5 sprints)

---

#### Error Class Hierarchy

```typescript
// src/errors/index.ts

/**
 * Base error class for all Moltbot errors
 */
export class MoltbotError extends Error {
  readonly code: string;
  readonly context: Record<string, unknown>;
  readonly isOperational: boolean;
  readonly timestamp: number;
  
  constructor(
    message: string,
    options: {
      code?: string;
      context?: Record<string, unknown>;
      cause?: Error;
      isOperational?: boolean;
    } = {}
  ) {
    super(message, { cause: options.cause });
    this.name = this.constructor.name;
    this.code = options.code ?? 'MOLTBOT_ERROR';
    this.context = options.context ?? {};
    this.isOperational = options.isOperational ?? true;
    this.timestamp = Date.now();
    
    Error.captureStackTrace(this, this.constructor);
  }
  
  toJSON(): Record<string, unknown> {
    return {
      name: this.name,
      code: this.code,
      message: this.message,
      context: this.context,
      timestamp: this.timestamp,
      stack: this.stack,
      cause: this.cause instanceof Error ? {
        name: this.cause.name,
        message: this.cause.message,
      } : undefined,
    };
  }
  
  // User-safe message (no internal details)
  getUserMessage(): string {
    return this.message;
  }
}

// ============================================================
// SPECIFIC ERROR TYPES
// ============================================================

export class ValidationError extends MoltbotError {
  constructor(message: string, context?: Record<string, unknown>) {
    super(message, { code: 'VALIDATION_ERROR', context });
  }
}

export class SecurityError extends MoltbotError {
  constructor(message: string, context?: Record<string, unknown>) {
    super(message, {
      code: 'SECURITY_ERROR',
      context,
      isOperational: false, // Security errors are never "expected"
    });
  }
  
  // Never expose details to user
  getUserMessage(): string {
    return 'A security error occurred';
  }
}

export class ConfigurationError extends MoltbotError {
  constructor(message: string, context?: Record<string, unknown>) {
    super(message, { code: 'CONFIG_ERROR', context });
  }
}

export class ExternalServiceError extends MoltbotError {
  readonly service: string;
  readonly statusCode?: number;
  
  constructor(
    service: string,
    message: string,
    options?: { cause?: Error; statusCode?: number }
  ) {
    super(message, {
      code: 'EXTERNAL_SERVICE_ERROR',
      context: { service, statusCode: options?.statusCode },
      cause: options?.cause,
    });
    this.service = service;
    this.statusCode = options?.statusCode;
  }
}

export class FileOperationError extends MoltbotError {
  constructor(
    operation: 'read' | 'write' | 'delete',
    path: string,
    cause?: Error
  ) {
    super(`File ${operation} failed: ${path}`, {
      code: 'FILE_OPERATION_ERROR',
      context: { operation, path },
      cause,
    });
  }
}

// ============================================================
// ERROR HANDLING UTILITIES
// ============================================================

/**
 * Wrap function with consistent error handling
 */
export function withErrorHandling<T extends (...args: unknown[]) => Promise<unknown>>(
  fn: T,
  options: {
    context?: string;
    rethrow?: boolean;
    fallback?: ReturnType<T>;
    onError?: (error: MoltbotError) => void;
  } = {}
): T {
  return (async (...args: Parameters<T>) => {
    try {
      return await fn(...args);
    } catch (error) {
      const moltbotError = error instanceof MoltbotError
        ? error
        : new MoltbotError(
            error instanceof Error ? error.message : String(error),
            {
              context: { operation: options.context },
              cause: error instanceof Error ? error : undefined,
            }
          );
      
      // Log with full context
      logger.error('Operation failed', moltbotError.toJSON());
      
      // Call error handler if provided
      options.onError?.(moltbotError);
      
      if (options.rethrow !== false) {
        throw moltbotError;
      }
      
      return options.fallback;
    }
  }) as T;
}

/**
 * Assert condition or throw
 */
export function assertCondition(
  condition: boolean,
  message: string,
  ErrorClass: typeof MoltbotError = MoltbotError
): asserts condition {
  if (!condition) {
    throw new ErrorClass(message);
  }
}
```

---

## CI/CD Integration [NEW - Opus]

```yaml
# .github/workflows/debt-check.yml

name: Technical Debt Check

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  type-safety:
    name: Type Safety Check
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v2
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'pnpm'
      
      - run: pnpm install
      - run: pnpm type-check
      
      - name: Check any usage
        run: |
          COUNT=$(grep -r "any" --include="*.ts" src/ | grep -E "(: any|as any)" | wc -l)
          echo "Total any usage: $COUNT"
          if [ $COUNT -gt 295 ]; then
            echo "❌ any usage increased! Was 295, now $COUNT"
            exit 1
          fi
          echo "✅ any usage stable or decreased"

  coverage:
    name: Test Coverage
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v2
      - uses: actions/setup-node@v4
      
      - run: pnpm install
      - run: pnpm test:coverage
      
      - name: Check coverage thresholds
        run: node scripts/check-coverage.js

  file-sizes:
    name: File Size Check
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v2
      - uses: actions/setup-node@v4
      
      - run: pnpm install
      - run: node scripts/check-file-sizes.js
```

---

## Implementation Roadmap

### Sprint 1: Type Safety Foundation (P0/P1)
- [ ] Configure ESLint rules for `any` detection
- [ ] Create type utilities (type guards, Zod schemas)
- [ ] Fix `any` in `src/security/` (7 occurrences) - **CRITICAL**
- [ ] Add CI gate to prevent new `any` in security modules

### Sprint 2: File Operations & Core Types (P1)
- [ ] Implement safe file operations library
- [ ] Migrate critical file writes (config, state)
- [ ] Fix `any` in `src/agents/` (~40 occurrences)
- [ ] Add file operation error handling

### Sprint 3: Error Handling & Coverage (P2)
- [ ] Implement standardized error classes
- [ ] Migrate top 20 error-prone files
- [ ] Add tests for security modules (target: 95%)
- [ ] Set up coverage tracking by module

### Sprint 4: External APIs & Tests (P2)
- [ ] Create Zod schemas for all external API responses
- [ ] Fix `any` in external API handlers (~55 occurrences)
- [ ] Reduce test file `any` by 50%
- [ ] Add coverage for gateway modules

### Sprint 5-6: Cleanup & Monitoring (P3)
- [ ] Large file refactoring (start with bash-tools.exec.ts)
- [ ] Dependency audit automation
- [ ] Console.log → structured logging migration
- [ ] Documentation improvements

---

## Success Metrics

| Metric | Current | Sprint 3 | Sprint 6 | Method |
|--------|---------|----------|----------|--------|
| `any` occurrences | 295 | <200 | <100 | grep audit |
| Security `any` | 7 | 0 | 0 | grep audit |
| Test coverage (security) | ~70% | 90% | 95% | vitest |
| Test coverage (overall) | ~70% | 75% | 80% | vitest |
| Files >700 LOC | 6 | 4 | 0 | script |
| Silent catches | ~45 | <20 | <5 | grep audit |
| Debt Score | 6.2/10 | 5.0/10 | 3.4/10 | calculation |

---

## Change Log

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-01-28 | Development Team | Initial document |
| 2.0 | 2026-01-29 | Opus Review | Added: operational controls, rollback procedures, migration tracking, CI/CD integration, file size monitoring, coverage checking, comprehensive error hierarchy, success metrics dashboard |

---

**Document Maintainer**: Development Team  
**Last Updated**: 2026-01-29  
**Status**: Ready for Implementation  
**Next Review**: After Sprint 2 completion
