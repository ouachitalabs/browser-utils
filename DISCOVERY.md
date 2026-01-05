# Browser Instance Discovery

## Overview

The most critical challenge for this tool is discovering and connecting to running browser instances. Unlike Playwright which launches its own browsers, we must find and attach to user's existing browsers.

## The Core Problem

Most browsers don't enable remote debugging by default. Users must explicitly launch their browser with debugging flags:

```bash
# Chrome
chrome --remote-debugging-port=9222

# Firefox
firefox --remote-debugging-port=6000
```

Without these flags, we cannot connect to the browser.

## Discovery Strategies

### Strategy 1: Port Scanning (Fast but Limited)

Scan common debugging ports for active connections.

**Approach**:
```
For each port in [9222, 9223, 9224, 6000, 6001]:
    Try HTTP GET to http://localhost:{port}/json
    If responds with valid JSON:
        Parse browser info
        Add to available browsers list
```

**Pros**:
- Fast (parallel checks)
- Simple implementation
- Works across platforms

**Cons**:
- Only finds browsers already configured for debugging
- May miss browsers on non-standard ports
- Doesn't help user enable debugging

**Implementation**:
```rust
async fn scan_ports() -> Vec<BrowserConnection> {
    let ports = vec![9222, 9223, 9224, 6000, 6001];
    let mut browsers = vec![];

    for port in ports {
        if let Ok(info) = check_port(port).await {
            browsers.push(BrowserConnection {
                port,
                browser_type: detect_browser_type(&info),
                targets: info.targets,
            });
        }
    }

    browsers
}

async fn check_port(port: u16) -> Result<BrowserInfo> {
    let url = format!("http://localhost:{}/json", port);
    let resp = reqwest::get(&url).await?;
    let targets: Vec<Target> = resp.json().await?;
    Ok(BrowserInfo { targets })
}
```

### Strategy 2: DevToolsActivePort File (Chrome-specific)

Chrome writes debugging port to a file when launched with `--remote-debugging-port`.

**File Locations**:
```
Linux:
  ~/.config/google-chrome/DevToolsActivePort
  ~/.config/chromium/DevToolsActivePort

macOS:
  ~/Library/Application Support/Google/Chrome/DevToolsActivePort
  ~/Library/Application Support/Chromium/DevToolsActivePort

Windows:
  %LOCALAPPDATA%\Google\Chrome\User Data\DevToolsActivePort
  %LOCALAPPDATA%\Chromium\User Data\DevToolsActivePort
```

**File Format**:
```
9222
/devtools/browser/b3f8c...
```
Line 1: Port number
Line 2: Browser WebSocket path

**Implementation**:
```rust
fn find_chrome_debug_port() -> Option<u16> {
    let paths = get_chrome_profile_paths();

    for path in paths {
        let port_file = path.join("DevToolsActivePort");
        if let Ok(contents) = fs::read_to_string(&port_file) {
            if let Some(port_line) = contents.lines().next() {
                if let Ok(port) = port_line.parse::<u16>() {
                    return Some(port);
                }
            }
        }
    }

    None
}
```

**Pros**:
- Authoritative source for Chrome
- Fast file read
- No network calls needed

**Cons**:
- Chrome-specific
- Requires knowing profile paths
- File may be stale if browser crashed

### Strategy 3: Process Inspection

Inspect running processes for browser instances with debugging flags.

**Approach**:
```
List all running processes
Filter for browser executables (chrome, firefox, etc.)
Parse command-line arguments
Extract --remote-debugging-port value
```

**Linux/macOS Implementation**:
```bash
# Find Chrome with debugging port
ps aux | grep chrome | grep -- --remote-debugging-port | \
    sed -n 's/.*--remote-debugging-port=\([0-9]*\).*/\1/p'
```

```rust
use sysinfo::{System, SystemExt, ProcessExt};

fn find_browsers_via_processes() -> Vec<BrowserInstance> {
    let mut sys = System::new_all();
    sys.refresh_processes();

    let mut browsers = vec![];

    for (pid, process) in sys.processes() {
        let name = process.name().to_lowercase();

        if name.contains("chrome") || name.contains("chromium") {
            if let Some(port) = extract_debug_port(process.cmd()) {
                browsers.push(BrowserInstance {
                    browser_type: BrowserType::Chrome,
                    pid: pid.as_u32(),
                    port,
                });
            }
        }
    }

    browsers
}

fn extract_debug_port(cmdline: &[String]) -> Option<u16> {
    for arg in cmdline {
        if arg.starts_with("--remote-debugging-port=") {
            if let Some(port_str) = arg.split('=').nth(1) {
                return port_str.parse().ok();
            }
        }
    }
    None
}
```

**Windows Implementation**:
```rust
// Using windows-rs crate
use windows::Win32::System::Diagnostics::ToolHelp::*;

// Or using wmic
fn find_browsers_windows() -> Vec<BrowserInstance> {
    let output = Command::new("wmic")
        .args(&["process", "where", "name='chrome.exe'", "get", "commandline"])
        .output()
        .ok()?;

    // Parse output for --remote-debugging-port
    parse_wmic_output(&output.stdout)
}
```

**Pros**:
- Works across all browsers
- Finds actual running instances
- Can extract port from command line

**Cons**:
- Platform-specific implementations
- May require elevated permissions
- Slower than file-based discovery
- Can't help if browser wasn't launched with debug flag

### Strategy 4: Browser-Specific Auto-Enable (Advanced)

Attempt to enable debugging on a running browser without restart.

#### Option 4a: Browser Extension

Create minimal extension that:
1. Uses `chrome.debugger` API to enable CDP
2. Proxies CDP commands via native messaging
3. Acts as bridge between CLI and browser

**Pros**:
- No browser restart needed
- Works with existing sessions

**Cons**:
- Requires user to install extension
- Complex: extension + native messaging host
- Different extension per browser
- Extension review/signing process

#### Option 4b: LD_PRELOAD Injection (Linux only)

Intercept browser's networking functions to inject debugging port.

**Approach**:
```c
// Shared library injected via LD_PRELOAD
int bind(int sockfd, const struct sockaddr *addr, socklen_t addrlen) {
    // Intercept bind calls
    // Inject debugging server alongside real listeners
}
```

**Pros**:
- No browser modifications needed
- Transparent to user

**Cons**:
- Linux only
- Fragile (browser updates break it)
- Security implications
- May violate browser integrity checks

#### Option 4c: Accessibility API Injection (macOS)

Use macOS accessibility APIs to inject JavaScript.

**Approach**:
```swift
// Use AXUIElement to find browser
// Inject JavaScript via accessibility
```

**Pros**:
- No browser restart

**Cons**:
- Requires accessibility permissions
- macOS only
- Fragile
- May not work in all contexts

### Strategy 5: Helper Script / Launcher

Provide helper scripts that launch browsers with debugging enabled.

**Approach**:
Create wrapper scripts users can use instead of direct browser launch:

```bash
#!/bin/bash
# ~/.local/bin/chrome-debug

# Close any running Chrome instances
killall chrome 2>/dev/null

# Launch Chrome with debugging
google-chrome --remote-debugging-port=9222 "$@"
```

**Desktop Entry (Linux)**:
```desktop
[Desktop Entry]
Name=Chrome (Debug Mode)
Exec=/usr/bin/google-chrome --remote-debugging-port=9222 %U
Type=Application
Icon=google-chrome
```

**Pros**:
- Simple for users to adopt
- Reliable
- Works across platforms

**Cons**:
- Requires user to change behavior
- Doesn't work with already-running browser

## Recommended Multi-Strategy Approach

Use a fallback chain:

```
1. Check DevToolsActivePort file (fast, Chrome-only)
   ↓ if not found
2. Scan common ports (fast, works for any browser)
   ↓ if not found
3. Process inspection (slower, more comprehensive)
   ↓ if not found
4. Show helpful error with launch instructions
```

**Implementation**:
```rust
async fn discover_browser() -> Result<BrowserConnection> {
    // Strategy 1: Check Chrome's DevToolsActivePort
    if let Some(port) = find_chrome_debug_port() {
        if let Ok(conn) = connect_to_port(port).await {
            return Ok(conn);
        }
    }

    // Strategy 2: Scan common ports
    let browsers = scan_ports().await;
    if !browsers.is_empty() {
        return Ok(browsers[0]);
    }

    // Strategy 3: Process inspection
    let browsers = find_browsers_via_processes();
    if !browsers.is_empty() {
        return Ok(connect_to_port(browsers[0].port).await?);
    }

    // Strategy 4: Helpful error
    Err(BrowserNotFoundError::with_help())
}
```

## User Experience for "No Browser Found"

When no debuggable browser is found, show helpful error:

```
Error: No browser found with remote debugging enabled.

To enable debugging, launch your browser with:

  Chrome (Linux):
    google-chrome --remote-debugging-port=9222

  Chrome (macOS):
    /Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome \
      --remote-debugging-port=9222

  Chrome (Windows):
    "C:\Program Files\Google\Chrome\Application\chrome.exe" \
      --remote-debugging-port=9222

  Firefox:
    firefox --remote-debugging-port=6000

Then run this command again.

Alternative: Use our launcher script
  browser-utils launch chrome
```

## Launch Helper Command

Add convenience command to launch browser with debugging:

```bash
browser-utils launch [chrome|firefox|edge|safari]
```

**Implementation**:
- Detect platform
- Find browser executable
- Launch with appropriate debugging flags
- Wait for browser to be ready
- Print connection info

**Example**:
```bash
$ browser-utils launch chrome

Launching Chrome with remote debugging enabled...
✓ Chrome started on port 9222
✓ Ready to accept commands

You can now run:
  browser-utils tabs list
  browser-utils eval "document.title"
```

## Multi-Browser Support

When multiple browsers are running:

```bash
$ browser-utils tabs list

Error: Multiple browsers found with debugging enabled.

Found:
  1. Chrome (port 9222) - 5 tabs
  2. Firefox (port 6000) - 3 tabs
  3. Edge (port 9223) - 2 tabs

Specify which browser:
  browser-utils --port 9222 tabs list
  browser-utils --browser chrome tabs list
```

## Profile Selection

Chrome supports multiple profiles:

```bash
# Launch specific profile with debugging
google-chrome --remote-debugging-port=9222 \
  --profile-directory="Profile 1"
```

**Discovery Consideration**:
Multiple Chrome instances (different profiles) may each have debugging enabled on different ports.

```bash
$ browser-utils discover

Found:
  Chrome - Default (port 9222) - 5 tabs
  Chrome - Work (port 9223) - 3 tabs
  Firefox (port 6000) - 2 tabs
```

## Security Considerations

### Localhost Only

Remote debugging exposes full browser control. Ensure connections are localhost-only:

```rust
fn validate_connection(port: u16) -> Result<()> {
    // Only allow localhost connections
    let url = format!("http://127.0.0.1:{}/json", port);
    // Don't allow 0.0.0.0 or remote addresses
}
```

### Port Binding Check

Verify port is bound to localhost, not 0.0.0.0:

```bash
# Check with netstat/ss
netstat -an | grep 9222

# Should show:
tcp  0  0  127.0.0.1:9222  *  LISTEN

# Not:
tcp  0  0  0.0.0.0:9222  *  LISTEN  # Dangerous!
```

## Future Enhancements

1. **Browser Auto-Relaunch**: Offer to close and relaunch browser with debugging
2. **Session Persistence**: Save session state before relaunch
3. **Browser Extension**: Alternative connection method
4. **Automatic Port Allocation**: Find available port and launch
5. **Docker/Remote Support**: Connect to browsers in containers or remote machines

## Testing Discovery

```bash
# Test discovery with mock browsers
browser-utils discover --test-mode

# Verbose discovery output
browser-utils discover --verbose

# List all potential connection methods
browser-utils discover --all
```
