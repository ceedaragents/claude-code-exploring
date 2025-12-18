> **[atcyrus.com](https://atcyrus.com?utm_source=agent-sdk)** | **[GitHub: ceedaragents/cyrus](https://github.com/ceedaragents/cyrus)**
>
> Want access to an advanced Claude Code agent built into Linear that you can run anywhere? Try Cyrus.

---

# File Locations and Line Numbers

Quick reference guide to find specific components in the Claude Agent SDK source code.

## Source Code Location

**Package**: [@anthropic-ai/claude-agent-sdk v0.1.72](https://www.npmjs.com/package/@anthropic-ai/claude-agent-sdk/v/0.1.72?activeTab=code)
**Local Installation**: `/Users/x/.npm-global/lib/node_modules/@anthropic-ai/claude-agent-sdk/`

## Key Files

### 1. agentSdkTypes.d.ts
**Full Path**: `/Users/x/.npm-global/lib/node_modules/@anthropic-ai/claude-agent-sdk/entrypoints/agentSdkTypes.d.ts`

**TypeScript Definitions**:
- Lines 304-312: `PermissionMode` type definition with all 6 modes documented

### 2. cli.js
**Full Path**: `/Users/x/.npm-global/lib/node_modules/@anthropic-ai/claude-agent-sdk/cli.js`
**Size**: ~11 MB (minified)
**Format**: Compiled/minified JavaScript

## Critical Line Numbers in cli.js

### Task Management

| Component | Line | Variable/Function | Description |
|-----------|------|-------------------|-------------|
| Gate Function | 789 | `nU()` | Controls task tool availability |
| TaskCreate Tool | - | `w89` | Create task tool object |
| TaskGet Tool | - | `T89` | Get task tool object |
| TaskUpdate Tool | - | `g89` | Update task tool object |
| TaskList Tool | - | `o89` | List tasks tool object |
| TaskCreate Schema | - | `B89` | Zod schema for TaskCreate |
| Task tools array | ~3215 | `...nU()?[w89,T89,g89,o89]:[]` | Conditional inclusion in TH1() |

### Teammate Tool

| Component | Line | Variable/Function | Description |
|-----------|------|-------------------|-------------|
| Tool Name Constant | 2137 | `sH0 = "Teammate"` | String constant for tool name |
| Tool Schema | ~2146 | `qgZ` | Complete Zod schema (orphaned) |
| Delegate Mode Filter | ~3230 | `j97` | Set of allowed tools in delegate mode |

### Permission System

| Component | Line | Variable/Function | Description |
|-----------|------|-------------------|-------------|
| Tool Filter Function | ~3230 | `Cz(A)` | Filters tools based on permission mode |
| Delegate Mode Check | ~3232 | `if(A.mode==="delegate")` | Filters to coordination tools only |
| Tool Registration | ~3215 | `TH1()` | Master function returning all available tools |

### Mailbox System

| Component | Line | Variable/Function | Description |
|-----------|------|-------------------|-------------|
| Write to Mailbox | ~1716 | `SL(A, Q, B)` | Send message to agent's inbox |
| Read Mailbox | - | `bZ1(A, Q)` | Read all messages from inbox |
| Read Unread | - | `hZ1(A, Q)` | Read only unread messages |
| Mark as Read | - | `gZ1(A, Q)` | Mark all messages as read |
| Ensure Directory | - | `_45(B)` | Create inbox directory if needed |
| Get Inbox Path | - | `FK0(A, B)` | Calculate path to inbox file |
| File Exists Check | - | `fZ1(path)` | Check if file exists |
| Write File | - | `VK0(path, content, enc)` | Write file atomically |
| Read File | - | `ez2(path, enc)` | Read file contents |
| File Lock | - | `HK0.lockSync()` | Acquire exclusive file lock |

### Message Type Constants

| Component | Line | Variable | Description |
|-----------|------|----------|-------------|
| Permission Request | - | `BC2` | "permission_request" message type |
| Permission Response | - | `ZC2` | "permission_response" approval |
| Permission Response | - | `YC2` | "permission_response" denial |
| Shutdown Request | - | `IC2` | "shutdown_request" message type |

### Documentation

| Component | Line | Description |
|-----------|------|-------------|
| ExitPlanMode Swarm Docs | 2312-2342 | Complete usage instructions for launching swarm |
| Teammate Count UI (removed) | ~2356 | Empty array where teammate count options were |

### Empty Placeholders in TH1()

| Location | Line | Content | Hypothesis |
|----------|------|---------|------------|
| Placeholder 1 | ~3216 | `...[],` | Reserved for future tool |
| Placeholder 2 | ~3217 | `...[],` | Reserved for future tool |
| Task Tools | ~3218 | `...nU()?[w89,T89,g89,o89]:[]` | Task management tools (we enabled) |
| Placeholder 3 | ~3219 | `...[],` | May have been for Teammate tool |
| LSP Tool | ~3220 | `...process.env.ENABLE_LSP_TOOL?[uN0]:[]` | Language server protocol tool |
| Placeholder 4 | ~3221 | `...[],` | Reserved for future tool |
| Placeholder 5 | ~3222 | `...[],` | Reserved for future tool |

## How to Search the Code

### Finding Specific Components

#### Using grep:
```bash
cd /Users/x/.npm-global/lib/node_modules/@anthropic-ai/claude-agent-sdk/

# Find function nU (gate function)
grep -n "function nU(){" cli.js
# Output: 789:function nU(){return!1}

# Find Teammate constant
grep -n 'sH0="Teammate"' cli.js
# Output: 2137:sH0="Teammate"

# Find schema qgZ (should be exactly 1 result)
grep -n "qgZ=" cli.js
# Output: ~2146:qgZ=u.strictObject({...})

# Find TH1 function
grep -n "function TH1(){" cli.js
# Output: ~3215:function TH1(){return[...

# Find delegate mode filter
grep -n 'mode==="delegate"' cli.js
# Output: ~3232:if(A.mode==="delegate")
```

#### Using Claude Code tools:
```javascript
// Read specific line range
Read({
  file_path: "/Users/x/.npm-global/lib/node_modules/@anthropic-ai/claude-agent-sdk/cli.js",
  offset: 789,
  limit: 1
})

// Search for pattern
Grep({
  pattern: "qgZ=",
  path: "/Users/x/.npm-global/lib/node_modules/@anthropic-ai/claude-agent-sdk/",
  output_mode: "content"
})
```

## Variable Name Glossary

The cli.js file is minified with obfuscated variable names. Here's our mapping:

### Tools
- `sH0` = "Teammate" (tool name string)
- `w89` = TaskCreate tool object
- `T89` = TaskGet tool object
- `g89` = TaskUpdate tool object
- `o89` = TaskList tool object
- `tu` = Some base tool
- `eu` = Some base tool

### Schemas
- `qgZ` = Teammate tool schema (orphaned)
- `B89` = TaskCreate schema
- `u` = Zod library (for schema validation)

### Functions
- `nU()` = Gate function for task tools
- `TH1()` = Master tool registration function
- `Cz(A)` = Tool filter function based on permission mode
- `SL(A, Q, B)` = Write to mailbox
- `bZ1(A, Q)` = Read mailbox
- `hZ1(A, Q)` = Read unread messages
- `gZ1(A, Q)` = Mark messages as read
- `_45(B)` = Ensure directory exists
- `FK0(A, B)` = Get inbox path
- `fZ1(path)` = File exists check
- `VK0(path, content, enc)` = Write file
- `ez2(path, enc)` = Read file
- `HfA(B, A)` = Some tool processing function
- `fv()` = Unknown feature flag

### Sets/Collections
- `j97` = Set of allowed tools in delegate mode

### Message Type Constants
- `BC2` = "permission_request"
- `ZC2` = "permission_response" (approve)
- `YC2` = "permission_response" (deny)
- `IC2` = "shutdown_request"

### Modules
- `F9A` = Module containing all Teammate/mailbox code

## Source Code at npmjs.com

To view the source online:

1. Go to: https://www.npmjs.com/package/@anthropic-ai/claude-agent-sdk/v/0.1.72
2. Click "Code" tab
3. Navigate to specific files:
   - `cli.js` - Main implementation (~11 MB, use browser search)
   - `entrypoints/agentSdkTypes.d.ts` - TypeScript definitions
   - `sdk.d.ts` - Public SDK types
   - `package.json` - Package metadata

## Viewing Specific Lines on npmjs.com

The npmjs.com code viewer doesn't support line number links, so you'll need to:

1. Open the file
2. Use browser's find function (Ctrl+F / Cmd+F)
3. Search for unique strings:
   - For gate function: `function nU(){`
   - For Teammate constant: `sH0="Teammate"`
   - For schema: `qgZ=u.strictObject`
   - For TH1: `function TH1(){return[`
   - For delegate filter: `mode==="delegate"`

## Backup Files Created

During our investigation, we created backup copies:

| File | Location | Purpose |
|------|----------|---------|
| cli.js.backup | `/Users/x/.npm-global/lib/node_modules/@anthropic-ai/claude-agent-sdk/cli.js.backup` | Original before our edit |
| cli.js.bak2 | `/Users/x/.npm-global/lib/node_modules/@anthropic-ai/claude-agent-sdk/cli.js.bak2` | Second backup |
| cli.js | `/Users/x/.npm-global/lib/node_modules/@anthropic-ai/claude-agent-sdk/cli.js` | Modified version (task tools enabled) |

## How to Verify the Modification

Check if task tools are enabled:

```bash
cd /Users/x/.npm-global/lib/node_modules/@anthropic-ai/claude-agent-sdk/

# Should show: function nU(){return!0}  (enabled)
grep -n "function nU(){" cli.js

# If it shows: function nU(){return!1}  (disabled)
# Then it's using the original version
```

## Navigation Tips

### For Large File Inspection

The cli.js file is 11 MB and ~80,000+ lines (estimate). Tips:

1. **Don't try to read the whole file** - It will crash most editors
2. **Use targeted grep searches** - Search for specific strings
3. **Use Claude Code's Read tool** with `offset` and `limit` parameters
4. **Use Glob tool** for file discovery, not searching cli.js content
5. **Use browser search** on npmjs.com for specific strings

### Example: Finding Message Type Implementations

```bash
# Search for all message type constants
grep -o "BC2\|ZC2\|YC2\|IC2" cli.js | sort | uniq

# Find where they're defined
grep -n "BC2=" cli.js
grep -n "ZC2=" cli.js
```

### Example: Finding All Tool Objects

```bash
# Find tool definitions (pattern: tool name followed by equals and object literal)
grep -n "name:.*schema:.*execute:" cli.js
```

## Related Documentation

- [06-what-exists.md](./06-what-exists.md) - What each component does
- [08-modifications-made.md](./08-modifications-made.md) - Exact changes we made
- [README.md](./README.md) - Overview and quick start

## Quick Reference Card

```
File: cli.js
Location: /Users/x/.npm-global/lib/node_modules/@anthropic-ai/claude-agent-sdk/cli.js

Gate Function (MODIFIED):        Line 789    function nU(){return!0}
Teammate Tool Name:               Line 2137   sH0="Teammate"
Teammate Tool Schema:             Line ~2146  qgZ=u.strictObject({...})
ExitPlanMode Docs:               Line 2312   Documentation for swarm launch
Tool Registration:                Line ~3215  function TH1(){return[...]}
Delegate Mode Filter:             Line ~3230  if(A.mode==="delegate")
Write to Mailbox:                 Line ~1716  function SL(A,Q,B){...}

Tools Available in Delegate Mode: j97 = Set([Teammate, TaskCreate, TaskGet, TaskUpdate, TaskList])

Empty Placeholders: Lines ~3216-3222 (5 empty arrays in TH1())
