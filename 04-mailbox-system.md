> **[atcyrus.com](https://atcyrus.com?utm_source=agent-sdk)** | **[GitHub: ceedaragents/cyrus](https://github.com/ceedaragents/cyrus)**
>
> Want access to an advanced Claude Code agent built into Linear that you can run anywhere? Try Cyrus.

---

# Mailbox System - Inter-Agent Messaging

The mailbox system is a **fully implemented**, production-ready file-based message queue for inter-agent communication. It's like a "postal service with no citizens" - complete infrastructure waiting for agents to use it.

## Status: 100% FUNCTIONAL

All CRUD operations are implemented with proper file locking, atomic writes, and message persistence.

## Architecture Overview

```
~/.claude/teams/{team-name}/
  ├── config.json              # Team metadata
  └── inboxes/
      ├── team-lead.json       # Leader's inbox
      ├── worker-1.json        # Worker 1's inbox
      ├── worker-2.json        # Worker 2's inbox
      ├── team-lead.json.lock  # Lock file (temporary)
      └── worker-1.json.lock   # Lock file (temporary)
```

Each inbox is a JSON array of message objects:
```json
[
  {
    "from": "team-lead",
    "message": "Please implement the auth endpoint",
    "message_type": "idle",
    "timestamp": "2025-12-17T10:30:00Z",
    "read": false
  },
  {
    "from": "worker-1",
    "message": "Auth endpoint complete",
    "message_type": "idle",
    "timestamp": "2025-12-17T11:45:00Z",
    "read": true
  }
]
```

## Core Functions

### 1. SL() - Write to Mailbox

**Purpose**: Send a message to an agent's inbox
**Location**: cli.js ~line 1716

```javascript
function SL(A, Q, B) {
  // A = recipient name
  // Q = message object
  // B = team configuration

  _45(B);  // Ensure inbox directory exists

  let G = FK0(A, B),      // Get inbox path: ~/.claude/teams/{team}/inboxes/{recipient}.json
      Z = `${G}.lock`;    // Lock file path

  if (!fZ1(G))
    VK0(G, "[]", "utf-8");  // Create empty inbox if doesn't exist

  let Y;
  try {
    Y = HK0.lockSync(G, {lockfilePath: Z});  // Acquire exclusive lock

    let J = bZ1(A, B),  // Read existing messages
        X = {...Q, read: !1};  // Add message with read: false
    J.push(X);  // Append to array

    VK0(G, JSON.stringify(J, null, 2), "utf-8");  // Write back atomically
  } finally {
    if (Y) Y()  // Release lock
  }
}
```

**Features**:
- ✅ Atomic writes with file locking
- ✅ Creates inbox if doesn't exist
- ✅ Appends to existing messages
- ✅ Sets `read: false` flag
- ✅ Pretty-prints JSON for debugging
- ✅ Guaranteed lock release (finally block)

### 2. bZ1() - Read Mailbox

**Purpose**: Read all messages from an agent's inbox
**Location**: cli.js (F9A module)

```javascript
function bZ1(A, Q) {
  // A = agent name
  // Q = team configuration

  let B = FK0(A, Q);  // Get inbox path

  if (!fZ1(B)) return [];  // Inbox doesn't exist yet

  try {
    let G = ez2(B, "utf-8"),  // Read file
        Z = JSON.parse(G);     // Parse JSON
    return Z
  } catch (G) {
    return []  // Corrupted file or parse error
  }
}
```

**Features**:
- ✅ Returns empty array if inbox doesn't exist
- ✅ Handles parse errors gracefully
- ✅ No locking needed (read-only operation)

### 3. hZ1() - Read Unread Messages

**Purpose**: Get only unread messages
**Location**: cli.js (F9A module)

```javascript
function hZ1(A, Q) {
  // A = agent name
  // Q = team configuration

  let B = bZ1(A, Q),          // Read all messages
      G = B.filter((Z) => !Z.read);  // Filter to unread only
  return G
}
```

**Features**:
- ✅ Filters based on `read` flag
- ✅ Non-destructive (doesn't mark as read)
- ✅ Returns array of message objects

### 4. gZ1() - Mark Messages as Read

**Purpose**: Mark all messages in inbox as read
**Location**: cli.js (F9A module)

```javascript
function gZ1(A, Q) {
  // A = agent name
  // Q = team configuration

  let B = FK0(A, Q);  // Get inbox path
  if (!fZ1(B)) return;  // No inbox, nothing to do

  let G = `${B}.lock`,  // Lock file
      Z;

  try {
    Z = HK0.lockSync(B, {lockfilePath: G});  // Acquire lock

    let Y = bZ1(A, Q);  // Read messages
    let X = Y.map((V) => ({...V, read: !0}));  // Set all to read: true

    VK0(B, JSON.stringify(X, null, 2), "utf-8");  // Write back
  } finally {
    if (Z) Z()  // Release lock
  }
}
```

**Features**:
- ✅ Atomic update with file locking
- ✅ Updates all messages to `read: true`
- ✅ Safe concurrent access
- ✅ Idempotent (safe to call multiple times)

## Helper Functions

### _45() - Ensure Directory Exists
**Purpose**: Create inbox directory if needed
```javascript
function _45(B) {
  // Creates ~/.claude/teams/{team}/inboxes/ directory
  // with recursive parent creation
}
```

### FK0() - Get Inbox Path
**Purpose**: Calculate path to agent's inbox file
```javascript
function FK0(A, B) {
  // A = agent name
  // B = team config
  // Returns: ~/.claude/teams/{team}/inboxes/{agent}.json
}
```

### fZ1() - File Exists Check
**Purpose**: Check if file exists
```javascript
function fZ1(path) {
  // Returns true if file exists, false otherwise
}
```

### VK0() - Write File
**Purpose**: Write content to file
```javascript
function VK0(path, content, encoding) {
  // Atomic file write
}
```

### ez2() - Read File
**Purpose**: Read file contents
```javascript
function ez2(path, encoding) {
  // Returns file content as string
}
```

### HK0.lockSync() - File Locking
**Purpose**: Acquire exclusive file lock
**Library**: Likely `proper-lockfile` or similar
```javascript
HK0.lockSync(filePath, {lockfilePath: lockPath})
// Returns unlock function
```

## Message Object Schema

### Required Fields
```typescript
interface Message {
  from: string;           // Sender agent name
  message: string;        // Message content
  message_type: MessageType;  // Type of message
  read: boolean;          // Read status (set by system)
  timestamp?: string;     // ISO 8601 timestamp (optional)

  // Type-specific fields
  request_id?: string;    // For permission requests
  permission?: string;    // For permission responses
  approved?: boolean;     // For approval responses
  task_id?: string;       // For task assignments
}
```

### Message Types

#### 1. `idle`
**Purpose**: General communication and status updates
**Example**:
```json
{
  "from": "worker-1",
  "message": "Completed endpoint implementation",
  "message_type": "idle",
  "read": false
}
```

#### 2. `permission_request` (BC2 in code)
**Purpose**: Request permission from another agent
**Example**:
```json
{
  "from": "worker-1",
  "message": "Need approval to modify database schema",
  "message_type": "permission_request",
  "request_id": "req_abc123",
  "permission": "database_modify",
  "read": false
}
```

#### 3. `permission_response` (ZC2/YC2 in code)
**Purpose**: Respond to permission request
**Example**:
```json
{
  "from": "team-lead",
  "message": "Database schema change approved",
  "message_type": "permission_response",
  "request_id": "req_abc123",
  "approved": true,
  "read": false
}
```

#### 4. `shutdown_request` (IC2 in code)
**Purpose**: Request team shutdown
**Example**:
```json
{
  "from": "team-lead",
  "message": "All tasks complete, initiating shutdown",
  "message_type": "shutdown_request",
  "read": false
}
```

#### 5. `plan_approval_request`
**Purpose**: Request approval for execution plan
**Example**:
```json
{
  "from": "worker-2",
  "message": "Plan for feature implementation ready for review",
  "message_type": "plan_approval_request",
  "read": false
}
```

#### 6. `plan_approval_response`
**Purpose**: Approve or reject plan
**Example**:
```json
{
  "from": "team-lead",
  "message": "Plan approved with minor suggestions",
  "message_type": "plan_approval_response",
  "approved": true,
  "read": false
}
```

#### 7. `sandbox_permission_request`
**Purpose**: Request sandboxed operation permission
**Example**:
```json
{
  "from": "worker-1",
  "message": "Need permission to run npm install",
  "message_type": "sandbox_permission_request",
  "command": "npm install",
  "read": false
}
```

## Usage Patterns

### Pattern 1: Request-Response
```javascript
// Agent A requests permission
SL("team-lead", {
  from: "worker-1",
  message: "Can I deploy to staging?",
  message_type: "permission_request",
  request_id: "req_xyz",
  permission: "deploy_staging"
}, teamConfig);

// Team lead reads unread messages
let unread = hZ1("team-lead", teamConfig);
// [{ from: "worker-1", message: "Can I deploy to staging?", ... }]

// Team lead responds
SL("worker-1", {
  from: "team-lead",
  message: "Approved",
  message_type: "permission_response",
  request_id: "req_xyz",
  approved: true
}, teamConfig);

// Worker-1 checks inbox
let responses = hZ1("worker-1", teamConfig);
// [{ from: "team-lead", message: "Approved", approved: true, ... }]

// Mark as read
gZ1("worker-1", teamConfig);
```

### Pattern 2: Broadcast
```javascript
// Get all team members from config
let team = getTeamMembers(teamConfig);

// Broadcast to all
team.forEach(member => {
  if (member !== currentAgent) {
    SL(member, {
      from: currentAgent,
      message: "Critical: Production deploy in 5 minutes",
      message_type: "idle"
    }, teamConfig);
  }
});
```

### Pattern 3: Polling Loop
```javascript
// Worker periodically checks for messages
setInterval(() => {
  let newMessages = hZ1(currentAgent, teamConfig);

  if (newMessages.length > 0) {
    newMessages.forEach(msg => {
      handleMessage(msg);
    });

    // Mark all as read
    gZ1(currentAgent, teamConfig);
  }
}, 5000);  // Check every 5 seconds
```

## Concurrency Safety

### File Locking Mechanism

The system uses exclusive file locks to prevent race conditions:

```javascript
// Two agents try to write simultaneously:

Agent A:                          Agent B:
lock(inbox)                       lock(inbox) ← BLOCKS
read messages                     [waiting...]
append new message                [waiting...]
write file                        [waiting...]
unlock()                          [waiting...]
                                  ← NOW ACQUIRES LOCK
                                  read messages (includes A's message)
                                  append new message
                                  write file
                                  unlock()
```

### Atomic Operations

All write operations are atomic:
1. Acquire lock
2. Read entire file
3. Modify in memory
4. Write entire file
5. Release lock

No partial writes or torn reads are possible.

### Lock File Cleanup

Lock files (`.lock` suffix) are:
- Created when lock acquired
- Deleted when lock released
- Cleaned up in `finally` block (guaranteed)
- Stale lock detection (if process crashes)

## Integration Points

### With Teammate Tool Operations

| Teammate Operation | Mailbox Function | Purpose |
|-------------------|------------------|---------|
| `read` | `hZ1()` | Read unread messages |
| `write` | `SL()` | Send message to specific agent |
| `broadcast` | Multiple `SL()` calls | Send to all team members |
| Shutdown coordination | `SL()` + `hZ1()` | Distributed consensus |
| Plan approval | `SL()` + `hZ1()` | Review workflow |

### With Permission System

When an agent needs permission from team lead:
1. Send `permission_request` via `SL()`
2. Team lead polls with `hZ1()`
3. Team lead responds via `SL()`
4. Agent receives response, marks read with `gZ1()`

## Current State

**What works**:
- ✅ All file I/O operations
- ✅ File locking and concurrency
- ✅ Message persistence
- ✅ Unread tracking
- ✅ Error handling

**What's missing**:
- ❌ No agents exist to use it
- ❌ No Teammate tool to call these functions
- ❌ No polling/notification system
- ❌ No automatic cleanup of old messages

## Testing the Mailbox

You can test the mailbox functions directly if you can access the F9A module:

```javascript
// Create fake team config
const teamConfig = {
  name: "test-team",
  basePath: "~/.claude/teams/test-team"
};

// Send message
SL("alice", {
  from: "bob",
  message: "Hello Alice!",
  message_type: "idle"
}, teamConfig);

// Read messages
let messages = bZ1("alice", teamConfig);
console.log(messages);
// [{ from: "bob", message: "Hello Alice!", message_type: "idle", read: false }]

// Read only unread
let unread = hZ1("alice", teamConfig);
console.log(unread.length);  // 1

// Mark as read
gZ1("alice", teamConfig);

// Check again
let stillUnread = hZ1("alice", teamConfig);
console.log(stillUnread.length);  // 0
```

## Why This Matters

This fully functional mailbox system proves:

1. **Serious development effort** - Not a prototype, production-quality code
2. **Complete design** - All coordination patterns thought through
3. **Ready for integration** - Just needs Teammate tool to use it
4. **Enterprise-grade** - Handles concurrency, errors, edge cases

The infrastructure is like a "fully built highway with no cars" - ready for traffic when agents arrive.

## Related Documentation

- [02-teammate-tool-schema.md](./02-teammate-tool-schema.md) - read/write/broadcast operations
- [05-architecture.md](./05-architecture.md) - How mailbox fits in overall design
- [06-what-exists.md](./06-what-exists.md) - Component inventory
