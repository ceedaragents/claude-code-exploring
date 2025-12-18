> **[atcyrus.com](https://atcyrus.com?utm_source=agent-sdk)** | **[GitHub: ceedaragents/cyrus](https://github.com/ceedaragents/cyrus)**
>
> Want access to an advanced Claude Code agent built into Linear that you can run anywhere? Try Cyrus.

---

# Teammate/Swarm Feature Architecture

Complete architectural design of the multi-agent coordination system found in Claude Agent SDK v0.1.72.

## High-Level Overview

```
┌─────────────────────────────────────────────────────────────┐
│                        Team Leader                          │
│                  (delegate permission mode)                 │
│                                                             │
│  Available Tools:                                           │
│  - Teammate (spawn, broadcast, assign, shutdown)            │
│  - TaskCreate, TaskGet, TaskUpdate, TaskList                │
│                                                             │
│  Restrictions:                                              │
│  - No file editing (Read, Write, Edit blocked)             │
│  - No bash commands                                         │
│  - Coordination only                                        │
└─────────────────────────────────────────────────────────────┘
         │                    │                    │
         │ spawn              │ spawn              │ spawn
         ▼                    ▼                    ▼
┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐
│   Worker Agent   │  │   Worker Agent   │  │   Worker Agent   │
│     (tmux pane)  │  │     (tmux pane)  │  │     (tmux pane)  │
│                  │  │                  │  │                  │
│  Full tool set:  │  │  Full tool set:  │  │  Full tool set:  │
│  - Read/Write    │  │  - Read/Write    │  │  - Read/Write    │
│  - Edit          │  │  - Edit          │  │  - Edit          │
│  - Bash          │  │  - Bash          │  │  - Bash          │
│  - Grep/Glob     │  │  - Grep/Glob     │  │  - Grep/Glob     │
│                  │  │                  │  │                  │
│  Optional:       │  │  Optional:       │  │  Optional:       │
│  - Git worktree  │  │  - Git worktree  │  │  - Git worktree  │
│  - Plan mode     │  │  - Plan mode     │  │  - Plan mode     │
└──────────────────┘  └──────────────────┘  └──────────────────┘
         ▲                    ▲                    ▲
         │                    │                    │
         └────────────────────┴────────────────────┘
                           Mailbox
                    (file-based messaging)
```

## Component Stack

### Layer 1: Foundation
**Status**: ✅ Complete

- **tmux Integration**
  - Prerequisite: `process.env.TMUX` must be set
  - Window/pane management for agent isolation
  - Terminal multiplexing for parallel execution

- **File System**
  - Team directory: `~/.claude/teams/{team-name}/`
  - Config storage: `config.json`
  - Inbox directory: `inboxes/`
  - Persistent state across sessions

### Layer 2: Communication
**Status**: ✅ Complete

- **Mailbox System** (see [04-mailbox-system.md](./04-mailbox-system.md))
  - Functions: `SL()`, `bZ1()`, `hZ1()`, `gZ1()`
  - File locking with `HK0.lockSync()`
  - 7 message types supported
  - Atomic operations
  - Unread tracking

- **Message Types**
  - `idle` - General communication
  - `permission_request` - Permission coordination
  - `permission_response` - Approval/denial
  - `shutdown_request` - Shutdown coordination
  - `plan_approval_request` - Plan review workflow
  - `plan_approval_response` - Plan feedback
  - `sandbox_permission_request` - Sandboxed operations

### Layer 3: Task Management
**Status**: ✅ Complete (we enabled it)

- **Task Tools** (see [03-task-management.md](./03-task-management.md))
  - TaskCreate (`w89`) - Create work items
  - TaskGet (`T89`) - Retrieve task details
  - TaskUpdate (`g89`) - Update status/content
  - TaskList (`o89`) - Query tasks with filters

- **Task States**
  - `pending` - Not started
  - `in_progress` - Being worked on
  - `completed` - Finished
  - `blocked` - Cannot proceed
  - `cancelled` - No longer needed

### Layer 4: Permission System
**Status**: ✅ Complete

- **Permission Modes** (see [01-permission-modes.md](./01-permission-modes.md))
  - `delegate` - Leader mode (coordination only)
  - `default` - Worker mode (full tools)
  - `acceptEdits` - Auto-approve file changes
  - `bypassPermissions` - No checks (dangerous)
  - `plan` - Planning mode (no execution)
  - `dontAsk` - Deny unprompted tools

- **Tool Filtering**
  - Function: `Cz()` at line ~3230
  - Delegate mode filter: `j97` set
  - Allowed in delegate: `[Teammate, TaskCreate, TaskGet, TaskUpdate, TaskList]`

### Layer 5: Coordination (Teammate Tool)
**Status**: ❌ Schema only, no implementation

- **Tool Operations** (see [02-teammate-tool-schema.md](./02-teammate-tool-schema.md))
  - **Team Lifecycle**: spawnTeam, spawn, cleanup
  - **Messaging**: read, write, broadcast
  - **Tasks**: assignTask, claimTask
  - **Shutdown**: requestShutdown, approveShutdown, rejectShutdown
  - **Planning**: approvePlan, rejectPlan

- **Missing Implementation**
  - Tool object doesn't exist
  - No spawn logic
  - No tmux automation
  - No git worktree automation

### Layer 6: Git Isolation
**Status**: ❌ Designed but not implemented

- **Git Worktree Support**
  - `use_worktree` parameter in spawn operation
  - Intent: Each agent gets isolated working copy
  - Prevents merge conflicts during parallel work
  - Shared .git directory

- **Expected Behavior**:
  ```bash
  # Team leader in main working directory
  /project/

  # Worker 1 gets worktree
  /project/.worktrees/worker-1/

  # Worker 2 gets worktree
  /project/.worktrees/worker-2/

  # All share .git database
  /project/.git/
  ```

### Layer 7: UI/UX Integration
**Status**: ❌ Removed from codebase

- **ExitPlanMode Integration**
  - `launchSwarm` parameter (boolean)
  - `teammateCount` parameter (number)
  - Documentation at line 2312-2342

- **Removed UI Code**
  - Teammate count selection options (was at line ~2356)
  - Replaced with empty array: `...[],`
  - Indicates intentional feature disablement

## Information Flow

### Scenario: Leader Spawns Team

```
1. User runs:
   tmux
   claude --permission-mode delegate

2. Leader creates team:
   Teammate({
     operation: "spawnTeam",
     team_name: "feature-impl",
     description: "Implementing auth feature"
   })

   Creates:
   ~/.claude/teams/feature-impl/
     ├── config.json
     └── inboxes/

3. Leader creates tasks:
   TaskCreate({ content: "Implement /login endpoint", ... })
   TaskCreate({ content: "Add JWT validation", ... })
   TaskCreate({ content: "Write tests", ... })

4. Leader spawns workers:
   Teammate({
     operation: "spawn",
     name: "backend-dev",
     prompt: "You are a backend developer. Claim and complete tasks.",
     use_worktree: true
   })

   Expected: Opens new tmux pane with Claude instance

5. Worker claims task:
   TaskUpdate({ task_id: "task_123", status: "in_progress" })

6. Worker completes work, notifies leader:
   Teammate({
     operation: "write",
     recipient: "team-lead",
     message: "Login endpoint complete",
     message_type: "idle"
   })

7. Leader checks status:
   TaskList({ status: "completed" })
   Teammate({ operation: "read" })  // Check mailbox

8. All tasks done, shutdown:
   Teammate({
     operation: "requestShutdown",
     reason: "All tasks completed successfully"
   })
```

## Data Structures

### Team Config (config.json)

```json
{
  "name": "feature-impl",
  "description": "Implementing auth feature",
  "created": "2025-12-17T10:00:00Z",
  "leader": "team-lead",
  "members": [
    {
      "name": "team-lead",
      "role": "leader",
      "permission_mode": "delegate",
      "tmux_pane": "%0"
    },
    {
      "name": "backend-dev",
      "role": "worker",
      "permission_mode": "acceptEdits",
      "tmux_pane": "%1",
      "cwd": "/project/.worktrees/backend-dev"
    },
    {
      "name": "frontend-dev",
      "role": "worker",
      "permission_mode": "acceptEdits",
      "tmux_pane": "%2",
      "cwd": "/project/.worktrees/frontend-dev"
    }
  ],
  "tasks": [
    {
      "id": "task_123",
      "content": "Implement /login endpoint",
      "status": "completed",
      "assignee": "backend-dev",
      "created": "2025-12-17T10:05:00Z",
      "completed": "2025-12-17T10:45:00Z"
    }
  ]
}
```

### Inbox File (inboxes/backend-dev.json)

```json
[
  {
    "from": "team-lead",
    "message": "Task task_123 assigned to you",
    "message_type": "idle",
    "timestamp": "2025-12-17T10:05:00Z",
    "read": true
  },
  {
    "from": "frontend-dev",
    "message": "Need the JWT secret format",
    "message_type": "idle",
    "timestamp": "2025-12-17T10:30:00Z",
    "read": false
  }
]
```

## Permission Delegation Pattern

### Traditional Claude Session
```
User ──> Claude (all tools available)
         ├── Read files
         ├── Edit files
         ├── Run bash
         └── Make changes
```

### Swarm Pattern
```
User ──> Team Leader (delegate mode)
         ├── Create tasks
         ├── Spawn workers
         ├── Coordinate
         └── Monitor progress
              │
              ├──> Worker 1 (default mode)
              │    ├── Claim task_1
              │    ├── Read/edit files
              │    ├── Run tests
              │    └── Report completion
              │
              ├──> Worker 2 (default mode)
              │    ├── Claim task_2
              │    ├── Implement feature
              │    └── Report completion
              │
              └──> Worker 3 (plan mode required)
                   ├── Claim task_3
                   ├── Create plan
                   ├── Request approval ──> Leader reviews
                   └── Execute after approval
```

## Concurrency Model

### Sequential (Current)
```
Claude executes:
  Task 1 (30 minutes)
  Task 2 (20 minutes)
  Task 3 (40 minutes)
Total: 90 minutes
```

### Parallel (With Swarm)
```
Worker 1: Task 1 (30 minutes) ─────────┐
Worker 2: Task 2 (20 minutes) ────┐    │
Worker 3: Task 3 (40 minutes) ──────────┤
                                        │
Total: 40 minutes (longest task)       │
```

## Safety Features

### 1. Delegate Mode Restrictions
Leader cannot directly modify code:
- ❌ No Edit tool
- ❌ No Write tool
- ❌ No Bash tool
- ✅ Read tool allowed (monitoring)
- ✅ Coordination tools only

### 2. Plan Mode Requirement
Workers can be spawned with `plan_mode_required: true`:
1. Worker creates plan
2. Worker sends plan_approval_request
3. Leader reviews
4. Leader sends approvePlan or rejectPlan
5. Worker executes only after approval

### 3. Permission Coordination
Workers can request permissions from leader:
```javascript
// Worker needs approval
Teammate({
  operation: "write",
  recipient: "team-lead",
  message: "Request permission to drop database table",
  message_type: "permission_request",
  permission: "database_drop"
})

// Leader must explicitly approve
Teammate({
  operation: "write",
  recipient: "worker-1",
  message: "Permission denied - use migration instead",
  message_type: "permission_response",
  approved: false
})
```

### 4. Graceful Shutdown
Distributed consensus for shutdown:
1. Leader sends requestShutdown
2. Workers respond with approveShutdown or rejectShutdown
3. Rejection includes reason
4. Leader waits for consensus or uses force flag

## Git Worktree Benefits

### Without Worktrees
```
Problem: Workers share same working directory
- Merge conflicts
- File locking issues
- Stepping on each other's changes
```

### With Worktrees
```
Solution: Each worker has isolated working copy

Project structure:
/project/
  ├── .git/                    # Shared database
  ├── src/                     # Leader's copy
  │   └── main.ts
  ├── .worktrees/
  │   ├── worker-1/            # Worker 1's isolated copy
  │   │   └── src/
  │   │       └── main.ts
  │   └── worker-2/            # Worker 2's isolated copy
  │       └── src/
  │           └── main.ts

Each worker can:
- Make changes independently
- Run tests in isolation
- Commit to separate branches
- No conflicts until merge time
```

## Module Organization (F9A)

The F9A module contains all Teammate-related code:

```javascript
const F9A = {
  // Constants
  sH0: "Teammate",  // Tool name

  // Schema
  qgZ: /* Teammate tool schema */,

  // Mailbox functions
  SL: /* Write to mailbox */,
  bZ1: /* Read mailbox */,
  hZ1: /* Read unread */,
  gZ1: /* Mark as read */,

  // Helper functions
  _45: /* Ensure directory exists */,
  FK0: /* Get inbox path */,
  fZ1: /* File exists check */,
  VK0: /* Write file */,
  ez2: /* Read file */,

  // Team management
  /* Functions for team config I/O */
}
```

Everything is contained in one logical module, but the tool object itself doesn't exist.

## Why This Design Makes Sense

### Problem It Solves
1. **Parallelization** - Multiple tasks executed simultaneously
2. **Specialization** - Different workers with different prompts/expertise
3. **Scale** - Large projects broken into manageable pieces
4. **Coordination** - Structured communication and task distribution
5. **Safety** - Leader oversight, plan approval workflows

### Use Cases
- **Large refactors** - Multiple files need updating in parallel
- **Feature implementation** - Backend + Frontend + Tests simultaneously
- **Code review** - One agent writes, another reviews
- **Testing** - One implements, another writes tests concurrently
- **Documentation** - Code and docs updated together

### Architecture Strengths
- ✅ Clean separation of concerns (leader vs workers)
- ✅ Flexible permission model
- ✅ Robust message passing
- ✅ Git isolation prevents conflicts
- ✅ Graceful error handling
- ✅ Audit trail (all messages persisted)

## Current Implementation Status

| Component | Status | Completeness |
|-----------|--------|--------------|
| tmux prerequisite | ✅ Implemented | 100% |
| Permission modes | ✅ Implemented | 100% |
| Mailbox system | ✅ Implemented | 100% |
| Task tools | ✅ Implemented (we enabled) | 100% |
| Teammate schema | ✅ Defined | 100% |
| Team file I/O | ✅ Implemented | 100% |
| Tool object | ❌ Missing | 0% |
| Spawn logic | ❌ Missing | 0% |
| tmux automation | ❌ Missing | 0% |
| Git worktree automation | ❌ Missing | 0% |
| UI integration | ❌ Removed | 0% |

**Overall**: ~60% complete

## What Would Be Needed to Complete

### 1. Create Tool Object (~100 lines)
```javascript
const TeammateToolObject = {
  name: sH0,
  schema: qgZ,
  execute: async (input) => {
    switch(input.operation) {
      case 'spawn': return await spawnTeammate(input);
      case 'spawnTeam': return await createTeam(input);
      case 'read': return await readMailbox(input);
      case 'write': return await writeMessage(input);
      // ... etc
    }
  },
  isEnabled: () => !!process.env.TMUX
};
```

### 2. Implement Spawn Logic (~300 lines)
- tmux pane/window creation
- Git worktree setup
- Claude process initialization
- Team config updates
- Mailbox initialization

### 3. Register Tool (~1 line)
Add `TeammateToolObject` to TH1() array

### 4. Test and Debug (~varies)
- Multi-agent coordination
- Message passing reliability
- Shutdown sequences
- Error handling

**Total estimate**: ~500-1000 lines of code, mostly tmux and git automation.

## Related Documentation

- [02-teammate-tool-schema.md](./02-teammate-tool-schema.md) - Complete operation details
- [04-mailbox-system.md](./04-mailbox-system.md) - Communication layer
- [06-what-exists.md](./06-what-exists.md) - Component inventory
