> **[atcyrus.com](https://atcyrus.com?utm_source=agent-sdk)** | **[GitHub: ceedaragents/cyrus](https://github.com/ceedaragents/cyrus)**
>
> Want access to an advanced Claude Code agent built into Linear that you can run anywhere? Try Cyrus.

---

# Teammate Tool Schema

Complete schema definition for the (unimplemented) Teammate multi-agent coordination tool.

## Status: SCHEMA ONLY - NO IMPLEMENTATION

**Critical Finding**: This schema is **orphaned** - it's defined in the code but never instantiated as a tool object. The schema appears exactly **once** in the entire 11MB cli.js file and is never referenced in the tool registration system.

## Source Location

**File**: `cli.js`
**Variable**: `qgZ`
**Line**: ~2146

## Complete Schema (Zod Definition)

```javascript
qgZ = u.strictObject({
  operation: u.enum([
    "spawn",
    "spawnTeam",
    "cleanup",
    "read",
    "write",
    "broadcast",
    "assignTask",
    "claimTask",
    "requestShutdown",
    "approveShutdown",
    "rejectShutdown",
    "approvePlan",
    "rejectPlan"
  ]).describe("Operation: spawn a teammate, spawnTeam to create a team, cleanup team resources, read mailbox, write to mailbox, broadcast to team, assignTask, claimTask, requestShutdown, approveShutdown, rejectShutdown for shutdown coordination, approvePlan/rejectPlan for plan approval workflow"),

  name: u.string().optional().describe("Name for the teammate (for spawn operation)"),

  prompt: u.string().optional().describe("Initial prompt/task for the teammate (for spawn operation)"),

  cwd: u.string().optional().describe("Working directory for the teammate (defaults to current directory)"),

  use_worktree: u.boolean().optional().describe("Whether to use git worktree for isolation (for spawn operation)"),

  use_splitpane: u.boolean().optional().describe("Whether to use tmux split pane instead of new window (for spawn operation)"),

  plan_mode_required: u.boolean().optional().describe("Whether teammate must start in plan mode and get approval before executing (for spawn operation)"),

  team_name: u.string().optional().describe("Name of the team (for spawnTeam operation)"),

  description: u.string().optional().describe("Description of the team's purpose (for spawnTeam operation)"),

  recipient: u.string().optional().describe("Name of the teammate to send message to (for write operation)"),

  message: u.string().optional().describe("Message content to send"),

  message_type: u.enum(["idle", "permission_request", "permission_response", "shutdown_request", "plan_approval_request", "plan_approval_response", "sandbox_permission_request"]).optional().describe("Type of message being sent"),

  task_id: u.string().optional().describe("ID of the task to assign or claim"),

  force: u.boolean().optional().describe("Force shutdown even if teammates object (for requestShutdown)"),

  reason: u.string().optional().describe("Reason for shutdown/rejection")
})
```

## 13 Operations Breakdown

### Team Lifecycle

#### 1. `spawnTeam`
**Purpose**: Create a new team configuration
**Parameters**:
- `team_name` (required) - Name identifier for the team
- `description` (optional) - Team purpose description

**Expected Behavior**:
- Create team directory at `~/.claude/teams/{team_name}/`
- Initialize `config.json` with team metadata
- Set up mailbox infrastructure in `inboxes/` subdirectory

**Example**:
```javascript
{
  "operation": "spawnTeam",
  "team_name": "feature-implementation",
  "description": "Team implementing user authentication feature"
}
```

#### 2. `spawn`
**Purpose**: Launch a new AI teammate in separate tmux pane/window
**Parameters**:
- `name` (required) - Unique identifier for teammate
- `prompt` (required) - Initial task/instructions
- `cwd` (optional) - Working directory (defaults to current)
- `use_worktree` (optional) - Use git worktree for isolation
- `use_splitpane` (optional) - Split pane vs new window
- `plan_mode_required` (optional) - Require plan approval before execution

**Expected Behavior**:
- Create new tmux pane (or window)
- Optionally create git worktree
- Initialize Claude instance with prompt
- Set up mailbox for communication
- Register teammate in team config

**Example**:
```javascript
{
  "operation": "spawn",
  "name": "backend-dev",
  "prompt": "Implement the /api/auth/login endpoint",
  "cwd": "/path/to/project",
  "use_worktree": true,
  "plan_mode_required": true
}
```

#### 3. `cleanup`
**Purpose**: Tear down team resources
**Parameters**: None (uses current team context)

**Expected Behavior**:
- Shut down all teammate processes
- Clean up git worktrees
- Archive or delete team directory
- Close tmux panes/windows

### Inter-Agent Messaging

#### 4. `read`
**Purpose**: Read messages from mailbox
**Parameters**: None (reads current agent's inbox)

**Expected Behavior**:
- Read from `~/.claude/teams/{team}/inboxes/{agent-name}.json`
- Return unread messages
- Mark messages as read

**Example**:
```javascript
{
  "operation": "read"
}
```

#### 5. `write`
**Purpose**: Send message to another teammate
**Parameters**:
- `recipient` (required) - Target teammate name
- `message` (required) - Message content
- `message_type` (required) - Type of message

**Expected Behavior**:
- Acquire file lock on recipient's inbox
- Append message to inbox JSON array
- Release lock
- Set `read: false` flag

**Example**:
```javascript
{
  "operation": "write",
  "recipient": "backend-dev",
  "message": "Authentication endpoint is ready for integration",
  "message_type": "idle"
}
```

#### 6. `broadcast`
**Purpose**: Send message to all teammates
**Parameters**:
- `message` (required) - Message content
- `message_type` (required) - Type of message

**Expected Behavior**:
- Iterate through all teammates in team config
- Write message to each inbox
- Skip self

**Example**:
```javascript
{
  "operation": "broadcast",
  "message": "Beginning deployment process, please pause work",
  "message_type": "idle"
}
```

### Task Coordination

#### 7. `assignTask`
**Purpose**: Assign a task to a specific teammate
**Parameters**:
- `task_id` (required) - ID from TaskCreate
- `recipient` (required) - Teammate to assign to

**Expected Behavior**:
- Update task status to "assigned"
- Set assignee field
- Notify recipient via mailbox

**Example**:
```javascript
{
  "operation": "assignTask",
  "task_id": "task_abc123",
  "recipient": "backend-dev"
}
```

#### 8. `claimTask`
**Purpose**: Claim an unassigned task
**Parameters**:
- `task_id` (required) - ID of task to claim

**Expected Behavior**:
- Check task is unassigned
- Set current agent as assignee
- Update task status to "in_progress"

**Example**:
```javascript
{
  "operation": "claimTask",
  "task_id": "task_abc123"
}
```

### Shutdown Coordination

#### 9. `requestShutdown`
**Purpose**: Request team shutdown
**Parameters**:
- `reason` (optional) - Reason for shutdown
- `force` (optional) - Force shutdown without approval

**Expected Behavior**:
- Broadcast shutdown request to all teammates
- Wait for approvals (unless forced)
- Initiate cleanup sequence

**Example**:
```javascript
{
  "operation": "requestShutdown",
  "reason": "All tasks completed successfully"
}
```

#### 10. `approveShutdown`
**Purpose**: Approve shutdown request
**Parameters**: None

**Expected Behavior**:
- Send approval message to requester
- Mark self as ready for shutdown
- Complete any cleanup tasks

#### 11. `rejectShutdown`
**Purpose**: Reject shutdown request
**Parameters**:
- `reason` (required) - Why shutdown is rejected

**Expected Behavior**:
- Send rejection message
- Continue normal operation

**Example**:
```javascript
{
  "operation": "rejectShutdown",
  "reason": "Still processing critical task_xyz789"
}
```

### Plan Approval Workflow

#### 12. `approvePlan`
**Purpose**: Approve a teammate's execution plan
**Parameters**:
- `recipient` (required) - Teammate whose plan to approve

**Expected Behavior**:
- Send approval message
- Allow teammate to exit plan mode
- Begin execution

#### 13. `rejectPlan`
**Purpose**: Reject a teammate's execution plan
**Parameters**:
- `recipient` (required) - Teammate whose plan to reject
- `reason` (required) - Feedback on plan

**Expected Behavior**:
- Send rejection with feedback
- Teammate revises plan

## Message Types

### 1. `idle`
General status updates and coordination messages

### 2. `permission_request`
Request permission approval from another agent

### 3. `permission_response`
Respond to permission request (approve/deny)

### 4. `shutdown_request`
Request team shutdown

### 5. `plan_approval_request`
Request approval for execution plan

### 6. `plan_approval_response`
Approve or reject plan

### 7. `sandbox_permission_request`
Request permission for sandboxed operation

## Tool Name

**Constant**: `sH0 = "Teammate"`
**Location**: Line 2137

## Why This Schema Is Orphaned

**Evidence from code inspection**:

1. Schema defined once: `qgZ = u.strictObject({...})`
2. Grep search for `qgZ`: **1 result only** (definition)
3. Not present in `TH1()` tool array
4. Not referenced in any tool creation function
5. Not included in tool exports

**Contrast with working tools**:
- TaskCreate uses schema `B89` which IS in TH1()
- Grep for `B89` returns multiple results (definition + usage)

## What Would Be Needed

To make this schema functional:

1. Create tool object:
```javascript
const TeammateToolObject = {
  name: sH0,  // "Teammate"
  schema: qgZ,
  execute: async (input) => {
    // Implementation for all 13 operations
  },
  isEnabled: () => {
    return !!process.env.TMUX;  // tmux prerequisite
  }
}
```

2. Add to TH1() array:
```javascript
function TH1(){
  return[
    // ... existing tools ...
    TeammateToolObject,  // ← Add here
    // ... rest of tools ...
  ]
}
```

3. Implement execute function with:
   - tmux pane/window creation
   - Git worktree management
   - Mailbox read/write operations (helpers exist!)
   - Task coordination logic
   - Shutdown orchestration

## Related Documentation

See also:
- [04-mailbox-system.md](./04-mailbox-system.md) - The messaging infrastructure that DOES exist
- [03-task-management.md](./03-task-management.md) - The task tools that work with this schema
- [07-file-locations.md](./07-file-locations.md) - Exact line numbers for all components
