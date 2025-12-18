> **[atcyrus.com](https://atcyrus.com?utm_source=agent-sdk)** | **[GitHub: ceedaragents/cyrus](https://github.com/ceedaragents/cyrus)**
>
> Want access to an advanced Claude Code agent built into Linear that you can run anywhere? Try Cyrus.

---

# Source Code Reference

The complete source code analyzed in this investigation is available at multiple locations.

## Online Source

**Primary Source**: [npmjs.com Package Page](https://www.npmjs.com/package/@anthropic-ai/claude-agent-sdk/v/0.1.72?activeTab=code)

### Files of Interest

1. **cli.js** (11 MB, minified)
   - Main implementation file
   - Contains all Teammate/Swarm code
   - [View on npmjs.com](https://www.npmjs.com/package/@anthropic-ai/claude-agent-sdk/v/0.1.72?activeTab=code)
   - Navigate to: `cli.js` in file browser

2. **entrypoints/agentSdkTypes.d.ts**
   - TypeScript type definitions
   - Contains PermissionMode definitions
   - [View on npmjs.com](https://www.npmjs.com/package/@anthropic-ai/claude-agent-sdk/v/0.1.72?activeTab=code)
   - Navigate to: `entrypoints/agentSdkTypes.d.ts`

3. **package.json**
   - Package metadata
   - Version: 0.1.72
   - [View on npmjs.com](https://www.npmjs.com/package/@anthropic-ai/claude-agent-sdk/v/0.1.72?activeTab=code)

## Local Source Files

### Original (Unmodified)
**Location**: `/Users/x/.npm-global/lib/node_modules/@anthropic-ai/claude-agent-sdk/cli.js.backup`
**Size**: ~11 MB
**Status**: Original SDK as published on npmjs.com
**Line 789**: `function nU(){return!1}` (task tools disabled)

### Modified (Task Tools Enabled)
**Location**: `/Users/x/.npm-global/lib/node_modules/@anthropic-ai/claude-agent-sdk/cli.js`
**Size**: ~11 MB
**Status**: Modified to enable task tools
**Line 789**: `function nU(){return!0}` (task tools enabled)
**Change**: Single character change: `!1` → `!0`

### Secondary Backup
**Location**: `/Users/x/.npm-global/lib/node_modules/@anthropic-ai/claude-agent-sdk/cli.js.bak2`
**Size**: ~11 MB
**Status**: Copy of modified version
**Purpose**: Backup of working modified version

## Why Source Is Not Included in This Directory

The cli.js file is approximately **11 MB** of minified JavaScript:
- Too large to practically include in documentation folder
- Would make the folder unwieldy
- Available online at npmjs.com
- Available locally on system
- Git would struggle with diffs on 11MB minified file

Instead, we provide:
- ✅ Direct links to source on npmjs.com
- ✅ Exact line numbers for all findings
- ✅ Extracted relevant code snippets in documentation
- ✅ File paths to local copies
- ✅ Instructions for accessing source

## Accessing the Source Code

### Option 1: View Online
1. Visit: https://www.npmjs.com/package/@anthropic-ai/claude-agent-sdk/v/0.1.72
2. Click "Code" tab
3. Browse to `cli.js` or `entrypoints/agentSdkTypes.d.ts`
4. Use browser search (Ctrl+F / Cmd+F) to find specific code

**Pros**: No installation needed, always available
**Cons**: No line numbers, hard to navigate large file

### Option 2: View Locally
```bash
# Navigate to SDK directory
cd /Users/x/.npm-global/lib/node_modules/@anthropic-ai/claude-agent-sdk/

# View with less (supports search)
less cli.js
# Press '/' to search, 'n' for next match, 'q' to quit

# View specific line range
sed -n '789,789p' cli.js
# Output: function nU(){return!0}  (or !1 if unmodified)

# Search for specific code
grep -n "qgZ=" cli.js
# Find Teammate schema definition
```

**Pros**: Fast, supports line numbers, full file access
**Cons**: Requires SDK installed locally

### Option 3: Install Fresh Copy
```bash
# Create temp directory
mkdir ~/tmp-sdk-source
cd ~/tmp-sdk-source

# Install package
npm install @anthropic-ai/claude-agent-sdk@0.1.72

# Source will be at:
# ~/tmp-sdk-source/node_modules/@anthropic-ai/claude-agent-sdk/cli.js
```

**Pros**: Clean, unmodified source
**Cons**: Separate from global installation

### Option 4: Use Claude Code
```javascript
// Read specific lines
Read({
  file_path: "/Users/x/.npm-global/lib/node_modules/@anthropic-ai/claude-agent-sdk/cli.js",
  offset: 789,
  limit: 1
})

// Search for patterns
Grep({
  pattern: "function nU\\(\\)",
  path: "/Users/x/.npm-global/lib/node_modules/@anthropic-ai/claude-agent-sdk/",
  output_mode: "content"
})
```

**Pros**: Can extract and analyze code programmatically
**Cons**: Limited to portions at a time

## Key Code Snippets

Rather than including the full 11MB file, here are the critical code sections:

### 1. Gate Function (Line 789)
```javascript
// Original:
function nU(){return!1}

// Modified:
function nU(){return!0}
```

### 2. Teammate Tool Name (Line 2137)
```javascript
sH0="Teammate"
```

### 3. Teammate Schema (Line ~2146)
```javascript
qgZ=u.strictObject({
  operation:u.enum([
    "spawn","spawnTeam","cleanup","read","write","broadcast",
    "assignTask","claimTask","requestShutdown","approveShutdown",
    "rejectShutdown","approvePlan","rejectPlan"
  ]).describe("Operation: spawn a teammate, spawnTeam to create a team, cleanup team resources, read mailbox, write to mailbox, broadcast to team, assignTask, claimTask, requestShutdown, approveShutdown, rejectShutdown for shutdown coordination, approvePlan/rejectPlan for plan approval workflow"),
  name:u.string().optional().describe("Name for the teammate (for spawn operation)"),
  prompt:u.string().optional().describe("Initial prompt/task for the teammate (for spawn operation)"),
  cwd:u.string().optional().describe("Working directory for the teammate (defaults to current directory)"),
  use_worktree:u.boolean().optional().describe("Whether to use git worktree for isolation (for spawn operation)"),
  use_splitpane:u.boolean().optional().describe("Whether to use tmux split pane instead of new window (for spawn operation)"),
  plan_mode_required:u.boolean().optional().describe("Whether teammate must start in plan mode and get approval before executing (for spawn operation)"),
  team_name:u.string().optional().describe("Name of the team (for spawnTeam operation)"),
  description:u.string().optional().describe("Description of the team's purpose (for spawnTeam operation)"),
  recipient:u.string().optional().describe("Name of the teammate to send message to (for write operation)"),
  message:u.string().optional().describe("Message content to send"),
  message_type:u.enum(["idle","permission_request","permission_response","shutdown_request","plan_approval_request","plan_approval_response","sandbox_permission_request"]).optional().describe("Type of message being sent"),
  task_id:u.string().optional().describe("ID of the task to assign or claim"),
  force:u.boolean().optional().describe("Force shutdown even if teammates object (for requestShutdown)"),
  reason:u.string().optional().describe("Reason for shutdown/rejection")
})
```

### 4. Tool Registration (Line ~3215)
```javascript
function TH1(){
  return[
    Fo,qH1,M9,kP,Cm,uL,D3,Fz,yV,tk,FD,fX,NH1,UH1,dX1,lr,ir,YvA,
    ...[], // empty placeholder 1
    ...[], // empty placeholder 2
    ...nU()?[w89,T89,g89,o89]:[], // Task tools
    ...[], // empty placeholder 3
    ...process.env.ENABLE_LSP_TOOL?[uN0]:[], // LSP tool
    ...[], // empty placeholder 4
    ...[], // empty placeholder 5
    tu,eu,
    ...fv()?[K89]:[]
  ]
}
```

### 5. Delegate Mode Filter (Line ~3230)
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

// Where j97 is:
j97=new Set([sH0,MH1,RH1,jH1,_H1])
// = Set(["Teammate","TaskCreate","TaskGet","TaskList","TaskUpdate"])
```

### 6. Mailbox Write (Line ~1716)
```javascript
function SL(A,Q,B){
  _45(B);  // Ensure inbox directory exists
  let G=FK0(A,B),Z=`${G}.lock`;
  if(!fZ1(G))VK0(G,"[]","utf-8");
  let Y;
  try{
    Y=HK0.lockSync(G,{lockfilePath:Z});
    let J=bZ1(A,B),X={...Q,read:!1};
    J.push(X);
    VK0(G,JSON.stringify(J,null,2),"utf-8");
  }finally{
    if(Y)Y()
  }
}
```

## TypeScript Definitions

Full TypeScript definitions are much smaller and included here:

### agentSdkTypes.d.ts (Lines 304-312)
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
export type PermissionMode =
  'default' |
  'acceptEdits' |
  'bypassPermissions' |
  'plan' |
  'delegate' |
  'dontAsk';
```

## Verifying Source Authenticity

To confirm you're looking at the correct version:

### Check Package Version
```bash
cd /Users/x/.npm-global/lib/node_modules/@anthropic-ai/claude-agent-sdk/
cat package.json | grep version
# Should output: "version": "0.1.72"
```

### Check File Size
```bash
ls -lh cli.js
# Should output: ~11M
```

### Check Specific Markers
```bash
# Should find exactly 1 occurrence of schema definition
grep -c "qgZ=u.strictObject" cli.js
# Output: 1

# Should find gate function
grep -c "function nU(){" cli.js
# Output: 1

# Should find Teammate constant
grep -c 'sH0="Teammate"' cli.js
# Output: 1
```

## License

The source code is licensed under Anthropic's terms. See:
- [Package README](https://www.npmjs.com/package/@anthropic-ai/claude-agent-sdk/v/0.1.72)
- License: "SEE LICENSE IN README.md"

This analysis and documentation is for educational and research purposes.

## Related Documentation

- [07-file-locations.md](./07-file-locations.md) - Exact line numbers and search patterns
- [08-modifications-made.md](./08-modifications-made.md) - What we changed and why
- [README.md](./README.md) - Overview and navigation guide
