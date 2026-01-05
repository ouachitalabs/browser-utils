# Architecture

## Overview

This document details the technical approach for connecting to and controlling running browser instances across different browsers.

## Core Principle: Remote Debugging Protocols

All modern browsers provide remote debugging interfaces that allow external tools to:
- Inspect and manipulate the DOM
- Execute JavaScript in page context
- Capture screenshots
- Navigate and control tabs
- Monitor console output

The challenge is that these protocols differ by browser and require specific connection mechanisms.

## Browser-Specific Protocols

### Chrome / Chromium / Edge

**Protocol**: Chrome DevTools Protocol (CDP)
**Connection**: WebSocket over HTTP

#### How Chrome CDP Works

1. Browser must be launched with `--remote-debugging-port=<port>` flag
2. Browser exposes HTTP endpoint at `http://localhost:<port>`
3. GET `http://localhost:<port>/json` returns list of inspectable targets
4. Each target has a `webSocketDebuggerUrl`
5. Connect via WebSocket to control the target

#### Example Target List Response

```json
[
  {
    "description": "",
    "devtoolsFrontendUrl": "/devtools/inspector.html?ws=localhost:9222/devtools/page/...",
    "id": "E4B3B...",
    "title": "Example Page",
    "type": "page",
    "url": "https://example.com",
    "webSocketDebuggerUrl": "ws://localhost:9222/devtools/page/E4B3B..."
  }
]
```

#### Key CDP Commands (relevant to our use case)

```javascript
// List targets
GET http://localhost:9222/json

// Screenshot
{ "method": "Page.captureScreenshot", "params": {} }

// Execute JavaScript
{ "method": "Runtime.evaluate", "params": { "expression": "document.title" } }

// Navigate to tab
{ "method": "Target.activateTarget", "params": { "targetId": "..." } }

// Get all targets
{ "method": "Target.getTargets", "params": {} }
```

#### Discovery Mechanism

**Option 1: Default Port Scanning**
- Try common ports: 9222, 9223, 9224, etc.
- Check if `/json` endpoint responds

**Option 2: Process Inspection**
```bash
# Linux/macOS
ps aux | grep -- --remote-debugging-port | extract port number

# Windows
wmic process where "name='chrome.exe'" get commandline | findstr remote-debugging-port
```

**Option 3: Check Known Profile Locations**
Chrome writes debugging port to:
- Linux: `~/.config/google-chrome/DevToolsActivePort`
- macOS: `~/Library/Application Support/Google/Chrome/DevToolsActivePort`
- Windows: `%LOCALAPPDATA%\Google\Chrome\User Data\DevToolsActivePort`

File format:
```
9222
/devtools/browser/...
```

#### The Bootstrap Problem

**Problem**: User's existing Chrome instance likely wasn't launched with `--remote-debugging-port`.

**Solutions**:

1. **Documentation Approach** (simplest)
   - Document how to launch Chrome with debugging enabled
   - Provide helper scripts for common platforms
   ```bash
   # macOS
   /Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --remote-debugging-port=9222

   # Linux
   google-chrome --remote-debugging-port=9222

   # Windows
   "C:\Program Files\Google\Chrome\Application\chrome.exe" --remote-debugging-port=9222
   ```

2. **Browser Extension Approach**
   - Create minimal extension that enables CDP access
   - Extension uses `chrome.debugger` API
   - More complex, requires user to install extension

3. **Native Messaging Approach**
   - Extension + native host
   - Extension receives commands, forwards to native host
   - Native host uses `chrome.debugger` API via extension
   - Most complex but most seamless

4. **Relaunch Approach**
   - Detect running Chrome without debugging enabled
   - Offer to close and relaunch with debugging
   - Save/restore session state
   - Disruptive to user

**Recommendation**: Start with **Documentation Approach** (solution 1). Users launching browser with debugging flag is acceptable for v1. Explore browser extension for v2.

### Firefox

**Protocol**: Firefox Remote Protocol / WebDriver BiDi
**Connection**: WebSocket over HTTP (similar to Chrome)

#### How Firefox Remote Debugging Works

1. Firefox must be launched with `-start-debugger-server <port>` or `--remote-debugging-port=<port>`
2. Firefox exposes HTTP endpoint at `http://localhost:<port>`
3. Similar target listing mechanism as Chrome

#### Discovery

Similar to Chrome:
- Check common ports (6000, 9222)
- Process inspection
- Check profile directory

#### Key Differences from Chrome

- Protocol messages differ (different methods/params)
- May need Firefox-specific adapter layer
- BiDi protocol is more standardized (W3C spec)

### Safari (macOS only)

**Protocol**: WebKit Remote Inspector Protocol
**Connection**: WebSocket

#### How Safari Remote Debugging Works

1. Enable "Show Develop menu in menu bar" in Safari Preferences
2. Enable "Allow Remote Automation" in Develop menu
3. Safari exposes inspection interface

#### Discovery

- Check Safari's remote inspector port (usually auto-assigned)
- May require accessibility permissions
- More restrictive than Chrome/Firefox

### Edge

**Protocol**: Chrome DevTools Protocol (Chromium-based)
**Connection**: Same as Chrome

Edge is Chromium-based, so uses identical CDP protocol. Only differences:
- Different executable name
- Different profile directory location
- Otherwise identical to Chrome implementation

## Proposed Architecture

### Layer 1: Protocol Abstraction

```
┌─────────────────────────────────────┐
│         CLI Interface               │
│  (tabs, eval, screenshot)           │
└─────────────────────────────────────┘
              │
              ▼
┌─────────────────────────────────────┐
│    Browser Controller (trait/iface) │
│  - list_tabs()                      │
│  - focus_tab(id)                    │
│  - eval(code)                       │
│  - screenshot(path)                 │
└─────────────────────────────────────┘
              │
      ┌───────┴───────┬────────┐
      ▼               ▼        ▼
┌──────────┐   ┌──────────┐   ┌──────────┐
│ ChromeCDP│   │ Firefox  │   │ Safari   │
│Controller│   │Controller│   │Controller│
└──────────┘   └──────────┘   └──────────┘
```

### Layer 2: Connection Management

```rust
// Pseudocode (language TBD)
trait BrowserConnection {
    fn connect(config: ConnectionConfig) -> Result<Self>;
    fn send_command(method: &str, params: Value) -> Result<Value>;
    fn list_targets() -> Result<Vec<Target>>;
}

struct CDPConnection {
    ws: WebSocket,
    url: String,
    port: u16,
}

impl BrowserConnection for CDPConnection { ... }
```

### Layer 3: Discovery

```rust
trait BrowserDiscovery {
    fn find_running_browsers() -> Vec<BrowserInstance>;
}

struct BrowserInstance {
    browser_type: BrowserType,
    port: u16,
    pid: ProcessId,
    profile_path: PathBuf,
}

enum BrowserType {
    Chrome,
    Firefox,
    Edge,
    Safari,
}
```

## Technology Stack Options

### Option 1: Rust
**Pros**:
- Single binary
- Fast execution
- Good WebSocket libraries
- Cross-platform
- Strong typing

**Cons**:
- Longer compile times
- Steeper learning curve

**Key Libraries**:
- `tokio-tungstenite` for WebSocket
- `reqwest` for HTTP
- `clap` for CLI
- `serde` for JSON

### Option 2: Go
**Pros**:
- Single binary
- Fast compilation
- Good concurrency
- Cross-platform
- Simpler than Rust

**Cons**:
- Larger binaries than Rust

**Key Libraries**:
- `gorilla/websocket` or `nhooyr.io/websocket`
- Standard `net/http`
- `cobra` for CLI

### Option 3: Node.js/Bun
**Pros**:
- Excellent Chrome DevTools Protocol libraries
- Fast development
- Good ecosystem

**Cons**:
- Requires runtime
- Not a single binary (without pkg/nexe)
- Slower startup

**Key Libraries**:
- `puppeteer-core` (can use just the protocol part)
- `chrome-remote-interface`

### Recommendation

**Primary**: Rust or Go
- For production tool, single binary is valuable
- Performance matters for agent iteration speed
- Rust if we want maximum performance
- Go if we want faster development

**Prototype**: Node.js
- Quickest to validate approach
- Leverage existing CDP libraries
- Can rewrite in Rust/Go later

## Data Flow

### Example: Screenshot Command

```
1. User runs: browser-utils screenshot ./page.png

2. CLI parses args
   ├─ command: screenshot
   └─ path: ./page.png

3. Browser Discovery
   ├─ Check DevToolsActivePort file
   ├─ Found port: 9222
   └─ Browser type: Chrome (CDP)

4. Create CDP Connection
   ├─ GET http://localhost:9222/json
   ├─ Parse target list
   └─ Find active tab (last activated)

5. Connect WebSocket
   └─ ws://localhost:9222/devtools/page/{targetId}

6. Send CDP Command
   {
     "id": 1,
     "method": "Page.captureScreenshot",
     "params": { "format": "png" }
   }

7. Receive Response
   {
     "id": 1,
     "result": {
       "data": "base64-encoded-image..."
     }
   }

8. Write to File
   ├─ Decode base64
   └─ Write to ./page.png

9. Output Result
   └─ Screenshot saved to ./page.png
```

## Error Handling

### Common Failure Modes

1. **No browser running**
   - Error: "No browser found with remote debugging enabled"
   - Hint: Show launch command for user's platform

2. **Multiple browsers running**
   - Behavior: Default to first found
   - Flag: `--port 9222` to specify

3. **Connection refused**
   - Error: "Could not connect to browser on port 9222"
   - Hint: Check if browser still running

4. **Tab not found**
   - Error: "Tab ID 'xyz' not found"
   - Hint: Run `browser-utils tabs list` to see available tabs

5. **JavaScript execution error**
   - Return error message from browser
   - Include stack trace if available

## Performance Considerations

### Startup Time
- Target: <100ms for simple commands
- Discovery should be cached (with TTL)
- WebSocket connection can be reused (daemon mode?)

### Connection Reuse
Optional enhancement: daemon mode
- Long-running process maintains connection
- CLI commands are RPC calls to daemon
- Faster repeated commands
- More complex architecture

Initial version: connect per command (simpler)

## Security Considerations

See @SECURITY.md for full details.

Key points:
- Only bind to localhost by default
- Warn about remote debugging security implications
- Document firewall rules
- Consider authentication tokens for sensitive environments

## Platform-Specific Concerns

### Linux
- Chrome/Chromium widely available
- Firefox available
- Standard paths well-documented

### macOS
- Chrome, Firefox, Safari all available
- Safari requires special handling
- May need accessibility permissions
- Code signing may be required for distribution

### Windows
- Chrome, Edge, Firefox available
- Different path conventions
- May require UAC elevation for process inspection
- Use Windows-specific APIs for process listing

## Future Enhancements

1. **Daemon Mode**: Keep connection alive for faster repeated commands
2. **Browser Profile Selection**: `--profile "Profile 1"`
3. **Remote Connections**: `--host remote-machine --port 9222`
4. **Tab Filtering**: `--tab-url "github.com"`
5. **Console Streaming**: `browser-utils console --follow`
6. **Network Monitoring**: `browser-utils network`
7. **Multiple Command Batching**: `browser-utils batch < commands.txt`

## Testing Strategy

1. **Unit Tests**: Protocol message formatting, parsing
2. **Integration Tests**: Actual browser connections (require browser installed)
3. **E2E Tests**: Full command execution
4. **Mock Mode**: Simulate browser responses for fast testing

## References

- [Chrome DevTools Protocol Viewer](https://chromedevtools.github.io/devtools-protocol/)
- [CDP GitHub](https://github.com/ChromeDevTools/devtools-protocol)
- [Firefox Remote Protocol Docs](https://firefox-source-docs.mozilla.org/remote/)
- [WebDriver BiDi Spec](https://w3c.github.io/webdriver-bidi/)
