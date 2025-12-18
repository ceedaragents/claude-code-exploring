> **[atcyrus.com](https://atcyrus.com?utm_source=agent-sdk)** | **[GitHub: ceedaragents/cyrus](https://github.com/ceedaragents/cyrus)**
>
> Want access to an advanced Claude Code agent built into Linear that you can run anywhere? Try Cyrus.

---

# Permission Modes in Claude Code

Claude Code supports 6 permission modes that control how tool executions are handled. Two of these modes (`delegate` and `dontAsk`) are undocumented in the main docs but fully implemented in the SDK.

## Source

**File**: `/Users/x/.npm-global/lib/node_modules/@anthropic-ai/claude-agent-sdk/entrypoints/agentSdkTypes.d.ts`
**Lines**: 304-312

## Complete TypeScript Definition

```typescript
/**
 * Permission mode for controlling how tool executions are handled.
 * - `'default'` - Standard behavior, prompts for dangerous operations
 * - `'acceptEdits'` - Auto-accept file edit operations
 * - `'bypassPermissions'` - Bypass all permission checks (requires `allowDangerouslySkipPermissions`)
 * - `'plan'` - Planning mode, no actual tool execution
 * - `'delegate'` - Delegate mode, restricts team leader to only Teammate and Task tools
 * - `'dontAsk'` - Don't prompt for permissions, deny if not pre-approved
 */
export type PermissionMode = 'default' | 'acceptEdits' | 'bypassPermissions' | 'plan' | 'delegate' | 'dontAsk';
```

## Mode Details

### 1. `default`
- **Behavior**: Standard mode with prompts for potentially dangerous operations
- **Use Case**: Normal interactive usage where user wants oversight
- **File Operations**: Prompts for edits, deletions, writes
- **Bash Commands**: Prompts for potentially destructive commands

### 2. `acceptEdits`
- **Behavior**: Auto-approves file edit operations
- **Use Case**: Rapid development where file changes are expected and safe
- **File Operations**: Auto-accepts Edit, Write, NotebookEdit tools
- **Bash Commands**: Still prompts for dangerous bash operations

### 3. `bypassPermissions`
- **Behavior**: Bypasses ALL permission checks
- **Requirement**: Requires `allowDangerouslySkipPermissions` flag
- **Use Case**: Fully automated workflows, testing, or trusted environments
- **Safety**: Most dangerous mode - no safety checks

### 4. `plan`
- **Behavior**: Planning mode with no actual tool execution
- **Use Case**: Design phase before implementation
- **Effect**: Tools return simulated results, no real changes made
- **Integration**: Works with ExitPlanMode tool to transition to implementation

### 5. `delegate` (UNDOCUMENTED)
- **Behavior**: Restricts available tools to coordination-only subset
- **Use Case**: Team leader in multi-agent swarm
- **Allowed Tools**:
  - `Teammate` - Multi-agent coordination (currently not available)
  - `TaskCreate` - Create tasks for delegation
  - `TaskGet` - Retrieve task details
  - `TaskList` - List all tasks
  - `TaskUpdate` - Update task status
- **Prerequisites**: Requires tmux session (`$TMUX` environment variable)
- **Intent**: Leader coordinates work but doesn't execute directly

### 6. `dontAsk` (UNDOCUMENTED)
- **Behavior**: Don't prompt for permissions; deny if not pre-approved
- **Use Case**: Restricted execution where only certain tools are allowed
- **Effect**: Automatically denies any tool requiring permission check
- **Safety**: Conservative mode - fails closed rather than prompting

## Permission Mode Filter Implementation

**File**: `cli.js`
**Line**: ~3230

```javascript
Cz=(A)=>{
  let Q=new Set([tu.name,eu.name,Mz]),
  B=TH1().filter((Y)=>!Q.has(Y.name)),
  G=HfA(B,A);
  if(A.mode==="delegate")
    G=G.filter((Y)=>j97.has(Y.name));  // Filter to coordination tools only
  let Z=G.map((Y)=>Y.isEnabled());
  return G.filter((Y,J)=>Z[J])
};
```

Where `j97` is defined as:
```javascript
j97 = new Set([
  sH0,   // "Teammate"
  MH1,   // "TaskCreate"
  RH1,   // "TaskGet"
  jH1,   // "TaskList"
  _H1    // "TaskUpdate"
])
```

## Usage

```bash
# Standard mode
claude

# Auto-accept file edits
claude --permission-mode acceptEdits

# Planning mode
claude --permission-mode plan

# Delegate mode (requires tmux)
tmux
claude --permission-mode delegate

# Bypass all permissions (dangerous!)
claude --permission-mode bypassPermissions --allow-dangerously-skip-permissions

# Conservative mode - deny unprompted tools
claude --permission-mode dontAsk
```

## Compatibility Matrix

| Mode | Prompts User | Executes Tools | Requires Tmux | Allows All Tools |
|------|-------------|----------------|---------------|------------------|
| default | Yes (selective) | Yes | No | Yes |
| acceptEdits | Limited | Yes | No | Yes |
| bypassPermissions | No | Yes | No | Yes |
| plan | No | No (simulated) | No | Yes |
| delegate | Yes | Yes | **Yes** | **No** (coordination only) |
| dontAsk | No | Limited | No | Yes (pre-approved) |

## Design Intent

The `delegate` mode is specifically designed for the Teammate/Swarm feature:

1. **Team Leader** runs in `delegate` mode
   - Can only coordinate and delegate work
   - Cannot directly edit files or run bash commands
   - Uses Teammate tool to spawn workers
   - Uses Task tools to distribute work

2. **Team Workers** run in `default` or `acceptEdits` mode
   - Have full tool access
   - Execute actual implementation work
   - Report status back through mailbox system

This creates a hierarchical delegation pattern where the leader orchestrates and workers execute.
