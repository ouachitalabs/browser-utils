# CLI Interface Specification

## Design Principles

1. **Self-Documenting**: All functionality discoverable via `--help`
2. **Agent-Friendly**: Structured output formats (JSON option)
3. **Human-Friendly**: Readable default output
4. **Composable**: Commands work well with pipes and scripts
5. **Minimal**: Fewest commands necessary to achieve all capabilities

## Global Options

Available for all commands:

```bash
--port <port>        # Specify debugging port (default: auto-detect)
--browser <type>     # Filter by browser type: chrome, firefox, edge, safari
--json               # Output in JSON format
--tab <id>           # Specify tab ID (where applicable)
--help               # Show help
--version            # Show version
--verbose            # Verbose output
```

## Command Reference

### Root Command

```bash
browser-utils --help
```

**Output**:
```
browser-utils - Control running browser instances

USAGE:
    browser-utils [OPTIONS] <COMMAND>

OPTIONS:
    --port <port>        Debugging port (default: auto-detect)
    --browser <type>     Browser type: chrome, firefox, edge, safari
    --json               Output in JSON format
    --verbose            Verbose logging
    --version            Show version
    --help               Show this help

COMMANDS:
    tabs          List and focus browser tabs
    eval          Execute JavaScript in active tab
    screenshot    Capture page screenshot
    console       Stream console output (future)
    help          Show help for a command

EXAMPLES:
    # List all tabs
    browser-utils tabs list

    # Focus tab by ID
    browser-utils tabs focus abc123

    # Click a button
    browser-utils eval "document.querySelector('#submit').click()"

    # Take screenshot
    browser-utils screenshot ./page.png

    # Chain commands
    browser-utils eval "window.scrollTo(0, document.body.scrollHeight)"
    browser-utils screenshot ./bottom.png

For more info on a command: browser-utils help <command>
```

---

### Command: `tabs`

Manage browser tabs (list, focus, close).

#### Subcommand: `tabs list`

List all open tabs.

```bash
browser-utils tabs list [OPTIONS]
```

**Options**:
- `--json`: Output as JSON array

**Output (human-readable)**:
```
ID        TITLE                           URL
abc123    GitHub - Home                   https://github.com
def456    Google                          https://google.com
ghi789    Documentation                   https://example.com/docs
```

**Output (JSON)**:
```json
[
  {
    "id": "abc123",
    "title": "GitHub - Home",
    "url": "https://github.com",
    "active": true
  },
  {
    "id": "def456",
    "title": "Google",
    "url": "https://google.com",
    "active": false
  }
]
```

**Exit Codes**:
- 0: Success
- 1: No browser found
- 2: Connection error

#### Subcommand: `tabs focus`

Switch to a specific tab.

```bash
browser-utils tabs focus <TAB_ID>
```

**Arguments**:
- `<TAB_ID>`: Tab identifier from `tabs list`

**Output**:
```
Focused tab: GitHub - Home
```

**Output (JSON)**:
```json
{
  "success": true,
  "tab_id": "abc123",
  "title": "GitHub - Home"
}
```

**Exit Codes**:
- 0: Success
- 1: Tab not found
- 2: Connection error

#### Subcommand: `tabs close`

Close a specific tab.

```bash
browser-utils tabs close <TAB_ID>
```

**Arguments**:
- `<TAB_ID>`: Tab identifier from `tabs list`

**Output**:
```
Closed tab: abc123
```

**Exit Codes**:
- 0: Success
- 1: Tab not found

#### Subcommand: `tabs active`

Get currently active tab.

```bash
browser-utils tabs active
```

**Output**:
```
ID: abc123
Title: GitHub - Home
URL: https://github.com
```

**Output (JSON)**:
```json
{
  "id": "abc123",
  "title": "GitHub - Home",
  "url": "https://github.com",
  "active": true
}
```

---

### Command: `eval`

Execute JavaScript in the active tab (or specified tab).

```bash
browser-utils eval [OPTIONS] <JAVASCRIPT>
```

**Arguments**:
- `<JAVASCRIPT>`: JavaScript code to execute

**Options**:
- `--tab <id>`: Execute in specific tab
- `--json`: Output result as JSON
- `--await`: Await promise resolution (default: true)
- `--timeout <ms>`: Execution timeout in milliseconds (default: 5000)

**Examples**:

```bash
# Get page title
browser-utils eval "document.title"

# Click button
browser-utils eval "document.querySelector('#submit').click()"

# Scroll down
browser-utils eval "window.scrollBy(0, 500)"

# Get element text
browser-utils eval "document.querySelector('h1').textContent"

# Navigate back
browser-utils eval "history.back()"

# Complex interaction
browser-utils eval "
  const input = document.querySelector('#search');
  input.value = 'test query';
  input.dispatchEvent(new Event('input', { bubbles: true }));
"

# Return structured data
browser-utils eval "JSON.stringify({ title: document.title, url: location.href })"
```

**Output (simple value)**:
```
GitHub - Home
```

**Output (JSON)**:
```json
{
  "result": "GitHub - Home",
  "type": "string",
  "success": true
}
```

**Error Output**:
```
Error: ReferenceError: nonexistent is not defined
  at <anonymous>:1:1
```

**Error Output (JSON)**:
```json
{
  "success": false,
  "error": {
    "message": "ReferenceError: nonexistent is not defined",
    "stack": "  at <anonymous>:1:1"
  }
}
```

**Exit Codes**:
- 0: Success
- 1: JavaScript execution error
- 2: Connection error
- 3: Timeout

**Implementation Notes**:
- Use `Runtime.evaluate` CDP method
- Set `awaitPromise: true` by default
- Capture exceptions and return as errors
- Support both expression and statement execution

---

### Command: `screenshot`

Capture screenshot of current page.

```bash
browser-utils screenshot [OPTIONS] [PATH]
```

**Arguments**:
- `[PATH]`: Output file path (default: stdout as base64 if not specified)

**Options**:
- `--tab <id>`: Screenshot specific tab
- `--full-page`: Capture full page (not just viewport)
- `--selector <css>`: Screenshot specific element
- `--format <fmt>`: Output format: png, jpeg (default: png)
- `--quality <n>`: JPEG quality 0-100 (default: 90)
- `--base64`: Output as base64 to stdout

**Examples**:

```bash
# Save to file
browser-utils screenshot ./page.png

# Full page screenshot
browser-utils screenshot --full-page ./full-page.png

# Screenshot specific element
browser-utils screenshot --selector "#main-content" ./element.png

# Output to stdout (for piping)
browser-utils screenshot --base64

# JPEG with quality
browser-utils screenshot --format jpeg --quality 80 ./page.jpg
```

**Output (file)**:
```
Screenshot saved to ./page.png (1920x1080, 245KB)
```

**Output (JSON)**:
```json
{
  "success": true,
  "path": "./page.png",
  "width": 1920,
  "height": 1080,
  "size": 250880
}
```

**Output (base64 to stdout)**:
```
iVBORw0KGgoAAAANSUhEUgAAA...
```

**Exit Codes**:
- 0: Success
- 1: File write error
- 2: Connection error
- 3: Selector not found

**Implementation Notes**:
- Use `Page.captureScreenshot` CDP method
- For `--full-page`, use `captureBeyondViewport: true`
- For `--selector`, first evaluate selector bounds, then clip screenshot

---

### Command: `console` (Future Enhancement)

Stream console output from active tab.

```bash
browser-utils console [OPTIONS]
```

**Options**:
- `--follow`: Continue streaming (like `tail -f`)
- `--level <level>`: Filter by level: log, warn, error, info, debug
- `--clear`: Clear console first

**Output**:
```
[LOG] Page loaded
[WARN] Deprecated API used
[ERROR] Failed to fetch: https://api.example.com
```

---

## Agent Usage Patterns

### Pattern 1: Discovery

```bash
# Agent starts by understanding context
browser-utils tabs list --json

# Parse JSON to find relevant tab
# Focus the right tab
browser-utils tabs focus <id>
```

### Pattern 2: Interaction

```bash
# Locate element
browser-utils eval "document.querySelector('#login-button') !== null"

# Interact if found
browser-utils eval "document.querySelector('#login-button').click()"

# Verify result
browser-utils screenshot ./after-click.png
```

### Pattern 3: Data Extraction

```bash
# Extract structured data
browser-utils eval "
  Array.from(document.querySelectorAll('.product')).map(el => ({
    name: el.querySelector('.name').textContent,
    price: el.querySelector('.price').textContent
  }))
" --json

# Returns JSON array of products
```

### Pattern 4: Navigation

```bash
# Navigate to URL
browser-utils eval "location.href = 'https://example.com'"

# Wait for navigation
sleep 2

# Or wait via JavaScript
browser-utils eval "
  new Promise(resolve => {
    if (document.readyState === 'complete') resolve();
    else window.addEventListener('load', resolve);
  })
"
```

### Pattern 5: Form Filling

```bash
# Fill form
browser-utils eval "
  document.querySelector('#email').value = 'user@example.com';
  document.querySelector('#password').value = 'secret';
  document.querySelector('#submit').click();
"
```

## Output Format Specification

### JSON Output Schema

All commands support `--json` flag. Schema:

```typescript
// Success response
{
  "success": true,
  "result": any,           // Command-specific result
  "metadata": {            // Optional metadata
    "timestamp": string,
    "duration_ms": number,
    "tab_id": string
  }
}

// Error response
{
  "success": false,
  "error": {
    "code": string,         // Error code
    "message": string,      // Human-readable message
    "details": any          // Additional context
  }
}
```

### Exit Code Convention

- **0**: Success
- **1**: Command-specific error (tab not found, eval error, etc.)
- **2**: Connection error (can't reach browser)
- **3**: Timeout
- **4**: Invalid arguments
- **5**: Browser not found

## Help System

### Command Help

```bash
browser-utils help eval
```

Outputs detailed help for `eval` command.

### Examples Help

```bash
browser-utils examples
```

Outputs common usage examples.

### Version Info

```bash
browser-utils --version
```

Output:
```
browser-utils 0.1.0
Chrome DevTools Protocol: supported
Firefox Remote Protocol: supported
```

## Extensibility

### Environment Variables

```bash
BROWSER_UTILS_PORT=9222          # Default port
BROWSER_UTILS_BROWSER=chrome     # Default browser type
BROWSER_UTILS_TIMEOUT=10000      # Default timeout (ms)
BROWSER_UTILS_JSON=true          # Always output JSON
```

### Configuration File (Future)

`~/.browser-utils/config.toml`:

```toml
[defaults]
port = 9222
browser = "chrome"
timeout = 10000
json_output = false

[browsers.chrome]
executable = "/usr/bin/google-chrome"
default_port = 9222

[browsers.firefox]
executable = "/usr/bin/firefox"
default_port = 6000
```

## Comparison to MCP Server

| Feature | Playwright MCP | browser-utils CLI |
|---------|----------------|-------------------|
| Discovery | Query MCP server | `--help` |
| Session | New browser instance | Attach to running |
| Cookies | Clean state | User's existing cookies |
| Architecture | MCP server process | Direct CLI invocation |
| Overhead | MCP protocol layer | Direct WebSocket |
| Documentation | MCP tools list | Man-page style help |
| Scriptability | MCP client required | Standard shell pipes |
| Multi-browser | Playwright API | Native protocols |

## Implementation Priority

### Phase 1 (MVP)
- `tabs list`
- `tabs focus`
- `eval`
- `screenshot` (basic)
- Chrome/CDP only

### Phase 2
- `tabs close`
- `tabs active`
- `screenshot --full-page`
- `screenshot --selector`
- Firefox support

### Phase 3
- `console` command
- Edge support
- Safari support
- Configuration file

### Phase 4
- Daemon mode
- Advanced filtering
- Performance optimization
