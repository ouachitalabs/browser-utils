# Comparison: browser-utils vs Playwright MCP Server

## Executive Summary

This document provides a detailed comparison between our proposed `browser-utils` CLI and the Microsoft Playwright MCP server, highlighting the fundamental architectural differences and their implications.

---

## Architectural Comparison

### Playwright MCP Server

```
┌─────────────┐
│   AI Agent  │
└──────┬──────┘
       │ MCP Protocol
       ▼
┌─────────────────────┐
│ Playwright MCP      │
│ Server Process      │
└──────┬──────────────┘
       │ Playwright API
       ▼
┌─────────────────────┐
│ Browser Instance    │
│ (New, Clean)        │
│ - No cookies        │
│ - No sessions       │
│ - No extensions     │
└─────────────────────┘
```

### browser-utils CLI

```
┌─────────────┐
│   AI Agent  │
└──────┬──────┘
       │ Shell command
       ▼
┌─────────────────────┐
│ browser-utils CLI   │
│ (Direct invocation) │
└──────┬──────────────┘
       │ CDP/Remote Protocol
       ▼
┌─────────────────────┐
│ User's Browser      │
│ (Existing, Running) │
│ ✓ Cookies present   │
│ ✓ Sessions active   │
│ ✓ Extensions loaded │
└─────────────────────┘
```

---

## Feature Comparison Matrix

| Feature | Playwright MCP | browser-utils CLI |
|---------|----------------|-------------------|
| **Session Management** |
| Access existing cookies | ❌ No | ✅ Yes |
| Access existing sessions | ❌ No | ✅ Yes |
| Browser extensions | ❌ No | ✅ Yes |
| User's browsing context | ❌ No | ✅ Yes |
| **Architecture** |
| Long-running process | ✅ MCP server | ❌ Per-command invocation |
| Protocol overhead | MCP layer | Direct shell |
| Setup complexity | Install + config | Single binary |
| **Discoverability** |
| `--help` flag | ❌ N/A (MCP tools) | ✅ Full help text |
| Self-documenting | Partial (via MCP) | ✅ Complete |
| Agent context | Query server | Read stdout |
| **Browser Support** |
| Chrome | ✅ Via Playwright | ✅ Via CDP |
| Firefox | ✅ Via Playwright | ✅ Via Remote Protocol |
| Safari | ✅ Via Playwright | ⚠️ Limited |
| Edge | ✅ Via Playwright | ✅ Via CDP |
| **Capabilities** |
| Click elements | ✅ Dedicated API | ✅ Via JS eval |
| Fill forms | ✅ Dedicated API | ✅ Via JS eval |
| Screenshots | ✅ Dedicated API | ✅ Dedicated command |
| Tab management | ✅ Dedicated API | ✅ Dedicated command |
| Execute JavaScript | ✅ Dedicated API | ✅ Dedicated command |
| Wait for elements | ✅ Built-in | ⚠️ Manual in JS |
| Network interception | ✅ Built-in | ⚠️ Possible but complex |
| **Ease of Use** |
| Setup difficulty | Medium (MCP config) | Low (single binary) |
| Agent integration | MCP client required | Standard CLI |
| Learning curve | MCP + Playwright | Standard CLI args |
| **Performance** |
| Startup latency | Low (server running) | ~50-100ms per command |
| Command latency | ~10-50ms | ~50-100ms |
| Connection reuse | ✅ Yes | ❌ No (v1) |
| **Flexibility** |
| Scriptable | Via MCP | ✅ Standard shell |
| Composable | Limited | ✅ Pipes, xargs, etc. |
| Automation | MCP workflow | Shell scripts |

---

## Use Case Suitability

### When to Use Playwright MCP Server

1. **New Session Required**
   - Testing from clean state
   - Need predictable, reproducible environment
   - Don't want to affect user's browsing

2. **Complex Automation**
   - Need built-in wait strategies
   - Network interception required
   - Want high-level API (fill form, click button)

3. **MCP Ecosystem**
   - Already using MCP for other tools
   - Want unified tool interface
   - Need MCP-specific features

4. **Testing/QA**
   - Automated testing
   - CI/CD integration
   - Need fresh browser state each run

### When to Use browser-utils CLI

1. **Access Existing Sessions**
   - Work with authenticated user sessions
   - Need existing cookies/localStorage
   - Want to use browser extensions
   - Interact with user's actual browsing

2. **Agent Iteration**
   - Agent needs quick, discoverable tools
   - `--help` context is important
   - Standard CLI patterns preferred

3. **Scripting/Automation**
   - Shell script integration
   - Cron jobs
   - Standard Unix pipeline usage

4. **Simplicity**
   - Don't want separate server process
   - Single binary deployment
   - Minimal setup

---

## Detailed Problem Analysis: Playwright MCP

### Problem 1: Session Isolation

**Scenario**: User asks agent to "check my Gmail inbox"

**Playwright MCP Flow**:
```
1. Agent calls MCP "navigate" tool → https://gmail.com
2. New browser opens
3. Gmail shows login page (no cookies!)
4. Agent stuck: can't access existing session
5. Would need to:
   - Export cookies from user's browser
   - Import to Playwright browser
   - Complex, manual, error-prone
```

**browser-utils Flow**:
```
1. Agent calls: browser-utils tabs list
2. Finds tab: "Inbox - Gmail"
3. Agent calls: browser-utils tabs focus <gmail-tab-id>
4. Agent calls: browser-utils eval "document.querySelector('.inbox').innerText"
5. Success: has access to authenticated session
```

### Problem 2: MCP Complexity

**Playwright MCP Setup**:
```json
// MCP server config
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp-server"],
      "env": {...}
    }
  }
}
```

Then in agent workflow:
```
1. Agent queries MCP server for available tools
2. Parses tool schemas
3. Constructs MCP protocol messages
4. Sends to MCP server
5. MCP server translates to Playwright
6. Playwright controls browser
7. Response bubbles back up
```

**browser-utils Setup**:
```bash
# Installation
brew install browser-utils  # or download binary

# Usage (agent already knows via --help)
browser-utils tabs list
browser-utils eval "..."
```

### Problem 3: Context Discovery

**How does agent discover capabilities?**

**Playwright MCP**:
```
Agent → MCP Server: "List tools"
MCP Server → Agent: [{name: "navigate", params: {...}}, ...]
Agent: Parses schemas, builds mental model
```

**browser-utils**:
```
Agent runs: browser-utils --help
Stdout contains: Complete documentation
Agent: Parses help text, has full context
```

**Advantages of CLI approach**:
- Standard convention
- Immediate, no server query needed
- Works offline
- Familiar to all agents

### Problem 4: Cookie Management

**Real-world scenario**: "Book a flight on United.com using my existing account"

**Playwright MCP**:
```
Problem: User's United.com login cookies not available
Workarounds:
1. Manual cookie export/import (complex)
2. Agent logs in via form (needs credentials)
3. Use user's browser (not possible with Playwright MCP)

Result: Significant friction
```

**browser-utils**:
```
Solution: Attach to user's browser
1. browser-utils tabs list
2. Find or navigate to united.com
3. Cookies already present
4. Agent proceeds with booking

Result: Seamless experience
```

---

## Technical Deep Dive: Why the Difference Matters

### Memory and State

**Playwright MCP**:
- Each browser instance: ~100-200MB RAM
- Clean state every time
- Need to rebuild context

**browser-utils**:
- No additional browser process
- User's browser already running
- Leverages existing state

### Performance

**Playwright MCP**:
```
1. Agent calls MCP tool (10ms)
2. MCP server parses request (5ms)
3. Playwright API call (10ms)
4. Browser action (50-500ms)
5. Response bubbling back (10ms)
Total: ~85-535ms
```

**browser-utils**:
```
1. Shell exec overhead (20ms)
2. Connection to browser (30ms)
3. Browser action (50-500ms)
4. Response (5ms)
Total: ~105-555ms
```

Similar performance, but browser-utils:
- No persistent server process
- Lower memory footprint
- Simpler architecture

### Agent Integration

**Playwright MCP** (in agent's mind):
```
Tools available: navigate, click, fill, screenshot, ...
To use: Construct MCP message with tool name and params
```

**browser-utils** (in agent's mind):
```
Tools available: tabs, eval, screenshot
To use: Shell command with args
```

Both work, but CLI is:
- More universal (all agents know shell)
- Self-documenting (--help)
- Composable (pipes, xargs)

---

## Migration Path

### From Playwright MCP to browser-utils

**Simple mappings**:

```javascript
// Playwright MCP
playwright.navigate("https://example.com")
// browser-utils
browser-utils eval "location.href = 'https://example.com'"

// Playwright MCP
playwright.click("button#submit")
// browser-utils
browser-utils eval "document.querySelector('button#submit').click()"

// Playwright MCP
playwright.screenshot()
// browser-utils
browser-utils screenshot ./page.png

// Playwright MCP
playwright.fill("input#email", "user@example.com")
// browser-utils
browser-utils eval "document.querySelector('input#email').value = 'user@example.com'"
```

**Complex operations** (waiting, assertions):

```javascript
// Playwright MCP has built-in waiting
playwright.waitForSelector(".loaded")

// browser-utils requires manual implementation
browser-utils eval "
  new Promise(resolve => {
    const check = () => {
      if (document.querySelector('.loaded')) resolve();
      else setTimeout(check, 100);
    };
    check();
  })
"
```

---

## Hybrid Approach

**Could use both?** Yes, for different purposes:

```
┌─────────────────────────────────────┐
│         AI Agent                    │
└──────┬──────────────────────────────┘
       │
       ├──→ browser-utils (existing sessions)
       │    - User's authenticated browser
       │    - Access to cookies/state
       │
       └──→ Playwright MCP (testing)
            - Clean, reproducible tests
            - Network interception
```

**Example workflow**:
```
1. Use browser-utils to check user's email (needs auth)
2. Extract data
3. Use Playwright MCP to test website response (clean state)
```

---

## Limitations of browser-utils

### What browser-utils **doesn't** do well:

1. **High-level abstractions**
   - No built-in `waitForSelector`
   - No auto-retry
   - No smart waiting strategies
   → Must implement in JavaScript

2. **Network interception**
   - CDP supports it, but complex
   - Not exposed in simple CLI
   → Use Playwright for this

3. **Clean state testing**
   - Can't easily get fresh browser
   - User's state always present
   → Use Playwright for clean tests

4. **Cross-browser consistency**
   - Different browsers, different quirks
   - CDP vs Firefox protocol vs WebDriver
   → Playwright abstracts this better

5. **Connection persistence**
   - Each command = new connection (v1)
   - Higher latency for many commands
   → Could add daemon mode later

### What browser-utils **does** do well:

1. **Access existing sessions** ✅
2. **Simple, discoverable interface** ✅
3. **Low overhead** ✅
4. **Standard CLI patterns** ✅
5. **Direct browser control** ✅

---

## Recommendations

### For Most Agent Use Cases
**Prefer browser-utils** when:
- User has authenticated sessions needed
- Task involves existing browsing context
- Simplicity and discoverability matter
- Shell integration desired

### For Testing/Automation
**Prefer Playwright MCP** when:
- Need clean, reproducible state
- Complex waiting/assertions required
- Network interception needed
- Already invested in MCP ecosystem

### For Advanced Users
**Use both**:
- browser-utils for day-to-day agent tasks
- Playwright MCP for testing workflows
- Leverage strengths of each

---

## Conclusion

The fundamental difference is **philosophical**:

**Playwright MCP**: "Create a controlled environment for automation"
- Pro: Predictable, feature-rich
- Con: Isolated from user's real browsing

**browser-utils**: "Attach to and control the user's actual browser"
- Pro: Access to real sessions, simple architecture
- Con: Less abstraction, user's state can vary

For agentic workflows where **accessing existing user sessions** is critical, browser-utils is the superior choice. For testing and automation where **clean state** is critical, Playwright MCP excels.

Our thesis: **The agentic use case demands access to existing sessions**, making browser-utils the better fit for general-purpose AI agents.
