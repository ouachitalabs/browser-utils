# Implementation Notes

## Overview

Practical considerations, gotchas, and lessons learned for implementing browser-utils. This document is for developers building the tool.

---

## Language Choice Recommendations

### Rust (Recommended)

**Pros**:
- Single binary compilation
- Excellent WebSocket libraries (`tokio-tungstenite`)
- Fast startup time
- Cross-platform
- Good JSON handling (`serde_json`)
- Strong type safety prevents bugs

**Cons**:
- Longer compile times
- Steeper learning curve
- Async can be complex

**Key Crates**:
```toml
[dependencies]
tokio = { version = "1", features = ["full"] }
tokio-tungstenite = "0.21"
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
clap = { version = "4.0", features = ["derive"] }
reqwest = { version = "0.11", features = ["json"] }
base64 = "0.21"
```

### Go (Alternative)

**Pros**:
- Simple concurrency model
- Fast compilation
- Good standard library
- Easy cross-compilation

**Cons**:
- Larger binaries than Rust
- No pattern matching
- Less expressive type system

**Key Packages**:
```go
import (
    "github.com/gorilla/websocket"
    "github.com/spf13/cobra"
    "encoding/json"
)
```

### Node.js (Prototype Only)

**Pros**:
- Fastest to prototype
- Excellent CDP libraries
- Good ecosystem

**Cons**:
- Requires runtime (unless packaged)
- Slower startup
- Not a true single binary

---

## Core Architecture Patterns

### Connection Management

```rust
struct BrowserConnection {
    ws: WebSocketStream,
    next_id: AtomicI64,
    pending_requests: Arc<Mutex<HashMap<i64, oneshot::Sender<Value>>>>,
}

impl BrowserConnection {
    async fn send_command(&self, method: &str, params: Value) -> Result<Value> {
        let id = self.next_id.fetch_add(1, Ordering::SeqCst);
        let (tx, rx) = oneshot::channel();

        // Register pending request
        self.pending_requests.lock().await.insert(id, tx);

        // Send command
        let cmd = json!({
            "id": id,
            "method": method,
            "params": params,
        });
        self.ws.send(Message::Text(cmd.to_string())).await?;

        // Wait for response
        let result = rx.await?;
        Ok(result)
    }

    async fn response_handler(&self) {
        while let Some(msg) = self.ws.next().await {
            let msg = msg?;
            let response: Response = serde_json::from_str(msg.to_text()?)?;

            if let Some(tx) = self.pending_requests.lock().await.remove(&response.id) {
                tx.send(response.result).ok();
            }
        }
    }
}
```

### Discovery Implementation

```rust
async fn discover_browser() -> Result<BrowserConnection> {
    // Strategy 1: Check DevToolsActivePort file
    if let Some(port) = check_devtools_active_port()? {
        if let Ok(conn) = try_connect(port).await {
            return Ok(conn);
        }
    }

    // Strategy 2: Scan common ports
    let ports = vec![9222, 9223, 9224, 6000];
    for port in ports {
        if let Ok(conn) = try_connect(port).await {
            return Ok(conn);
        }
    }

    // Strategy 3: Process inspection
    if let Some(port) = find_browser_process_port()? {
        return try_connect(port).await;
    }

    Err(BrowserNotFoundError::new())
}

fn check_devtools_active_port() -> Result<Option<u16>> {
    let paths = get_chrome_profile_paths();

    for path in paths {
        let port_file = path.join("DevToolsActivePort");
        if let Ok(contents) = fs::read_to_string(&port_file) {
            if let Some(port_str) = contents.lines().next() {
                if let Ok(port) = port_str.parse::<u16>() {
                    return Ok(Some(port));
                }
            }
        }
    }

    Ok(None)
}

fn get_chrome_profile_paths() -> Vec<PathBuf> {
    let mut paths = vec![];

    #[cfg(target_os = "macos")]
    {
        if let Some(home) = env::var_os("HOME") {
            paths.push(PathBuf::from(home)
                .join("Library/Application Support/Google/Chrome"));
        }
    }

    #[cfg(target_os = "linux")]
    {
        if let Some(home) = env::var_os("HOME") {
            paths.push(PathBuf::from(home).join(".config/google-chrome"));
            paths.push(PathBuf::from(home).join(".config/chromium"));
        }
    }

    #[cfg(target_os = "windows")]
    {
        if let Some(local_app_data) = env::var_os("LOCALAPPDATA") {
            paths.push(PathBuf::from(local_app_data)
                .join("Google/Chrome/User Data"));
        }
    }

    paths
}
```

---

## CLI Argument Parsing

### Using clap (Rust)

```rust
use clap::{Parser, Subcommand};

#[derive(Parser)]
#[command(name = "browser-utils")]
#[command(about = "Control running browser instances", long_about = None)]
struct Cli {
    #[arg(long, help = "Debugging port")]
    port: Option<u16>,

    #[arg(long, help = "Browser type: chrome, firefox, edge")]
    browser: Option<String>,

    #[arg(long, help = "Output as JSON")]
    json: bool,

    #[arg(long, help = "Verbose output")]
    verbose: bool,

    #[command(subcommand)]
    command: Commands,
}

#[derive(Subcommand)]
enum Commands {
    /// List and manage tabs
    Tabs {
        #[command(subcommand)]
        action: TabsAction,
    },
    /// Execute JavaScript
    Eval {
        /// JavaScript code to execute
        code: String,

        #[arg(long, help = "Tab ID")]
        tab: Option<String>,

        #[arg(long, default_value = "5000", help = "Timeout in milliseconds")]
        timeout: u64,
    },
    /// Capture screenshot
    Screenshot {
        /// Output file path
        path: Option<String>,

        #[arg(long, help = "Capture full page")]
        full_page: bool,

        #[arg(long, help = "CSS selector to screenshot")]
        selector: Option<String>,
    },
}

#[derive(Subcommand)]
enum TabsAction {
    /// List all tabs
    List,
    /// Focus a tab
    Focus { tab_id: String },
    /// Close a tab
    Close { tab_id: String },
    /// Get active tab
    Active,
}
```

---

## Error Handling

### Error Types

```rust
#[derive(Debug, thiserror::Error)]
enum BrowserUtilsError {
    #[error("No browser found with remote debugging enabled")]
    NoBrowserFound,

    #[error("Connection failed: {0}")]
    ConnectionError(String),

    #[error("Tab not found: {0}")]
    TabNotFound(String),

    #[error("JavaScript execution error: {0}")]
    JavaScriptError(String),

    #[error("Screenshot failed: {0}")]
    ScreenshotError(String),

    #[error("Invalid arguments: {0}")]
    InvalidArguments(String),

    #[error("Timeout after {0}ms")]
    Timeout(u64),
}
```

### User-Friendly Error Messages

```rust
fn print_error(err: &BrowserUtilsError) {
    eprintln!("Error: {}", err);

    match err {
        BrowserUtilsError::NoBrowserFound => {
            eprintln!("\nTo enable debugging, launch your browser with:");
            eprintln!("\n  Chrome (macOS):");
            eprintln!("    /Applications/Google\\ Chrome.app/Contents/MacOS/Google\\ Chrome --remote-debugging-port=9222");
            eprintln!("\n  Chrome (Linux):");
            eprintln!("    google-chrome --remote-debugging-port=9222");
            eprintln!("\n  Firefox:");
            eprintln!("    firefox --remote-debugging-port=6000");
        }
        BrowserUtilsError::TabNotFound(id) => {
            eprintln!("\nRun 'browser-utils tabs list' to see available tabs.");
        }
        _ => {}
    }
}
```

---

## Output Formatting

### Human vs JSON

```rust
fn output_tabs(tabs: Vec<Tab>, json_output: bool) -> Result<()> {
    if json_output {
        println!("{}", serde_json::to_string_pretty(&tabs)?);
    } else {
        println!("{:<12} {:<30} {}", "ID", "TITLE", "URL");
        println!("{}", "-".repeat(80));
        for tab in tabs {
            let title = truncate(&tab.title, 30);
            println!("{:<12} {:<30} {}", &tab.id[..12], title, tab.url);
        }
    }
    Ok(())
}

fn truncate(s: &str, max_len: usize) -> String {
    if s.len() <= max_len {
        s.to_string()
    } else {
        format!("{}...", &s[..max_len - 3])
    }
}
```

---

## Protocol-Specific Gotchas

### CDP Response Parsing

```rust
#[derive(Deserialize)]
struct CDPResponse {
    id: i64,
    #[serde(flatten)]
    result_or_error: ResultOrError,
}

#[derive(Deserialize)]
#[serde(untagged)]
enum ResultOrError {
    Success { result: Value },
    Error { error: CDPError },
}

#[derive(Deserialize)]
struct CDPError {
    code: i64,
    message: String,
    data: Option<Value>,
}
```

### Handling JavaScript Return Values

```rust
async fn eval_js(&self, expression: &str) -> Result<Value> {
    let response = self.send_command("Runtime.evaluate", json!({
        "expression": expression,
        "awaitPromise": true,
        "returnByValue": true,
    })).await?;

    // CDP returns results in a specific format
    if let Some(exception) = response.get("exceptionDetails") {
        let msg = exception.get("exception")
            .and_then(|e| e.get("description"))
            .and_then(|d| d.as_str())
            .unwrap_or("Unknown error");
        return Err(JavaScriptError(msg.to_string()));
    }

    let result = response.get("result")
        .ok_or_else(|| Error::InvalidResponse)?;

    // Extract value based on type
    match result.get("type").and_then(|t| t.as_str()) {
        Some("string") | Some("number") | Some("boolean") =>
            Ok(result.get("value").unwrap().clone()),
        Some("undefined") => Ok(Value::Null),
        Some("object") if result.get("subtype").and_then(|s| s.as_str()) == Some("null") =>
            Ok(Value::Null),
        _ => {
            // For complex objects, try to serialize
            Ok(result.clone())
        }
    }
}
```

---

## Screenshot Implementation

### Basic Screenshot

```rust
async fn screenshot(&self, path: Option<&str>) -> Result<Vec<u8>> {
    let response = self.send_command("Page.captureScreenshot", json!({
        "format": "png",
    })).await?;

    let data_str = response.get("data")
        .and_then(|d| d.as_str())
        .ok_or_else(|| Error::InvalidResponse)?;

    let image_data = base64::decode(data_str)?;

    if let Some(path) = path {
        fs::write(path, &image_data)?;
        println!("Screenshot saved to {}", path);
    }

    Ok(image_data)
}
```

### Full-Page Screenshot

```rust
async fn screenshot_full_page(&self, path: &str) -> Result<()> {
    // Get page dimensions
    let metrics = self.send_command("Page.getLayoutMetrics", json!({})).await?;

    let content_size = metrics.get("contentSize")
        .ok_or_else(|| Error::InvalidResponse)?;

    let width = content_size.get("width").and_then(|w| w.as_f64()).unwrap();
    let height = content_size.get("height").and_then(|h| h.as_f64()).unwrap();

    // Set viewport to full page size
    self.send_command("Emulation.setDeviceMetricsOverride", json!({
        "width": width,
        "height": height,
        "deviceScaleFactor": 1,
        "mobile": false,
    })).await?;

    // Take screenshot
    let response = self.send_command("Page.captureScreenshot", json!({
        "format": "png",
        "captureBeyondViewport": true,
    })).await?;

    let data_str = response.get("data")
        .and_then(|d| d.as_str())
        .ok_or_else(|| Error::InvalidResponse)?;

    let image_data = base64::decode(data_str)?;
    fs::write(path, &image_data)?;

    println!("Full-page screenshot saved to {}", path);

    Ok(())
}
```

---

## Testing Strategies

### Mock WebSocket Server

```rust
#[cfg(test)]
mod tests {
    use super::*;

    struct MockCDPServer {
        server: WebSocketServer,
        responses: HashMap<String, Value>,
    }

    impl MockCDPServer {
        fn new() -> Self {
            Self {
                server: WebSocketServer::bind("127.0.0.1:0").unwrap(),
                responses: HashMap::new(),
            }
        }

        fn expect(&mut self, method: &str, response: Value) {
            self.responses.insert(method.to_string(), response);
        }

        async fn handle(&self) {
            while let Some(msg) = self.server.accept().await {
                let request: Value = serde_json::from_str(msg.to_text()?)?;
                let method = request.get("method").unwrap().as_str().unwrap();

                if let Some(response) = self.responses.get(method) {
                    let reply = json!({
                        "id": request.get("id"),
                        "result": response,
                    });
                    self.server.send(reply.to_string()).await?;
                }
            }
        }
    }

    #[tokio::test]
    async fn test_eval_command() {
        let mut server = MockCDPServer::new();
        server.expect("Runtime.evaluate", json!({
            "result": {
                "type": "number",
                "value": 4
            }
        }));

        tokio::spawn(async move { server.handle().await });

        let client = BrowserConnection::connect(server.url()).await?;
        let result = client.eval("2 + 2").await?;

        assert_eq!(result, 4);
    }
}
```

### Integration Tests

```rust
#[tokio::test]
#[ignore] // Requires actual browser running
async fn test_real_browser() {
    // This test requires Chrome running with --remote-debugging-port=9222

    let conn = BrowserConnection::connect("http://localhost:9222").await
        .expect("Chrome should be running on port 9222");

    let tabs = conn.list_tabs().await.expect("Should list tabs");
    assert!(!tabs.is_empty(), "Should have at least one tab");

    let result = conn.eval("2 + 2").await.expect("Should eval JS");
    assert_eq!(result, 4);
}
```

---

## Performance Optimizations

### Connection Pooling

```rust
struct ConnectionPool {
    connections: HashMap<String, BrowserConnection>,
    last_used: HashMap<String, Instant>,
}

impl ConnectionPool {
    async fn get(&mut self, url: &str) -> Result<&mut BrowserConnection> {
        if !self.connections.contains_key(url) {
            let conn = BrowserConnection::connect(url).await?;
            self.connections.insert(url.to_string(), conn);
        }

        self.last_used.insert(url.to_string(), Instant::now());
        Ok(self.connections.get_mut(url).unwrap())
    }

    async fn cleanup_stale(&mut self) {
        let now = Instant::now();
        let stale_threshold = Duration::from_secs(300); // 5 minutes

        self.connections.retain(|url, _| {
            if let Some(last_used) = self.last_used.get(url) {
                now.duration_since(*last_used) < stale_threshold
            } else {
                false
            }
        });
    }
}
```

### Parallel Tab Operations

```rust
async fn screenshot_all_tabs(tabs: Vec<Tab>) -> Result<Vec<Vec<u8>>> {
    let futures = tabs.iter().map(|tab| {
        async move {
            let conn = BrowserConnection::connect_to_tab(&tab.ws_url).await?;
            conn.screenshot(None).await
        }
    });

    let results = futures::future::join_all(futures).await;
    results.into_iter().collect()
}
```

---

## Platform-Specific Considerations

### macOS

```rust
#[cfg(target_os = "macos")]
fn get_browser_paths() -> Vec<PathBuf> {
    vec![
        PathBuf::from("/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"),
        PathBuf::from("/Applications/Chromium.app/Contents/MacOS/Chromium"),
        PathBuf::from("/Applications/Firefox.app/Contents/MacOS/firefox"),
    ]
}
```

### Linux

```rust
#[cfg(target_os = "linux")]
fn get_browser_paths() -> Vec<PathBuf> {
    vec![
        PathBuf::from("/usr/bin/google-chrome"),
        PathBuf::from("/usr/bin/chromium"),
        PathBuf::from("/usr/bin/chromium-browser"),
        PathBuf::from("/usr/bin/firefox"),
    ]
}
```

### Windows

```rust
#[cfg(target_os = "windows")]
fn get_browser_paths() -> Vec<PathBuf> {
    let program_files = env::var("ProgramFiles").unwrap_or_default();
    let program_files_x86 = env::var("ProgramFiles(x86)").unwrap_or_default();

    vec![
        PathBuf::from(program_files).join("Google/Chrome/Application/chrome.exe"),
        PathBuf::from(program_files_x86).join("Google/Chrome/Application/chrome.exe"),
        // ... more paths
    ]
}
```

---

## Packaging and Distribution

### Cross-Compilation (Rust)

```bash
# Install targets
rustup target add x86_64-unknown-linux-gnu
rustup target add x86_64-apple-darwin
rustup target add x86_64-pc-windows-gnu

# Build for all platforms
cargo build --release --target x86_64-unknown-linux-gnu
cargo build --release --target x86_64-apple-darwin
cargo build --release --target x86_64-pc-windows-gnu
```

### GitHub Actions Release

```yaml
name: Release

on:
  release:
    types: [created]

jobs:
  release:
    strategy:
      matrix:
        os: [ubuntu-latest, macos-latest, windows-latest]
    runs-on: ${{ matrix.os }}

    steps:
      - uses: actions/checkout@v2
      - uses: actions-rs/toolchain@v1
        with:
          toolchain: stable

      - name: Build
        run: cargo build --release

      - name: Upload Release Asset
        uses: actions/upload-release-asset@v1
        with:
          upload_url: ${{ github.event.release.upload_url }}
          asset_path: ./target/release/browser-utils
          asset_name: browser-utils-${{ matrix.os }}
          asset_content_type: application/octet-stream
```

---

## Future Enhancements

### Daemon Mode

```rust
// Long-running daemon that maintains connections
struct Daemon {
    connections: ConnectionPool,
    socket: UnixListener, // IPC socket
}

impl Daemon {
    async fn run(&mut self) {
        while let Ok((stream, _)) = self.socket.accept().await {
            let request: Request = serde_json::from_reader(stream)?;
            let response = self.handle_request(request).await?;
            serde_json::to_writer(stream, &response)?;
        }
    }
}

// CLI becomes thin client
async fn main() {
    let request = build_request_from_args();
    let socket = UnixStream::connect("/tmp/browser-utils.sock").await?;
    serde_json::to_writer(&socket, &request)?;
    let response: Response = serde_json::from_reader(&socket)?;
    print_response(response);
}
```

### Console Streaming

```rust
async fn stream_console(&self) {
    // Enable Console domain
    self.send_command("Console.enable", json!({})).await?;

    // Listen for console events
    while let Some(event) = self.events.recv().await {
        if event.method == "Console.messageAdded" {
            let message = &event.params["message"];
            let level = message["level"].as_str().unwrap();
            let text = message["text"].as_str().unwrap();

            println!("[{}] {}", level.to_uppercase(), text);
        }
    }
}
```

---

## Common Bugs and Fixes

### Bug: WebSocket Connection Hangs

**Symptom**: Connection attempt never completes

**Cause**: Browser debugging port not actually listening

**Fix**: Add timeout to connection attempt
```rust
tokio::time::timeout(
    Duration::from_secs(5),
    WebSocket::connect(url)
).await??
```

### Bug: JavaScript Returns Object Instead of Value

**Symptom**: Get object reference instead of actual value

**Cause**: `returnByValue: false` (default)

**Fix**: Always set `returnByValue: true`
```rust
json!({
    "expression": code,
    "returnByValue": true,  // ← Important
})
```

### Bug: Screenshot is Blank

**Symptom**: Screenshot file is all white

**Cause**: Page not fully loaded

**Fix**: Wait for load event or check readyState
```rust
// Wait for page load
self.send_command("Page.enable", json!({})).await?;
// Listen for Page.loadEventFired
```

---

## Development Workflow

```bash
# Run tests
cargo test

# Run with logging
RUST_LOG=debug cargo run -- tabs list

# Build release
cargo build --release

# Install locally for testing
cargo install --path .

# Test with real browser
chrome --remote-debugging-port=9222 &
./target/release/browser-utils tabs list
```

---

## Additional Resources

- [CDP Protocol Viewer](https://chromedevtools.github.io/devtools-protocol/)
- [Rust WebSocket Tutorial](https://tokio.rs/)
- [clap Documentation](https://docs.rs/clap/)
- [Puppeteer Source](https://github.com/puppeteer/puppeteer) (good reference)
