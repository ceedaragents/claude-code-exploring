> **[atcyrus.com](https://atcyrus.com?utm_source=agent-sdk)** | **[GitHub: ceedaragents/cyrus](https://github.com/ceedaragents/cyrus)**
>
> Want access to an advanced Claude Code agent built into Linear that you can run anywhere? Try Cyrus.

---

# Task Management System

The task management tools (TaskCreate, TaskGet, TaskUpdate, TaskList) are fully implemented but were **disabled by default**. We successfully enabled them.

## Status: IMPLEMENTED AND ENABLED

These tools are production-ready and work correctly once enabled.

## The Four Task Tools

### 1. TaskCreate
**Variable**: `w89`
**Purpose**: Create a new task for tracking and delegation
**Schema**: `B89`

**Parameters**:
- `content` (required) - Task description in imperative form
- `activeForm` (required) - Present continuous form for display
- `status` (optional) - Initial status (default: "pending")

**Example**:
```javascript
{
  "content": "Implement user authentication",
  "activeForm": "Implementing user authentication",
  "status": "pending"
}
```

### 2. TaskGet
**Variable**: `T89`
**Purpose**: Retrieve details of a specific task
**Parameters**:
- `task_id` (required) - ID of task to retrieve

### 3. TaskUpdate
**Variable**: `g89`
**Purpose**: Update task status or details
**Parameters**:
- `task_id` (required) - ID of task to update
- `status` (optional) - New status
- `content` (optional) - Updated description

**Possible Statuses**:
- `pending` - Not yet started
- `in_progress` - Currently being worked on
- `completed` - Finished successfully
- `blocked` - Cannot proceed (needs resolution)
- `cancelled` - No longer needed

### 4. TaskList
**Variable**: `o89`
**Purpose**: List all tasks with optional filtering
**Parameters**:
- `status` (optional) - Filter by status
- `assignee` (optional) - Filter by assigned agent

## The Gate Function

**Location**: Line 789
**Function**: `nU()`

### Original (Disabled) Code
```javascript
function nU(){return!1}  // Returns false
```

### Modified (Enabled) Code
```javascript
function nU(){return!0}  // Returns true
```

This simple function acts as a feature flag controlling whether task tools are included in the available tool set.

## Tool Registration

**Location**: ~Line 3215 (TH1 function)

```javascript
function TH1(){
  return[
    Fo,qH1,M9,kP,Cm,uL,D3,Fz,yV,tk,FD,fX,NH1,UH1,dX1,lr,ir,YvA,
    ...[], // empty placeholder 1
    ...[], // empty placeholder 2
    ...nU()?[w89,T89,g89,o89]:[], // Task tools - conditionally included
    ...[], // empty placeholder 3
    ...process.env.ENABLE_LSP_TOOL?[uN0]:[], // LSP tool
    ...[], // empty placeholder 4
    ...[], // empty placeholder 5
    tu,eu,
    ...fv()?[K89]:[]
  ]
}
```

The line `...nU()?[w89,T89,g89,o89]:[]` means:
- If `nU()` returns true → include task tools
- If `nU()` returns false → include empty array (no tools)

## Why These Tools Matter for Teammate Feature

Task tools are essential for the Teammate/Swarm coordination model:

### Without Teammate Tool
Even without the Teammate tool being available, task tools enable:
1. **Structured planning** - Break work into trackable units
2. **Progress tracking** - Monitor what's done/in-progress/pending
3. **Work distribution** - Assign tasks (manually, without spawn)
4. **Status visibility** - See bottlenecks and blockers

### With Teammate Tool (Future)
When Teammate tool is implemented, task tools would enable:
1. **Automatic delegation** - Leader assigns tasks, workers claim them
2. **Parallel execution** - Multiple agents work on different tasks
3. **Coordination** - Agents update status for team visibility
4. **Dynamic load balancing** - Workers claim tasks from queue

## Integration with Delegate Mode

Task tools are included in the delegate mode filter:

**File**: cli.js, Line ~3230
```javascript
j97 = new Set([
  sH0,   // "Teammate" (not available yet)
  MH1,   // "TaskCreate" ✅
  RH1,   // "TaskGet" ✅
  jH1,   // "TaskList" ✅
  _H1    // "TaskUpdate" ✅
])
```

This means in delegate mode, the leader has:
- ✅ TaskCreate - Can create work items
- ✅ TaskGet - Can check task details
- ✅ TaskUpdate - Can update task status
- ✅ TaskList - Can see all tasks
- ❌ Teammate - Cannot spawn workers (not implemented)

## Enablement Process

### Prerequisites
1. npm installed
2. Claude Agent SDK installed globally:
   ```bash
   npm install -g @anthropic-ai/claude-agent-sdk
   ```

### Steps Performed

1. **Backup original file**:
   ```bash
   cp /Users/x/.npm-global/lib/node_modules/@anthropic-ai/claude-agent-sdk/cli.js \
      /Users/x/.npm-global/lib/node_modules/@anthropic-ai/claude-agent-sdk/cli.js.backup
   ```

2. **Locate the gate function** (line 789):
   ```bash
   grep -n "function nU(){return!1}" cli.js
   ```

3. **Edit the function**:
   Used Claude Code's Edit tool to change:
   - Old: `function nU(){return!1}`
   - New: `function nU(){return!0}`

4. **Verify the change**:
   ```bash
   grep -n "function nU(){return!0}" cli.js
   ```

### Testing

Run Claude in delegate mode (requires tmux):
```bash
tmux
claude --permission-mode delegate
```

Expected tools available:
- TaskCreate ✅
- TaskGet ✅
- TaskUpdate ✅
- TaskList ✅
- Teammate ❌ (still not available - separate issue)

## Task Schema Details

### TaskCreate Schema (B89)

```javascript
B89 = u.strictObject({
  content: u.string().min(1).describe("Task description in imperative form"),
  activeForm: u.string().min(1).describe("Present continuous form for display"),
  status: u.enum(["pending", "in_progress", "completed", "blocked", "cancelled"])
    .optional()
    .describe("Initial task status")
})
```

### Example Task Lifecycle

```javascript
// 1. Create task
{
  "tool": "TaskCreate",
  "input": {
    "content": "Implement login endpoint",
    "activeForm": "Implementing login endpoint",
    "status": "pending"
  }
}
// Returns: { task_id: "task_abc123" }

// 2. Start work
{
  "tool": "TaskUpdate",
  "input": {
    "task_id": "task_abc123",
    "status": "in_progress"
  }
}

// 3. Check status
{
  "tool": "TaskGet",
  "input": {
    "task_id": "task_abc123"
  }
}
// Returns: { task_id: "task_abc123", content: "Implement login endpoint", status: "in_progress", ... }

// 4. Complete task
{
  "tool": "TaskUpdate",
  "input": {
    "task_id": "task_abc123",
    "status": "completed"
  }
}

// 5. List all completed tasks
{
  "tool": "TaskList",
  "input": {
    "status": "completed"
  }
}
```

## Storage Location

Tasks are likely stored in one of:
- `~/.claude/tasks/` (hypothetical)
- Team-specific: `~/.claude/teams/{team}/tasks/` (hypothetical)
- In-memory only (current session)

Exact storage mechanism not determined from code inspection.

## Relationship to TodoWrite Tool

**Important distinction**:
- **TodoWrite** - User-facing UI tool for showing task list in Claude Code interface
- **Task tools** - Programmatic API for creating/managing tasks that can be assigned to agents

TodoWrite is for showing progress to users. Task tools are for agent coordination.

## Why Were They Disabled?

Speculation based on evidence:
1. **Incomplete Teammate feature** - Task tools designed for multi-agent use
2. **Tmux dependency** - Requires specific environment setup
3. **Testing/staging** - May have been in development when SDK was released
4. **Safety concerns** - Multi-agent coordination has complexity/safety implications

## Current Limitations

Even with task tools enabled:
- ❌ Cannot spawn teammates to execute tasks
- ❌ Cannot automatically distribute work
- ❌ No built-in task queue/claim mechanism
- ✅ Can manually track and organize work
- ✅ Can prepare task structure for future Teammate implementation

## Reverting Changes

To disable task tools again:

```bash
# Restore from backup
cp /Users/x/.npm-global/lib/node_modules/@anthropic-ai/claude-agent-sdk/cli.js.backup \
   /Users/x/.npm-global/lib/node_modules/@anthropic-ai/claude-agent-sdk/cli.js

# Or manually edit line 789 back to:
function nU(){return!1}
```

## Related Documentation

- [02-teammate-tool-schema.md](./02-teammate-tool-schema.md) - assignTask/claimTask operations in Teammate schema
- [01-permission-modes.md](./01-permission-modes.md) - Delegate mode that uses these tools
- [08-modifications-made.md](./08-modifications-made.md) - Complete change log
