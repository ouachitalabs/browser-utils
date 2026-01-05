# browser-utils

> A CLI for AI agents to control running browser instances

## Overview

`browser-utils` is a command-line tool that enables AI agents and automation scripts to control **running browser instances**. Unlike browser automation tools that spawn new browsers, browser-utils attaches to your existing browser sessions, giving agents access to your authenticated sessions, cookies, and browsing context.

## The Problem

Current browser automation tools (like Playwright MCP Server) create new, isolated browser instances. This means:
- ❌ No access to your logged-in sessions
- ❌ No access to your cookies
- ❌ No browser extensions
- ❌ Can't interact with your actual browsing tabs

For AI agents helping with real-world tasks, this is a fundamental limitation.

## The Solution

`browser-utils` connects to your **already-running browser** via remote debugging protocols:
- ✅ Access your authenticated sessions (Gmail, GitHub, etc.)
- ✅ Leverage existing cookies and localStorage
- ✅ Work with browser extensions
- ✅ Interact with your actual tabs

## Key Features

### 🎯 Minimal Command Set

Just **three core commands** to accomplish everything:

```bash
browser-utils tabs      # List and focus tabs
browser-utils eval      # Execute JavaScript
browser-utils screenshot # Capture page visuals
```

### 🔍 Self-Documenting

```bash
browser-utils --help    # Complete documentation
```

All functionality discoverable via standard `--help` flags—perfect for AI agents that need context.

### 🔌 Multi-Browser Support

- **Chrome** / **Chromium** / **Edge** (via Chrome DevTools Protocol)
- **Firefox** (via Firefox Remote Protocol)
- **Safari** (planned, via WebDriver)

### 🚀 Zero Configuration

```bash
# Launch browser with debugging
chrome --remote-debugging-port=9222

# Use browser-utils
browser-utils tabs list
browser-utils eval "document.title"
```

## Quick Start

### Installation

```bash
# macOS
brew install browser-utils

# Linux
curl -L https://github.com/user/browser-utils/releases/latest/download/browser-utils-linux -o browser-utils
chmod +x browser-utils
sudo mv browser-utils /usr/local/bin/

# Windows
# Download from releases page
```

### Launch Browser with Debugging

**Chrome (macOS)**:
```bash
/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --remote-debugging-port=9222
```

**Chrome (Linux)**:
```bash
google-chrome --remote-debugging-port=9222
```

**Chrome (Windows)**:
```cmd
"C:\Program Files\Google\Chrome\Application\chrome.exe" --remote-debugging-port=9222
```

**Firefox**:
```bash
firefox --remote-debugging-port=6000
```

### Basic Usage

```bash
# List all open tabs
browser-utils tabs list

# Focus a specific tab
browser-utils tabs focus <tab-id>

# Execute JavaScript
browser-utils eval "document.title"

# Click a button
browser-utils eval "document.querySelector('#submit').click()"

# Scroll the page
browser-utils eval "window.scrollBy(0, 500)"

# Navigate back
browser-utils eval "history.back()"

# Take a screenshot
browser-utils screenshot ./page.png

# Get JSON output (for agents)
browser-utils tabs list --json
```

## Use Cases

### For AI Agents

```bash
# Agent checks Gmail
browser-utils tabs list --json  # Find Gmail tab
browser-utils tabs focus <gmail-tab-id>
browser-utils eval "document.querySelector('.inbox').innerText"

# Agent fills a form
browser-utils eval "
  document.querySelector('#email').value = 'user@example.com';
  document.querySelector('#password').value = 'secret';
  document.querySelector('form').submit();
"

# Agent extracts data
browser-utils eval "
  Array.from(document.querySelectorAll('.product')).map(el => ({
    name: el.querySelector('.name').textContent,
    price: el.querySelector('.price').textContent
  }))
" --json
```

### For Automation Scripts

```bash
#!/bin/bash

# Monitor website changes
while true; do
  browser-utils screenshot ./current.png
  if ! diff ./current.png ./previous.png; then
    echo "Page changed!"
    notify-send "Website updated"
  fi
  cp ./current.png ./previous.png
  sleep 300
done
```

### For Testing

```bash
# Integration test with real browser state
browser-utils eval "location.href = 'http://localhost:3000'"
sleep 2
browser-utils screenshot ./test-screenshot.png
browser-utils eval "document.querySelector('h1').textContent" | grep "Welcome"
```

## Architecture

See detailed documentation:
- **@SPEC.md** - Complete specification
- **@ARCHITECTURE.md** - Technical implementation details
- **@CLI_INTERFACE.md** - Full CLI reference
- **@COMPARISON.md** - vs Playwright MCP Server
- **@DISCOVERY.md** - Browser connection mechanisms
- **@SECURITY.md** - Security considerations
- **@BROWSER_PROTOCOLS.md** - Protocol details

## Command Reference

### `tabs`

Manage browser tabs.

```bash
# List all tabs
browser-utils tabs list
browser-utils tabs list --json

# Focus a tab
browser-utils tabs focus <tab-id>

# Get active tab
browser-utils tabs active

# Close a tab
browser-utils tabs close <tab-id>
```

### `eval`

Execute JavaScript in the active tab.

```bash
# Simple expression
browser-utils eval "document.title"

# Complex interaction
browser-utils eval "document.querySelector('button').click()"

# Return structured data
browser-utils eval "JSON.stringify({title: document.title, url: location.href})"

# Target specific tab
browser-utils eval "document.title" --tab <tab-id>

# Set timeout
browser-utils eval "longRunningOperation()" --timeout 10000
```

### `screenshot`

Capture page screenshot.

```bash
# Save to file
browser-utils screenshot ./page.png

# Full page screenshot
browser-utils screenshot --full-page ./full.png

# Screenshot specific element
browser-utils screenshot --selector "#main-content" ./element.png

# JPEG format
browser-utils screenshot --format jpeg --quality 80 ./page.jpg

# Output to stdout as base64
browser-utils screenshot --base64 > image.txt
```

## Global Options

```bash
--port <port>        # Specify debugging port (default: auto-detect)
--browser <type>     # Filter by browser: chrome, firefox, edge
--json               # Output in JSON format
--verbose            # Verbose logging
--help               # Show help
--version            # Show version
```

## Comparison to Alternatives

| Feature | browser-utils | Playwright MCP | Selenium |
|---------|---------------|----------------|----------|
| Access existing sessions | ✅ | ❌ | ❌ |
| Self-documenting CLI | ✅ | ❌ | ❌ |
| Zero config | ✅ | ❌ | ❌ |
| Single binary | ✅ | ❌ | ❌ |
| Clean state testing | ❌ | ✅ | ✅ |
| High-level API | ❌ | ✅ | ✅ |
| Network interception | ⚠️ | ✅ | ⚠️ |

**Use browser-utils when**: You need access to existing user sessions
**Use Playwright when**: You need clean, reproducible test environments

See **@COMPARISON.md** for detailed analysis.

## Security

⚠️ **Important**: Remote debugging provides **full control** of your browser.

- Only bind to localhost (default behavior)
- Don't expose debugging ports to the network
- Understand that executed JavaScript has full page access
- Review commands before execution

See **@SECURITY.md** for complete security guidelines.

## FAQ

### How does this differ from Playwright?

Playwright spawns new browser instances. `browser-utils` attaches to your existing browser, giving access to your authenticated sessions.

### Do I need to restart my browser?

Yes, you need to launch your browser with the `--remote-debugging-port` flag. See **@DISCOVERY.md** for details.

### Can I use this with headless browsers?

Yes, but the main value is accessing existing GUI browser sessions. For headless automation, Playwright may be better.

### Is this secure?

Remote debugging is powerful and should be used carefully. Only localhost connections are allowed. See **@SECURITY.md**.

### Which browsers are supported?

Chrome, Edge, and Firefox are fully supported. Safari support is planned.

### Can multiple tools connect to the same browser?

Yes, multiple clients can connect to the same debugging port.

## Roadmap

### Phase 1 (MVP)
- ✅ Chrome/CDP support
- ✅ Core commands (tabs, eval, screenshot)
- ✅ Basic CLI interface

### Phase 2
- ⬜ Firefox support
- ⬜ Full-page screenshots
- ⬜ Element screenshots
- ⬜ Tab close command

### Phase 3
- ⬜ Console streaming
- ⬜ Edge/Safari support
- ⬜ Daemon mode (persistent connections)

### Phase 4
- ⬜ Browser auto-relaunch helper
- ⬜ Advanced filtering
- ⬜ Network monitoring

## Contributing

Contributions welcome! See **CONTRIBUTING.md** for guidelines.

## License

MIT License - see **LICENSE** for details.

## Links

- **Documentation**: [Full Spec](./SPEC.md)
- **GitHub**: https://github.com/user/browser-utils
- **Issues**: https://github.com/user/browser-utils/issues
- **Discord**: https://discord.gg/browser-utils

## Acknowledgments

- Chrome DevTools Protocol team
- Firefox Remote Protocol team
- Puppeteer project (inspiration)
- MCP community (for highlighting the need)

---

**Built for AI agents, by humans who care about making agents more useful.** 🤖
