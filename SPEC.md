# Browser Automation CLI - Technical Specification

## Executive Summary

A command-line interface for browser automation that **attaches to running browser instances** rather than spawning new ones. This enables AI agents and automation scripts to leverage existing authenticated sessions, cookies, and user context without the overhead of MCP servers or test browser instances.

## Problem Statement

### Issues with Playwright MCP Server

The Microsoft Playwright MCP server, while functional, has fundamental limitations:

1. **Session Isolation**: Creates new browser instances with clean profiles, losing access to:
   - User cookies and authentication tokens
   - LocalStorage/SessionStorage state
   - Existing tabs and browsing context
   - Browser extensions and configurations

2. **Architecture Overhead**:
   - Requires MCP server process to be running
   - Agent must communicate through MCP protocol layer
   - Additional latency and complexity
   - Context not readily available via `--help`

3. **Workflow Friction**:
   - Users must manually transfer cookies/auth from real browser to test browser
   - Cannot interact with user's actual browsing session
   - Duplication of state and context

4. **Discoverability**:
   - MCP tools aren't self-documenting via standard CLI conventions
   - Agent must query MCP server for available tools
   - No standard `--help` for immediate context

### Core Insight

**Users already have authenticated browser sessions running.** The tool should attach to these sessions, not create new ones. This is the fundamental differentiator.

## Solution Overview

A standalone CLI tool that:
- Connects to running browsers via their remote debugging protocols
- Provides minimal, composable commands
- Self-documents via `--help`
- Works across Chrome, Firefox, Edge, Safari
- Requires zero configuration for common use cases

## Design Philosophy

### Minimalism

Provide the **smallest set of primitives** that enable all required capabilities. Prefer:
- JavaScript execution over specialized commands
- Composable primitives over feature-rich APIs
- Standard output over custom protocols

### Capabilities vs Commands

**Required Capabilities:**
- List tabs
- Focus tab
- Screenshot page
- Scroll
- Click elements
- Run JavaScript
- Navigate back

**Minimal Command Set (3 commands):**
1. `tabs` - List and focus tabs
2. `eval` - Execute JavaScript in active tab
3. `screenshot` - Capture visual state

**Why this is sufficient:**
- Scroll → `eval "window.scrollBy(0, 500)"`
- Click → `eval "document.querySelector('#button').click()"`
- Back → `eval "history.back()"`
- Any DOM interaction → `eval`

## Architecture

See @ARCHITECTURE.md for detailed technical approach.

Key points:
- Chrome/Edge: Chrome DevTools Protocol (CDP)
- Firefox: Firefox Remote Protocol / WebDriver BiDi
- Safari: WebKit Remote Inspector Protocol
- Connection discovery: platform-specific process inspection

## CLI Interface

See @CLI_INTERFACE.md for complete command reference.

```bash
# Quick examples
browser-utils tabs list
browser-utils tabs focus 2
browser-utils eval "document.querySelector('button').click()"
browser-utils screenshot ./page.png
browser-utils --help  # Complete context for agents
```

## Target Browsers

1. **Chrome** (primary target)
2. **Edge** (Chromium-based, same as Chrome)
3. **Firefox** (secondary target)
4. **Safari** (tertiary target, macOS only)

## Success Criteria

1. Agent can discover all functionality via `--help`
2. Attaches to running browser without user intervention
3. Access to existing cookies/sessions
4. All required capabilities achievable
5. Single binary, zero dependencies (or minimal runtime requirements)
6. Cross-platform (Linux, macOS, Windows)

## Non-Goals

- Creating new browser instances (use Playwright for that)
- Managing browser lifecycle
- Built-in waiting/polling (do it in JavaScript)
- Browser installation or updates
- Extension management

## Implementation Phases

**Phase 1: Chrome/CDP Support**
- Connect to Chrome via CDP
- Implement all three core commands
- Basic error handling

**Phase 2: Multi-Tab Support**
- Tab listing and switching
- Target management

**Phase 3: Multi-Browser Support**
- Firefox support
- Edge support
- Safari support (macOS)

**Phase 4: Polish**
- Better error messages
- Connection auto-discovery
- Performance optimization

## Open Questions

1. **Browser Discovery**: How do we auto-detect running browser instances?
   - Check common debugging ports (9222 for Chrome)
   - Parse browser process command-line args
   - Platform-specific process inspection

2. **Multiple Browser Instances**: If user has 3 Chrome windows open, which to attach?
   - Default to first found
   - `--port` flag for explicit selection
   - `--browser` flag to filter by browser type

3. **Permission Requirements**: Do we need special permissions?
   - Chrome: requires `--remote-debugging-port` flag
   - Can we inject this into running browsers? (LD_PRELOAD, accessibility APIs)
   - Or document how users should launch browsers?

4. **Security**: How do we handle remote debugging security?
   - Local connections only by default
   - Document security implications
   - Optional authentication token support

## Related Documents

- @ARCHITECTURE.md - Technical implementation details
- @CLI_INTERFACE.md - Complete CLI command reference
- @BROWSER_PROTOCOLS.md - Browser-specific protocol documentation
- @DISCOVERY.md - Browser instance discovery mechanisms
- @SECURITY.md - Security considerations and mitigations

## References

- [Chrome DevTools Protocol](https://chromedevtools.github.io/devtools-protocol/)
- [Firefox Remote Protocol](https://firefox-source-docs.mozilla.org/remote/)
- [WebDriver BiDi](https://w3c.github.io/webdriver-bidi/)
- [WebKit Remote Inspector](https://webkit.org/web-inspector/enabling-web-inspector/)
