# SPEC-SOLUTION 6.0: Structural Improvements

**Document ID**: SPEC-SOLUTION-6.0  
**Addresses**: SPEC-ISSUES-6.0  
**Category**: Architecture & Structure  
**Priority**: P2 (Important)  
**Date Created**: 2026-01-28  
**Last Updated**: 2026-01-30  
**Status**: Ready for Implementation  
**Dependencies**: None (foundational architecture work)  
**Revision**: 2.0 (Enhanced by Opus Review)

---

## Executive Summary

This document provides **systematic strategies and implementation plans** for addressing structural and architectural challenges in the Moltbot codebase.

**Core Principles**:
1. **Incremental migration** - No big bang rewrites
2. **Backward compatibility** - Old imports continue working
3. **Clear boundaries** - Enforced via tooling
4. **Documentation-driven** - ADRs for all decisions

**Expected Outcomes**:

| Metric | Current | Target | Timeframe |
|--------|---------|--------|-----------|
| Architecture Score | 5.15/10 | 7.5/10 | Q3 2025 |
| Gateway file count | 187 | <50 per sub-module | Q2 2025 |
| Circular dependencies | 3 | 0 | Q2 2025 |
| Module coupling (avg) | HIGH | MEDIUM | Q3 2025 |
| Channel interface compliance | 60% | 100% | Q2 2025 |

---

## Operational Controls [NEW - Opus]

### Migration Configuration

```typescript
// src/architecture/migration-config.ts

export interface MigrationConfig {
  // Enable/disable migration features
  useNewPaths: boolean;
  enforceModuleBoundaries: boolean;
  warnOnDeprecatedImports: boolean;
  
  // Backward compatibility
  enableCompatibilityExports: boolean;
  compatibilityExpiryDate: string; // ISO date
  
  // Validation
  failOnCircularDependency: boolean;
  maxModuleFiles: number;
  maxModuleLOC: number;
}

export const defaultMigrationConfig: MigrationConfig = {
  useNewPaths: true,
  enforceModuleBoundaries: true,
  warnOnDeprecatedImports: true,
  
  enableCompatibilityExports: true,
  compatibilityExpiryDate: '2025-06-01',
  
  failOnCircularDependency: false, // Warn only initially
  maxModuleFiles: 100,
  maxModuleLOC: 10000,
};
```

### Rollback Procedures [NEW - Opus]

**If structural changes cause issues:**

```bash
# Immediate: Restore old import paths
# Compatibility exports should still work, so no immediate action needed

# If compatibility exports removed too early:
git revert <migration-commit>
pnpm install
pnpm build

# Re-enable compatibility exports
export ENABLE_COMPAT_EXPORTS=true
```

---

## Solution Registry

### Solution 6.1: Source Directory Reorganization

**Addresses**: Issue 6.1 - Source Directory Organization  
**Priority**: P2  
**Effort**: High (phased over 5 sprints)

---

#### Target Structure

```
src/
├── core/                    # Foundation layer (no domain logic)
│   ├── config/             # Configuration (from config/)
│   ├── errors/             # Error types and handling
│   ├── logging/            # Logging infrastructure
│   ├── security/           # Security utilities
│   ├── validation/         # Validation utilities
│   └── utils/              # Shared utilities
│
├── channels/               # All messaging channels
│   ├── shared/             # Shared channel utilities
│   │   ├── types.ts        # Common message types
│   │   ├── interface.ts    # Channel interface
│   │   ├── command-gating.ts
│   │   ├── allowlist.ts
│   │   └── sender-identity.ts
│   ├── whatsapp/           # (renamed from web/)
│   ├── telegram/
│   ├── discord/
│   ├── slack/
│   ├── signal/
│   ├── imessage/
│   └── line/
│
├── agents/                 # AI agent runtime (refactored)
│   ├── core/               # Core agent abstractions
│   ├── tools/              # Tool implementations
│   │   ├── exec/           # Command execution
│   │   ├── browser/        # Browser automation
│   │   ├── file/           # File operations
│   │   └── search/         # Search tools
│   ├── sandbox/            # Sandbox configuration
│   ├── sessions/           # Session management
│   └── memory/             # Memory/vector store
│
├── gateway/                # Gateway server (refactored)
│   ├── server/             # HTTP/WS server
│   ├── protocol/           # Protocol definitions
│   ├── methods/            # RPC methods
│   ├── middleware/         # Middleware (cors, rate-limit, auth)
│   ├── session/            # Session management
│   └── coordination/       # Cross-module coordination
│
├── cli/                    # CLI implementation
│   ├── commands/           # (merged from commands/)
│   ├── validation/         # CLI argument validation
│   └── output/             # Output formatting
│
├── providers/              # LLM providers
│   ├── anthropic/
│   ├── openai/
│   ├── google/
│   └── shared/
│
├── hooks/                  # Event hooks and webhooks
│   ├── gmail/
│   ├── cron/
│   └── webhooks/
│
├── infra/                  # Infrastructure utilities
│   ├── process/            # Process management
│   ├── daemon/             # Daemon/service management
│   ├── networking/         # SSH, tunnels, Tailscale
│   └── platform/           # Platform-specific
│
└── media/                  # Media processing
    ├── processing/
    └── understanding/
```

---

#### Migration Strategy

##### Phase 1: Create Structure (Sprint 1)

```bash
# Create new directory structure
mkdir -p src/core/{config,errors,logging,security,validation,utils}
mkdir -p src/channels/{shared,whatsapp}
mkdir -p src/agents/{core,tools/{exec,browser,file,search},sandbox,sessions,memory}
mkdir -p src/gateway/{server,protocol,methods,middleware,session,coordination}
mkdir -p src/cli/{commands,validation,output}
mkdir -p src/providers/{anthropic,openai,google,shared}
```

##### Phase 2: Compatibility Exports (Sprint 1)

```typescript
// src/web/index.ts - Backward compatibility
// @deprecated Use src/channels/whatsapp instead. Will be removed 2025-06-01.

import { deprecate } from '../core/utils/deprecation';

deprecate('src/web/', 'src/channels/whatsapp/', '2025-06-01');

export * from '../channels/whatsapp';
```

```typescript
// src/core/utils/deprecation.ts

const warnedPaths = new Set<string>();

export function deprecate(
  oldPath: string,
  newPath: string,
  removalDate: string
): void {
  if (warnedPaths.has(oldPath)) return;
  warnedPaths.add(oldPath);
  
  console.warn(
    `[DEPRECATION] Import from '${oldPath}' is deprecated. ` +
    `Use '${newPath}' instead. Will be removed on ${removalDate}.`
  );
}
```

##### Phase 3: Gradual Migration (Sprint 2-4)

```typescript
// scripts/migrate-module.ts

import * as fs from 'fs/promises';
import * as path from 'path';
import { glob } from 'glob';

interface MigrationPlan {
  source: string;
  target: string;
  transforms: ImportTransform[];
}

interface ImportTransform {
  from: RegExp;
  to: string;
}

const MIGRATIONS: MigrationPlan[] = [
  {
    source: 'src/web/',
    target: 'src/channels/whatsapp/',
    transforms: [
      { from: /from ['"]\.\.\/web\//g, to: "from '../channels/whatsapp/" },
      { from: /from ['"]\.\.\/\.\.\/web\//g, to: "from '../../channels/whatsapp/" },
    ],
  },
  {
    source: 'src/config/',
    target: 'src/core/config/',
    transforms: [
      { from: /from ['"]\.\.\/config\//g, to: "from '../core/config/" },
      { from: /from ['"]\.\.\/\.\.\/config\//g, to: "from '../../core/config/" },
    ],
  },
  // ... more migrations
];

async function migrateModule(plan: MigrationPlan): Promise<void> {
  console.log(`Migrating ${plan.source} → ${plan.target}`);
  
  // 1. Copy files to new location
  const files = await glob(`${plan.source}**/*.ts`);
  for (const file of files) {
    const relativePath = path.relative(plan.source, file);
    const targetPath = path.join(plan.target, relativePath);
    
    await fs.mkdir(path.dirname(targetPath), { recursive: true });
    await fs.copyFile(file, targetPath);
    console.log(`  Copied: ${relativePath}`);
  }
  
  // 2. Update imports in ALL files
  const allFiles = await glob('src/**/*.ts');
  for (const file of allFiles) {
    let content = await fs.readFile(file, 'utf-8');
    let modified = false;
    
    for (const transform of plan.transforms) {
      if (transform.from.test(content)) {
        content = content.replace(transform.from, transform.to);
        modified = true;
      }
    }
    
    if (modified) {
      await fs.writeFile(file, content);
      console.log(`  Updated imports: ${file}`);
    }
  }
  
  // 3. Create backward compatibility export
  const compatExport = `
// @deprecated Use ${plan.target} instead. Will be removed 2025-06-01.
export * from '${plan.target.replace('src/', './')}';
`;
  await fs.writeFile(`${plan.source}index.ts`, compatExport);
  
  console.log(`Migration complete: ${plan.source}`);
}

async function main(): Promise<void> {
  for (const plan of MIGRATIONS) {
    await migrateModule(plan);
  }
}

main().catch(console.error);
```

##### Phase 4: Cleanup (Sprint 5)

```typescript
// scripts/cleanup-deprecated.ts

import * as fs from 'fs/promises';
import { glob } from 'glob';

async function findDeprecatedExports(): Promise<string[]> {
  const files = await glob('src/**/index.ts');
  const deprecated: string[] = [];
  
  for (const file of files) {
    const content = await fs.readFile(file, 'utf-8');
    if (content.includes('@deprecated')) {
      deprecated.push(file);
    }
  }
  
  return deprecated;
}

async function findUsagesOfPath(oldPath: string): Promise<string[]> {
  const files = await glob('src/**/*.ts');
  const usages: string[] = [];
  
  for (const file of files) {
    const content = await fs.readFile(file, 'utf-8');
    if (content.includes(oldPath)) {
      usages.push(file);
    }
  }
  
  return usages;
}

async function main(): Promise<void> {
  const deprecated = await findDeprecatedExports();
  
  console.log('Deprecated exports found:');
  for (const file of deprecated) {
    const dir = file.replace('/index.ts', '');
    const usages = await findUsagesOfPath(dir);
    
    console.log(`\n${file}:`);
    if (usages.length === 0) {
      console.log('  ✅ Safe to remove (no usages)');
    } else {
      console.log(`  ⚠️ ${usages.length} files still using:`);
      usages.slice(0, 5).forEach(u => console.log(`    - ${u}`));
      if (usages.length > 5) {
        console.log(`    ... and ${usages.length - 5} more`);
      }
    }
  }
}

main().catch(console.error);
```

---

### Solution 6.2: Module Dependency Management

**Addresses**: Issue 6.2 - Module Coupling Analysis  
**Priority**: P2  
**Effort**: Medium (ongoing enforcement)

---

#### Dependency Rules Configuration

```typescript
// .dependency-rules.ts

export interface DependencyRule {
  module: string;
  allow: string[];
  deny: string[];
}

export const DEPENDENCY_RULES: DependencyRule[] = [
  // Core layer - depends on nothing except itself
  {
    module: 'src/core/',
    allow: ['src/core/'],
    deny: ['src/channels/', 'src/agents/', 'src/gateway/', 'src/cli/', 'src/providers/'],
  },
  
  // Channels - depend on core only
  {
    module: 'src/channels/',
    allow: ['src/core/', 'src/channels/shared/'],
    deny: ['src/agents/', 'src/gateway/', 'src/cli/', 'src/providers/'],
  },
  
  // Providers - depend on core only
  {
    module: 'src/providers/',
    allow: ['src/core/', 'src/providers/shared/'],
    deny: ['src/agents/', 'src/gateway/', 'src/cli/', 'src/channels/'],
  },
  
  // Agents - depend on core, providers
  {
    module: 'src/agents/',
    allow: ['src/core/', 'src/agents/', 'src/providers/'],
    deny: ['src/channels/', 'src/gateway/', 'src/cli/'],
  },
  
  // Gateway - can depend on core, channels, agents, providers
  {
    module: 'src/gateway/',
    allow: ['src/core/', 'src/channels/', 'src/agents/', 'src/providers/', 'src/gateway/'],
    deny: ['src/cli/'],
  },
  
  // CLI - top level, can depend on everything
  {
    module: 'src/cli/',
    allow: ['*'],
    deny: [],
  },
];
```

#### ESLint Plugin for Boundary Enforcement

```javascript
// eslint-rules/enforce-module-boundaries.js

const path = require('path');

const RULES = require('../.dependency-rules').DEPENDENCY_RULES;

function normalizeImportPath(importPath, currentFile) {
  if (importPath.startsWith('.')) {
    const dir = path.dirname(currentFile);
    return path.normalize(path.join(dir, importPath));
  }
  return importPath;
}

function findModuleForPath(filePath) {
  for (const rule of RULES) {
    if (filePath.includes(rule.module)) {
      return rule;
    }
  }
  return null;
}

function isViolation(sourceModule, importedPath) {
  if (!sourceModule) return false;
  
  // Check if explicitly denied
  for (const denied of sourceModule.deny) {
    if (importedPath.includes(denied)) {
      return `Cannot import from '${denied}' in '${sourceModule.module}'`;
    }
  }
  
  // Check if not in allow list (and allow isn't '*')
  if (!sourceModule.allow.includes('*')) {
    const isAllowed = sourceModule.allow.some(allowed => 
      importedPath.includes(allowed)
    );
    if (!isAllowed && importedPath.startsWith('src/')) {
      return `Import from '${importedPath}' not allowed in '${sourceModule.module}'`;
    }
  }
  
  return null;
}

module.exports = {
  meta: {
    type: 'problem',
    docs: {
      description: 'Enforce module dependency boundaries',
      category: 'Architecture',
    },
    messages: {
      violation: '{{ message }}',
    },
  },
  create(context) {
    const filename = context.getFilename();
    const sourceModule = findModuleForPath(filename);
    
    return {
      ImportDeclaration(node) {
        const importPath = node.source.value;
        const resolvedPath = normalizeImportPath(importPath, filename);
        
        const violation = isViolation(sourceModule, resolvedPath);
        if (violation) {
          context.report({
            node,
            messageId: 'violation',
            data: { message: violation },
          });
        }
      },
    };
  },
};
```

#### Circular Dependency Detection [NEW - Opus]

```typescript
// scripts/detect-circular-deps.ts

import * as ts from 'typescript';
import * as fs from 'fs';
import { glob } from 'glob';

interface ImportGraph {
  [file: string]: string[];
}

async function buildImportGraph(): Promise<ImportGraph> {
  const files = await glob('src/**/*.ts', { ignore: ['**/*.test.ts', '**/*.d.ts'] });
  const graph: ImportGraph = {};
  
  for (const file of files) {
    const content = fs.readFileSync(file, 'utf-8');
    const sourceFile = ts.createSourceFile(file, content, ts.ScriptTarget.Latest, true);
    const imports: string[] = [];
    
    ts.forEachChild(sourceFile, (node) => {
      if (ts.isImportDeclaration(node)) {
        const importPath = (node.moduleSpecifier as ts.StringLiteral).text;
        if (importPath.startsWith('.') || importPath.startsWith('src/')) {
          // Resolve relative paths
          const resolved = importPath.startsWith('.')
            ? require('path').resolve(require('path').dirname(file), importPath)
            : importPath;
          imports.push(resolved.replace(/\.ts$/, ''));
        }
      }
    });
    
    graph[file.replace(/\.ts$/, '')] = imports;
  }
  
  return graph;
}

function findCycles(graph: ImportGraph): string[][] {
  const cycles: string[][] = [];
  const visited = new Set<string>();
  const recursionStack = new Set<string>();
  const path: string[] = [];
  
  function dfs(node: string): void {
    visited.add(node);
    recursionStack.add(node);
    path.push(node);
    
    for (const neighbor of graph[node] ?? []) {
      if (!visited.has(neighbor)) {
        dfs(neighbor);
      } else if (recursionStack.has(neighbor)) {
        // Found cycle
        const cycleStart = path.indexOf(neighbor);
        cycles.push(path.slice(cycleStart));
      }
    }
    
    path.pop();
    recursionStack.delete(node);
  }
  
  for (const node of Object.keys(graph)) {
    if (!visited.has(node)) {
      dfs(node);
    }
  }
  
  return cycles;
}

async function main(): Promise<void> {
  console.log('Building import graph...');
  const graph = await buildImportGraph();
  
  console.log('Detecting circular dependencies...');
  const cycles = findCycles(graph);
  
  if (cycles.length === 0) {
    console.log('✅ No circular dependencies found!');
    process.exit(0);
  }
  
  console.log(`\n❌ Found ${cycles.length} circular dependencies:\n`);
  
  for (let i = 0; i < cycles.length; i++) {
    console.log(`Cycle ${i + 1}:`);
    const cycle = cycles[i];
    for (let j = 0; j < cycle.length; j++) {
      const arrow = j < cycle.length - 1 ? ' → ' : ' → (back to start)';
      console.log(`  ${cycle[j]}${arrow}`);
    }
    console.log();
  }
  
  process.exit(1);
}

main().catch(console.error);
```

---

### Solution 6.3: Channel Interface Standardization

**Addresses**: Issue 6.4 - Channel Architecture Inconsistency  
**Priority**: P2  
**Effort**: Medium (1-2 sprints)

---

#### Standard Channel Interface

```typescript
// src/channels/shared/interface.ts

import { z } from 'zod';

// ============================================================
// MESSAGE TYPES
// ============================================================

export const MessageSchema = z.object({
  id: z.string(),
  channelId: z.string(),
  senderId: z.string(),
  senderName: z.string().optional(),
  content: z.string(),
  timestamp: z.number(),
  replyTo: z.string().optional(),
  attachments: z.array(z.object({
    type: z.enum(['image', 'video', 'audio', 'document', 'other']),
    url: z.string().url().optional(),
    data: z.instanceof(Buffer).optional(),
    mimeType: z.string(),
    filename: z.string().optional(),
    size: z.number().optional(),
  })).default([]),
  metadata: z.record(z.unknown()).default({}),
});

export type Message = z.infer<typeof MessageSchema>;

export const OutgoingMessageSchema = z.object({
  content: z.string(),
  replyTo: z.string().optional(),
  attachments: z.array(z.object({
    type: z.enum(['image', 'video', 'audio', 'document']),
    data: z.instanceof(Buffer).or(z.string().url()),
    mimeType: z.string(),
    filename: z.string().optional(),
  })).default([]),
});

export type OutgoingMessage = z.infer<typeof OutgoingMessageSchema>;

// ============================================================
// CHANNEL INTERFACE
// ============================================================

export type MessageHandler = (message: Message) => Promise<void>;
export type ConnectionHandler = (connected: boolean) => void;

export interface ChannelCapabilities {
  sendText: boolean;
  sendMedia: boolean;
  sendReactions: boolean;
  threads: boolean;
  typingIndicator: boolean;
  readReceipts: boolean;
  editMessage: boolean;
  deleteMessage: boolean;
  maxMessageLength: number;
  maxMediaSize: number;
  supportedMediaTypes: string[];
}

export interface ChannelConfig {
  enabled: boolean;
  autoConnect: boolean;
  reconnectAttempts: number;
  reconnectDelay: number;
  [key: string]: unknown;
}

export interface ChannelHealth {
  status: 'healthy' | 'degraded' | 'unhealthy';
  connected: boolean;
  lastActivity: number;
  latency?: number;
  message?: string;
}

/**
 * Standard interface all channels must implement
 */
export interface Channel {
  /** Unique channel identifier */
  readonly name: string;
  
  /** Channel capabilities */
  readonly capabilities: ChannelCapabilities;
  
  /** Current configuration */
  readonly config: ChannelConfig;
  
  /** Lifecycle methods */
  connect(): Promise<void>;
  disconnect(): Promise<void>;
  reconnect(): Promise<void>;
  
  /** Messaging methods */
  send(conversationId: string, message: OutgoingMessage): Promise<string>; // Returns message ID
  
  /** Typing indicator (if supported) */
  sendTypingIndicator?(conversationId: string): Promise<void>;
  
  /** Reactions (if supported) */
  addReaction?(messageId: string, reaction: string): Promise<void>;
  
  /** Event handlers */
  onMessage(handler: MessageHandler): void;
  onConnectionChange(handler: ConnectionHandler): void;
  
  /** Health check */
  getHealth(): ChannelHealth;
}

// ============================================================
// CHANNEL FACTORY
// ============================================================

export interface ChannelFactory<TConfig extends ChannelConfig = ChannelConfig> {
  name: string;
  create(config: TConfig): Channel;
  validateConfig(config: unknown): TConfig;
}

// Registry of channel factories
const channelFactories = new Map<string, ChannelFactory>();

export function registerChannel<TConfig extends ChannelConfig>(
  factory: ChannelFactory<TConfig>
): void {
  channelFactories.set(factory.name, factory as ChannelFactory);
}

export function getChannelFactory(name: string): ChannelFactory | undefined {
  return channelFactories.get(name);
}

export function getAvailableChannels(): string[] {
  return Array.from(channelFactories.keys());
}
```

#### Channel Implementation Template

```typescript
// src/channels/telegram/index.ts

import { Telegraf, Context } from 'telegraf';
import {
  Channel,
  ChannelCapabilities,
  ChannelConfig,
  ChannelHealth,
  Message,
  OutgoingMessage,
  MessageHandler,
  ConnectionHandler,
  registerChannel,
} from '../shared/interface';
import { logger } from '../../core/logging';

// ============================================================
// TELEGRAM-SPECIFIC CONFIG
// ============================================================

export interface TelegramConfig extends ChannelConfig {
  botToken: string;
  allowedChats?: string[];
  parseMode?: 'HTML' | 'Markdown' | 'MarkdownV2';
}

// ============================================================
// TELEGRAM CHANNEL IMPLEMENTATION
// ============================================================

export class TelegramChannel implements Channel {
  readonly name = 'telegram';
  
  readonly capabilities: ChannelCapabilities = {
    sendText: true,
    sendMedia: true,
    sendReactions: true,
    threads: true,
    typingIndicator: true,
    readReceipts: false,
    editMessage: true,
    deleteMessage: true,
    maxMessageLength: 4096,
    maxMediaSize: 50 * 1024 * 1024, // 50MB
    supportedMediaTypes: ['image/*', 'video/*', 'audio/*', 'application/*'],
  };
  
  private bot: Telegraf | null = null;
  private messageHandlers: MessageHandler[] = [];
  private connectionHandlers: ConnectionHandler[] = [];
  private connected = false;
  private lastActivity = 0;
  
  constructor(readonly config: TelegramConfig) {}
  
  // -------------------- Lifecycle --------------------
  
  async connect(): Promise<void> {
    if (this.connected) return;
    
    logger.info('Connecting to Telegram...');
    
    this.bot = new Telegraf(this.config.botToken);
    
    // Set up message handler
    this.bot.on('message', async (ctx) => {
      const message = this.convertMessage(ctx);
      this.lastActivity = Date.now();
      
      for (const handler of this.messageHandlers) {
        try {
          await handler(message);
        } catch (error) {
          logger.error('Message handler error', { error });
        }
      }
    });
    
    // Start bot
    await this.bot.launch();
    
    this.connected = true;
    this.notifyConnectionChange(true);
    logger.info('Connected to Telegram');
  }
  
  async disconnect(): Promise<void> {
    if (!this.connected || !this.bot) return;
    
    logger.info('Disconnecting from Telegram...');
    this.bot.stop();
    this.bot = null;
    this.connected = false;
    this.notifyConnectionChange(false);
    logger.info('Disconnected from Telegram');
  }
  
  async reconnect(): Promise<void> {
    await this.disconnect();
    await this.connect();
  }
  
  // -------------------- Messaging --------------------
  
  async send(conversationId: string, message: OutgoingMessage): Promise<string> {
    if (!this.bot) {
      throw new Error('Not connected to Telegram');
    }
    
    const result = await this.bot.telegram.sendMessage(
      conversationId,
      message.content,
      { parse_mode: this.config.parseMode }
    );
    
    this.lastActivity = Date.now();
    return result.message_id.toString();
  }
  
  async sendTypingIndicator(conversationId: string): Promise<void> {
    if (!this.bot) return;
    await this.bot.telegram.sendChatAction(conversationId, 'typing');
  }
  
  async addReaction(messageId: string, reaction: string): Promise<void> {
    // Telegram reactions require specific API calls
    // Implementation depends on Telegram Bot API version
    logger.debug('Reaction support not fully implemented', { messageId, reaction });
  }
  
  // -------------------- Event Handlers --------------------
  
  onMessage(handler: MessageHandler): void {
    this.messageHandlers.push(handler);
  }
  
  onConnectionChange(handler: ConnectionHandler): void {
    this.connectionHandlers.push(handler);
  }
  
  // -------------------- Health --------------------
  
  getHealth(): ChannelHealth {
    return {
      status: this.connected ? 'healthy' : 'unhealthy',
      connected: this.connected,
      lastActivity: this.lastActivity,
      message: this.connected ? undefined : 'Not connected',
    };
  }
  
  // -------------------- Private --------------------
  
  private convertMessage(ctx: Context): Message {
    const msg = ctx.message as any;
    
    return {
      id: msg.message_id.toString(),
      channelId: msg.chat.id.toString(),
      senderId: msg.from?.id.toString() ?? 'unknown',
      senderName: msg.from?.username ?? msg.from?.first_name,
      content: msg.text ?? '',
      timestamp: msg.date * 1000,
      replyTo: msg.reply_to_message?.message_id?.toString(),
      attachments: [], // TODO: Handle media
      metadata: {
        chatType: msg.chat.type,
        messageType: this.getMessageType(msg),
      },
    };
  }
  
  private getMessageType(msg: any): string {
    if (msg.text) return 'text';
    if (msg.photo) return 'photo';
    if (msg.video) return 'video';
    if (msg.audio) return 'audio';
    if (msg.document) return 'document';
    return 'unknown';
  }
  
  private notifyConnectionChange(connected: boolean): void {
    for (const handler of this.connectionHandlers) {
      try {
        handler(connected);
      } catch (error) {
        logger.error('Connection handler error', { error });
      }
    }
  }
}

// ============================================================
// CHANNEL FACTORY REGISTRATION
// ============================================================

registerChannel({
  name: 'telegram',
  create: (config: TelegramConfig) => new TelegramChannel(config),
  validateConfig: (config: unknown) => {
    // Use Zod for validation
    return config as TelegramConfig;
  },
});

export default TelegramChannel;
```

#### Channel Migration Checklist

```markdown
## Channel Migration Checklist: [Channel Name]

### Interface Compliance
- [ ] Implements `Channel` interface
- [ ] Exports `ChannelConfig` extension type
- [ ] Registers with `registerChannel()`
- [ ] Has correct `capabilities` definition

### Methods
- [ ] `connect()` - Connects to service
- [ ] `disconnect()` - Graceful disconnect
- [ ] `reconnect()` - Handles reconnection
- [ ] `send()` - Sends messages, returns ID
- [ ] `sendTypingIndicator()` - If supported
- [ ] `onMessage()` - Message handler registration
- [ ] `onConnectionChange()` - Connection handler
- [ ] `getHealth()` - Returns health status

### Message Handling
- [ ] Incoming messages converted to `Message` type
- [ ] Outgoing messages accept `OutgoingMessage` type
- [ ] Attachments handled correctly
- [ ] Reply threading supported (if capable)

### Error Handling
- [ ] Connection errors handled gracefully
- [ ] Message send errors don't crash channel
- [ ] Automatic reconnection on disconnect

### Testing
- [ ] Unit tests for message conversion
- [ ] Integration tests with mock service
- [ ] Health check tests
- [ ] Error handling tests

### Documentation
- [ ] README.md in channel directory
- [ ] Config options documented
- [ ] Capabilities documented
```

---

### Solution 6.4: Gateway Modularization

**Addresses**: Issue 6.5 - Gateway Complexity  
**Priority**: P1  
**Effort**: High (2-3 sprints)

---

#### Target Structure

```
src/gateway/
├── index.ts                    # Main export, creates gateway
├── gateway.ts                  # Gateway class (orchestration only)
│
├── server/
│   ├── index.ts               # Server exports
│   ├── http-server.ts         # HTTP server (~200 LOC)
│   ├── ws-server.ts           # WebSocket server (~300 LOC)
│   └── types.ts               # Server types
│
├── protocol/
│   ├── index.ts               # Protocol exports
│   ├── messages.ts            # Message type definitions
│   ├── schemas.ts             # Zod validation schemas
│   └── errors.ts              # Protocol error types
│
├── methods/
│   ├── index.ts               # Method registry
│   ├── registry.ts            # Method registration system
│   ├── chat/                  # Chat-related methods
│   │   ├── send-message.ts
│   │   ├── get-history.ts
│   │   └── index.ts
│   ├── channels/              # Channel methods
│   │   ├── list-channels.ts
│   │   ├── connect-channel.ts
│   │   └── index.ts
│   ├── config/                # Config methods
│   │   ├── get-config.ts
│   │   ├── update-config.ts
│   │   └── index.ts
│   └── tools/                 # Tool methods
│       ├── execute-tool.ts
│       └── index.ts
│
├── middleware/
│   ├── index.ts               # Middleware exports
│   ├── auth.ts                # Authentication (~150 LOC)
│   ├── cors.ts                # CORS (from SPEC-5.0)
│   ├── rate-limit.ts          # Rate limiting (from SPEC-5.0)
│   ├── logging.ts             # Request logging
│   └── error-handler.ts       # Error handling
│
├── session/
│   ├── index.ts               # Session exports
│   ├── manager.ts             # Session management (~200 LOC)
│   ├── store.ts               # Session storage
│   └── types.ts               # Session types
│
└── coordination/
    ├── index.ts               # Coordination exports
    ├── channel-coordinator.ts # Channel lifecycle (~300 LOC)
    ├── agent-coordinator.ts   # Agent coordination (~250 LOC)
    └── event-bus.ts           # Internal event bus
```

#### Refactoring Strategy

##### Step 1: Extract Middleware (Week 1)

```typescript
// src/gateway/middleware/index.ts

import { Hono } from 'hono';
import { authMiddleware } from './auth';
import { corsMiddleware } from './cors';
import { rateLimitMiddleware, rateLimitPresets } from './rate-limit';
import { loggingMiddleware } from './logging';
import { errorHandler } from './error-handler';

export function applyMiddleware(app: Hono): void {
  // Order matters!
  app.use('*', loggingMiddleware());
  app.use('*', errorHandler());
  app.use('/api/*', corsMiddleware());
  app.use('/api/*', rateLimitMiddleware(rateLimitPresets.global));
  app.use('/api/*', authMiddleware());
}

export { authMiddleware, corsMiddleware, rateLimitMiddleware, loggingMiddleware, errorHandler };
```

##### Step 2: Extract Protocol (Week 1-2)

```typescript
// src/gateway/protocol/messages.ts

import { z } from 'zod';

// Request envelope
export const RequestSchema = z.object({
  id: z.string().uuid(),
  method: z.string(),
  params: z.record(z.unknown()).default({}),
});

export type Request = z.infer<typeof RequestSchema>;

// Response envelope
export const ResponseSchema = z.object({
  id: z.string().uuid(),
  result: z.unknown().optional(),
  error: z.object({
    code: z.number(),
    message: z.string(),
    data: z.unknown().optional(),
  }).optional(),
});

export type Response = z.infer<typeof ResponseSchema>;

// Notification (server → client)
export const NotificationSchema = z.object({
  type: z.string(),
  data: z.unknown(),
});

export type Notification = z.infer<typeof NotificationSchema>;
```

##### Step 3: Extract Methods (Week 2-3)

```typescript
// src/gateway/methods/registry.ts

import { z } from 'zod';
import { logger } from '../../core/logging';

export interface MethodDefinition<TParams = unknown, TResult = unknown> {
  name: string;
  description: string;
  paramsSchema: z.ZodType<TParams>;
  resultSchema: z.ZodType<TResult>;
  handler: (params: TParams, context: MethodContext) => Promise<TResult>;
}

export interface MethodContext {
  sessionId: string;
  userId?: string;
  permissions: string[];
}

class MethodRegistry {
  private methods = new Map<string, MethodDefinition>();
  
  register<TParams, TResult>(method: MethodDefinition<TParams, TResult>): void {
    if (this.methods.has(method.name)) {
      throw new Error(`Method '${method.name}' already registered`);
    }
    this.methods.set(method.name, method as MethodDefinition);
    logger.debug('Method registered', { method: method.name });
  }
  
  get(name: string): MethodDefinition | undefined {
    return this.methods.get(name);
  }
  
  async invoke(
    name: string,
    params: unknown,
    context: MethodContext
  ): Promise<unknown> {
    const method = this.methods.get(name);
    if (!method) {
      throw new Error(`Unknown method: ${name}`);
    }
    
    // Validate params
    const validatedParams = method.paramsSchema.parse(params);
    
    // Execute handler
    const result = await method.handler(validatedParams, context);
    
    // Validate result
    return method.resultSchema.parse(result);
  }
  
  listMethods(): Array<{ name: string; description: string }> {
    return Array.from(this.methods.values()).map(m => ({
      name: m.name,
      description: m.description,
    }));
  }
}

export const methodRegistry = new MethodRegistry();
```

```typescript
// src/gateway/methods/chat/send-message.ts

import { z } from 'zod';
import { methodRegistry, MethodContext } from '../registry';
import { getChannel } from '../../coordination/channel-coordinator';

const SendMessageParams = z.object({
  channelName: z.string(),
  conversationId: z.string(),
  content: z.string(),
  replyTo: z.string().optional(),
});

const SendMessageResult = z.object({
  messageId: z.string(),
  timestamp: z.number(),
});

methodRegistry.register({
  name: 'chat.sendMessage',
  description: 'Send a message to a channel',
  paramsSchema: SendMessageParams,
  resultSchema: SendMessageResult,
  
  async handler(params, context: MethodContext) {
    const channel = getChannel(params.channelName);
    if (!channel) {
      throw new Error(`Channel not found: ${params.channelName}`);
    }
    
    const messageId = await channel.send(params.conversationId, {
      content: params.content,
      replyTo: params.replyTo,
    });
    
    return {
      messageId,
      timestamp: Date.now(),
    };
  },
});
```

##### Step 4: Extract Coordination (Week 3-4)

```typescript
// src/gateway/coordination/channel-coordinator.ts

import { Channel, getChannelFactory, ChannelConfig } from '../../channels/shared/interface';
import { logger } from '../../core/logging';
import { EventEmitter } from 'events';

class ChannelCoordinator extends EventEmitter {
  private channels = new Map<string, Channel>();
  private configs = new Map<string, ChannelConfig>();
  
  async registerChannel(name: string, config: ChannelConfig): Promise<void> {
    const factory = getChannelFactory(name);
    if (!factory) {
      throw new Error(`Unknown channel type: ${name}`);
    }
    
    const validatedConfig = factory.validateConfig(config);
    const channel = factory.create(validatedConfig);
    
    // Set up event handlers
    channel.onMessage(async (message) => {
      this.emit('message', { channel: name, message });
    });
    
    channel.onConnectionChange((connected) => {
      this.emit('connectionChange', { channel: name, connected });
    });
    
    this.channels.set(name, channel);
    this.configs.set(name, validatedConfig);
    
    if (config.autoConnect) {
      await this.connectChannel(name);
    }
    
    logger.info('Channel registered', { channel: name });
  }
  
  async connectChannel(name: string): Promise<void> {
    const channel = this.channels.get(name);
    if (!channel) {
      throw new Error(`Channel not registered: ${name}`);
    }
    
    await channel.connect();
    this.emit('connected', { channel: name });
  }
  
  async disconnectChannel(name: string): Promise<void> {
    const channel = this.channels.get(name);
    if (!channel) return;
    
    await channel.disconnect();
    this.emit('disconnected', { channel: name });
  }
  
  getChannel(name: string): Channel | undefined {
    return this.channels.get(name);
  }
  
  getHealth(): Record<string, ReturnType<Channel['getHealth']>> {
    const health: Record<string, ReturnType<Channel['getHealth']>> = {};
    for (const [name, channel] of this.channels) {
      health[name] = channel.getHealth();
    }
    return health;
  }
  
  async shutdown(): Promise<void> {
    logger.info('Shutting down all channels...');
    await Promise.all(
      Array.from(this.channels.keys()).map(name => this.disconnectChannel(name))
    );
  }
}

export const channelCoordinator = new ChannelCoordinator();

export function getChannel(name: string): Channel | undefined {
  return channelCoordinator.getChannel(name);
}
```

---

### Solution 6.5: Architecture Decision Records (ADRs) [NEW - Opus]

**Addresses**: Long-term architecture documentation  
**Priority**: P3  
**Effort**: Low (ongoing)

---

#### ADR Template

```markdown
# ADR-[NUMBER]: [TITLE]

**Date**: YYYY-MM-DD
**Status**: [Proposed | Accepted | Deprecated | Superseded by ADR-XXX]
**Deciders**: [List of decision makers]

## Context

[What is the issue that we're seeing that is motivating this decision?]

## Decision

[What is the change that we're proposing and/or doing?]

## Consequences

### Positive
- [What becomes easier?]

### Negative
- [What becomes harder?]

### Neutral
- [What stays the same but in a different way?]

## Alternatives Considered

### [Alternative 1]
- Pros: ...
- Cons: ...
- Why rejected: ...

### [Alternative 2]
- Pros: ...
- Cons: ...
- Why rejected: ...
```

#### Example ADR

```markdown
# ADR-001: Gateway Modularization

**Date**: 2026-01-30
**Status**: Accepted
**Deciders**: Architecture Team

## Context

The gateway module has grown to 187 files handling 9+ responsibilities.
This creates high coupling, difficult testing, and change risk.

## Decision

Split the gateway into sub-modules:
- server/ (HTTP/WS servers)
- protocol/ (message types, schemas)
- methods/ (RPC handlers)
- middleware/ (auth, CORS, rate limiting)
- session/ (session management)
- coordination/ (channel/agent coordination)

Each sub-module will:
- Have <50 files
- Have clear boundaries
- Be independently testable
- Have its own barrel export

## Consequences

### Positive
- Easier to understand individual components
- Better test isolation
- Multiple developers can work in parallel
- Lower change risk

### Negative
- More directories to navigate
- Cross-module communication needs careful design
- Migration effort required

### Neutral
- Same total code, different organization

## Alternatives Considered

### Keep as-is with better documentation
- Pros: No migration effort
- Cons: Doesn't solve testability or coupling issues
- Why rejected: Documentation alone doesn't fix architectural issues

### Complete rewrite
- Pros: Could design from scratch
- Cons: High risk, feature freeze during rewrite
- Why rejected: Too risky, incremental approach preferred
```

---

## CI/CD Integration [NEW - Opus]

```yaml
# .github/workflows/architecture.yml

name: Architecture Checks

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  module-boundaries:
    name: Check Module Boundaries
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v2
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'pnpm'
      
      - run: pnpm install
      - run: pnpm lint:boundaries
      
  circular-deps:
    name: Check Circular Dependencies
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v2
      - uses: actions/setup-node@v4
      
      - run: pnpm install
      - run: node scripts/detect-circular-deps.js
      
  module-sizes:
    name: Check Module Sizes
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Check oversized modules
        run: |
          for dir in src/*/; do
            count=$(find "$dir" -name "*.ts" | wc -l)
            if [ $count -gt 100 ]; then
              echo "❌ $dir has $count files (max 100)"
              exit 1
            fi
            echo "✅ $dir: $count files"
          done
```

---

## Implementation Roadmap

### Sprint 1: Foundation
- [ ] Create target directory structure
- [ ] Add backward compatibility exports
- [ ] Extract gateway middleware
- [ ] Set up module boundary ESLint rules

### Sprint 2: Core Migration
- [ ] Move core utilities
- [ ] Standardize channel interface
- [ ] Migrate first channel (Telegram) to new interface
- [ ] Extract gateway protocol

### Sprint 3: Gateway Refactoring
- [ ] Extract gateway methods
- [ ] Extract gateway coordination
- [ ] Update gateway tests
- [ ] Create ADR documentation

### Sprint 4: Channel Standardization
- [ ] Migrate remaining channels to standard interface
- [ ] Rename web/ to channels/whatsapp/
- [ ] Update all channel tests

### Sprint 5: Cleanup
- [ ] Remove deprecated paths (after grace period)
- [ ] Update all documentation
- [ ] Final architecture review
- [ ] Update ADRs with lessons learned

---

## Success Criteria

| Metric | Current | Target | Status |
|--------|---------|--------|--------|
| Architecture Score | 5.15/10 | 7.5/10 | ⏳ |
| Gateway files | 187 | <50/module | ⏳ |
| Circular dependencies | 3 | 0 | ⏳ |
| Channel interface compliance | 60% | 100% | ⏳ |
| Module boundary violations | Unknown | 0 | ⏳ |
| ADRs documented | 0 | 10+ | ⏳ |

---

## Change Log

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-01-28 | Architecture Team | Initial document |
| 2.0 | 2026-01-30 | Opus Review | Added: migration scripts, circular dependency detection, ESLint boundary rules, channel interface with factory pattern, gateway modularization with method registry, ADR template and example, CI/CD integration, detailed refactoring steps |

---

**Document Maintainer**: Architecture Team  
**Last Updated**: 2026-01-30  
**Status**: Ready for Implementation
