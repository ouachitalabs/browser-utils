# Browser Protocol Reference

## Overview

This document provides detailed technical reference for each browser's remote debugging protocol, including message formats, connection procedures, and browser-specific quirks.

---

## Chrome DevTools Protocol (CDP)

**Browsers**: Chrome, Chromium, Edge, Brave, Opera, Vivaldi
**Protocol**: WebSocket + JSON-RPC
**Specification**: https://chromedevtools.github.io/devtools-protocol/

### Connection Procedure

1. **Discover Endpoint**
```bash
curl http://localhost:9222/json
```

Response:
```json
[
  {
    "id": "E4B3B471-...",
    "type": "page",
    "title": "Example Domain",
    "url": "https://example.com",
    "webSocketDebuggerUrl": "ws://localhost:9222/devtools/page/E4B3B471-..."
  }
]
```

2. **Connect WebSocket**
```javascript
const ws = new WebSocket("ws://localhost:9222/devtools/page/E4B3B471-...");
```

3. **Send Commands**
```json
{
  "id": 1,
  "method": "Runtime.evaluate",
  "params": {
    "expression": "document.title"
  }
}
```

4. **Receive Response**
```json
{
  "id": 1,
  "result": {
    "result": {
      "type": "string",
      "value": "Example Domain"
    }
  }
}
```

### Message Format

**Request**:
```json
{
  "id": <number>,        // Unique ID for request-response matching
  "method": "<string>",  // CDP method name
  "params": <object>     // Method parameters (optional)
}
```

**Response (Success)**:
```json
{
  "id": <number>,        // Matches request ID
  "result": <object>     // Method-specific result
}
```

**Response (Error)**:
```json
{
  "id": <number>,
  "error": {
    "code": <number>,
    "message": "<string>",
    "data": <any>        // Optional additional context
  }
}
```

**Event (Unsolicited)**:
```json
{
  "method": "<string>",  // Event name
  "params": <object>     // Event data
}
```

### Key Methods for Our Use Case

#### List Tabs/Targets

**HTTP Endpoint**:
```
GET http://localhost:9222/json
GET http://localhost:9222/json/list
```

**WebSocket Method**:
```json
{
  "id": 1,
  "method": "Target.getTargets",
  "params": {}
}
```

Response:
```json
{
  "id": 1,
  "result": {
    "targetInfos": [
      {
        "targetId": "E4B3B471-...",
        "type": "page",
        "title": "Example",
        "url": "https://example.com",
        "attached": false
      }
    ]
  }
}
```

#### Focus Tab

```json
{
  "id": 2,
  "method": "Target.activateTarget",
  "params": {
    "targetId": "E4B3B471-..."
  }
}
```

#### Execute JavaScript

```json
{
  "id": 3,
  "method": "Runtime.evaluate",
  "params": {
    "expression": "document.querySelector('#button').click()",
    "awaitPromise": true,
    "returnByValue": true,
    "userGesture": true  // Important for some APIs
  }
}
```

Response:
```json
{
  "id": 3,
  "result": {
    "result": {
      "type": "undefined"
    }
  }
}
```

**With Return Value**:
```json
{
  "id": 4,
  "method": "Runtime.evaluate",
  "params": {
    "expression": "document.title",
    "returnByValue": true
  }
}
```

Response:
```json
{
  "id": 4,
  "result": {
    "result": {
      "type": "string",
      "value": "Example Domain"
    }
  }
}
```

**With Exception**:
```json
{
  "id": 5,
  "method": "Runtime.evaluate",
  "params": {
    "expression": "throw new Error('test')"
  }
}
```

Response:
```json
{
  "id": 5,
  "result": {
    "exceptionDetails": {
      "exceptionId": 1,
      "text": "Uncaught",
      "lineNumber": 0,
      "columnNumber": 6,
      "exception": {
        "type": "object",
        "subtype": "error",
        "className": "Error",
        "description": "Error: test\n    at <anonymous>:1:7"
      }
    }
  }
}
```

#### Screenshot

**Simple Screenshot**:
```json
{
  "id": 6,
  "method": "Page.captureScreenshot",
  "params": {
    "format": "png",
    "quality": 90  // JPEG only
  }
}
```

Response:
```json
{
  "id": 6,
  "result": {
    "data": "iVBORw0KGgoAAAANS..."  // Base64-encoded image
  }
}
```

**Full Page Screenshot**:
```json
{
  "id": 7,
  "method": "Page.captureScreenshot",
  "params": {
    "format": "png",
    "captureBeyondViewport": true
  }
}
```

**Element Screenshot** (two-step process):
```json
// Step 1: Get element bounding box
{
  "id": 8,
  "method": "Runtime.evaluate",
  "params": {
    "expression": "document.querySelector('#main').getBoundingClientRect()"
  }
}

// Step 2: Screenshot with clip
{
  "id": 9,
  "method": "Page.captureScreenshot",
  "params": {
    "format": "png",
    "clip": {
      "x": 10,
      "y": 50,
      "width": 500,
      "height": 300,
      "scale": 1
    }
  }
}
```

### Multi-Target Sessions

**Problem**: Each target (tab) requires separate WebSocket connection.

**Solution 1: Multiple Connections**
- Open WebSocket per tab
- Manage connection pool

**Solution 2: Session Management**
```json
// Attach to target
{
  "id": 10,
  "method": "Target.attachToTarget",
  "params": {
    "targetId": "E4B3B471-...",
    "flatten": true
  }
}

// Response includes sessionId
{
  "id": 10,
  "result": {
    "sessionId": "8F3D2A..."
  }
}

// Send command to specific session
{
  "id": 11,
  "method": "Runtime.evaluate",
  "params": { "expression": "document.title" },
  "sessionId": "8F3D2A..."
}
```

### Browser-Specific Notes

#### Chrome
- Default port: 9222
- Most stable CDP implementation
- All domains supported

#### Edge (Chromium)
- Identical to Chrome
- Default port: 9222 (same)
- 100% compatible

#### Brave
- Chromium-based, uses CDP
- May have privacy-related modifications
- Generally compatible

---

## Firefox Remote Protocol

**Browser**: Firefox
**Protocol**: WebSocket + JSON-RPC (similar to CDP)
**Specification**: https://firefox-source-docs.mozilla.org/remote/

### Connection Procedure

1. **Launch Firefox**
```bash
firefox --remote-debugging-port=6000
```

2. **Discover Endpoint**
```bash
curl http://localhost:6000/json/list
```

Response (similar to Chrome):
```json
[
  {
    "id": "conn0.target1",
    "type": "page",
    "title": "Example Domain",
    "url": "https://example.com",
    "webSocketDebuggerUrl": "ws://localhost:6000/devtools/page/conn0.target1"
  }
]
```

3. **Connect and Send Commands**
(Similar to Chrome)

### Key Differences from Chrome

#### Method Names
Some methods differ:
```javascript
// Chrome
"Target.getTargets"

// Firefox (older versions)
"Target.getTargets"  // Same, but response format may differ
```

#### Response Format Variations

Firefox may return slightly different response structures:
```json
// Chrome
{
  "result": {
    "result": {
      "type": "string",
      "value": "test"
    }
  }
}

// Firefox (sometimes)
{
  "result": {
    "value": "test",
    "type": "string"
  }
}
```

#### Supported Domains

Firefox may not support all CDP domains:
- ✅ Runtime (evaluate)
- ✅ Page (screenshot, navigation)
- ✅ Target (tab management)
- ❌ Some Chrome-specific domains

### WebDriver BiDi

Firefox is transitioning to **WebDriver BiDi**, a W3C standard protocol.

**Advantages**:
- Standardized (not Chrome-specific)
- Better multi-browser support
- Designed for automation use cases

**BiDi Connection**:
```bash
# Launch with BiDi support
firefox --remote-allow-origins=http://localhost --remote-debugging-port=6000
```

**BiDi Message Format**:
```json
{
  "id": 1,
  "method": "script.evaluate",
  "params": {
    "expression": "document.title",
    "target": { "context": "..." }
  }
}
```

### Recommendation

For Firefox:
1. Try CDP protocol first (easier migration from Chrome code)
2. Fall back to BiDi if needed
3. Abstract differences behind adapter layer

---

## Safari / WebKit Remote Inspector

**Browser**: Safari (macOS only)
**Protocol**: WebKit Remote Inspector Protocol
**Documentation**: Limited public docs

### Enabling Remote Inspector

1. **Enable Develop Menu**
   - Safari → Preferences → Advanced
   - Check "Show Develop menu in menu bar"

2. **Enable Remote Automation**
   - Develop → Allow Remote Automation

3. **Start Remote Inspector**
   - Safari automatically starts inspector when automation enabled

### Connection Procedure

**Challenge**: Safari doesn't expose a simple HTTP/WebSocket endpoint like Chrome.

**Options**:

#### Option 1: WebDriver (Selenium)
Safari supports WebDriver protocol:
```bash
# Start safaridriver
/usr/bin/safaridriver --enable

# Connect via WebDriver protocol (port 4444 by default)
```

WebDriver protocol is different from CDP, but provides similar capabilities.

#### Option 2: ios_webkit_debug_proxy
For iOS Safari, there's a proxy tool:
```bash
brew install ios-webkit-debug-proxy
ios_webkit_debug_proxy -f chrome-devtools://devtools/bundled/inspector.html
```

This exposes a Chrome DevTools-compatible interface.

#### Option 3: Safari's Native Protocol
Safari uses its own inspector protocol (undocumented, reverse-engineered):
- More complex
- May break with Safari updates
- Not recommended

### Recommendation for Safari

**Phase 1**: Skip Safari (Chrome/Firefox cover most users)
**Phase 2**: Add WebDriver support (requires different protocol adapter)
**Phase 3**: Investigate native protocol if needed

---

## Protocol Abstraction Layer

To support multiple browsers, we need an abstraction layer:

```rust
trait BrowserProtocol {
    async fn list_tabs(&self) -> Result<Vec<Tab>>;
    async fn focus_tab(&self, tab_id: &str) -> Result<()>;
    async fn eval(&self, tab_id: &str, js: &str) -> Result<Value>;
    async fn screenshot(&self, tab_id: &str, opts: ScreenshotOpts) -> Result<Vec<u8>>;
}

struct CDPProtocol {
    ws: WebSocket,
}

impl BrowserProtocol for CDPProtocol {
    async fn eval(&self, tab_id: &str, js: &str) -> Result<Value> {
        self.send_cdp_command("Runtime.evaluate", json!({
            "expression": js,
            "awaitPromise": true,
        })).await
    }
}

struct FirefoxProtocol {
    ws: WebSocket,
}

impl BrowserProtocol for FirefoxProtocol {
    async fn eval(&self, tab_id: &str, js: &str) -> Result<Value> {
        // Similar to CDP, but handle Firefox-specific quirks
        self.send_cdp_command("Runtime.evaluate", json!({
            "expression": js,
        })).await
    }
}
```

---

## Protocol Version Compatibility

### Chrome/CDP Versioning

CDP is versioned, but mostly backward-compatible:
- Methods rarely removed
- New methods added regularly
- Use stable, widely-supported methods

**Check Version**:
```json
{
  "id": 1,
  "method": "Browser.getVersion",
  "params": {}
}
```

Response:
```json
{
  "id": 1,
  "result": {
    "protocolVersion": "1.3",
    "product": "Chrome/120.0.6099.109",
    "revision": "@...",
    "userAgent": "Mozilla/5.0 ...",
    "jsVersion": "12.0.267.17"
  }
}
```

### Handling Version Differences

```rust
async fn eval_with_fallback(&self, js: &str) -> Result<Value> {
    // Try newer method first
    match self.send_command("Runtime.evaluate", json!({
        "expression": js,
        "awaitPromise": true,
        "returnByValue": true,
    })).await {
        Ok(result) => Ok(result),
        Err(e) if e.is_method_not_found() => {
            // Fall back to older method
            self.send_command("Runtime.evaluate", json!({
                "expression": js,
            })).await
        }
        Err(e) => Err(e),
    }
}
```

---

## Common Pitfalls and Solutions

### Pitfall 1: Page Not Ready

**Problem**: JavaScript execution fails because page not loaded.

**Solution**: Check `document.readyState` or enable Page domain events:
```json
{
  "id": 1,
  "method": "Page.enable",
  "params": {}
}

// Listen for Page.loadEventFired event
```

### Pitfall 2: Promises Not Awaited

**Problem**: `eval` returns immediately for async code.

**Solution**: Use `awaitPromise: true`:
```json
{
  "method": "Runtime.evaluate",
  "params": {
    "expression": "fetch('/api/data').then(r => r.json())",
    "awaitPromise": true  // ← Important!
  }
}
```

### Pitfall 3: Large Return Values

**Problem**: Returning large objects causes issues.

**Solution**: Use `returnByValue: false` and get object properties separately:
```json
// Don't do this:
{ "expression": "document.body" }  // Huge object!

// Do this instead:
{ "expression": "document.body.innerText" }  // Just the text
```

### Pitfall 4: Cross-Origin Frames

**Problem**: Can't access iframe content from different origin.

**Solution**: Attach to iframe's execution context:
```json
{
  "method": "Runtime.evaluate",
  "params": {
    "expression": "document.querySelector('iframe').contentWindow.document",
    // This will fail due to same-origin policy
  }
}

// Instead, use CDP to inject into iframe's context
// (more complex, requires frame ID)
```

### Pitfall 5: Target Closed

**Problem**: Tab closed while command in flight.

**Solution**: Handle `Target.targetDestroyed` event:
```json
// Event received when tab closes
{
  "method": "Target.targetDestroyed",
  "params": {
    "targetId": "E4B3B471-..."
  }
}
```

---

## Testing Protocol Implementations

### Mock Servers

Create mock WebSocket server for testing:
```rust
#[tokio::test]
async fn test_eval_command() {
    let mock_server = MockCDPServer::new();

    // Expect specific command
    mock_server.expect_command("Runtime.evaluate")
        .with_params(json!({ "expression": "2 + 2" }))
        .respond_with(json!({ "result": { "value": 4, "type": "number" } }));

    let client = CDPClient::connect(mock_server.url()).await?;
    let result = client.eval("2 + 2").await?;

    assert_eq!(result, 4);
}
```

### Integration Tests

Test against real browsers:
```rust
#[tokio::test]
#[ignore]  // Requires browser running
async fn test_real_chrome() {
    // Assumes Chrome running with --remote-debugging-port=9222
    let client = CDPClient::connect("http://localhost:9222").await?;
    let result = client.eval("2 + 2").await?;
    assert_eq!(result, 4);
}
```

---

## Performance Optimizations

### Connection Pooling

Reuse WebSocket connections:
```rust
struct ConnectionPool {
    connections: HashMap<String, WebSocket>,
}

impl ConnectionPool {
    async fn get_or_create(&mut self, url: &str) -> &mut WebSocket {
        if !self.connections.contains_key(url) {
            let ws = connect(url).await?;
            self.connections.insert(url.to_string(), ws);
        }
        self.connections.get_mut(url).unwrap()
    }
}
```

### Request Batching

Send multiple commands in parallel:
```rust
async fn screenshot_all_tabs(tabs: &[Tab]) -> Vec<Vec<u8>> {
    let futures = tabs.iter().map(|tab| screenshot_tab(tab));
    join_all(futures).await
}
```

### Response Streaming

For large responses, stream data:
```json
{
  "method": "Runtime.evaluate",
  "params": {
    "expression": "fetch('/large-file').then(r => r.text())",
    "awaitPromise": true
  }
}
// Response may be chunked
```

---

## References

- [Chrome DevTools Protocol Viewer](https://chromedevtools.github.io/devtools-protocol/)
- [CDP GitHub Repository](https://github.com/ChromeDevTools/devtools-protocol)
- [Firefox Remote Protocol Docs](https://firefox-source-docs.mozilla.org/remote/)
- [WebDriver BiDi Specification](https://w3c.github.io/webdriver-bidi/)
- [WebDriver W3C Spec](https://w3c.github.io/webdriver/)
- [Puppeteer CDP Client (reference implementation)](https://github.com/puppeteer/puppeteer)
