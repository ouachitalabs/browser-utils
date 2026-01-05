# Security Considerations

## Overview

Remote debugging protocols provide **complete control** over a browser instance. This power creates significant security risks that must be understood and mitigated.

## Threat Model

### Attack Scenarios

1. **Local Privilege Escalation**
   - Attacker gains access to user's local machine
   - Discovers browser with debugging enabled
   - Connects to debugging port
   - Steals cookies, sessions, credentials

2. **Network-Based Attacks**
   - Browser launched with `--remote-debugging-port=0.0.0.0:9222` (bound to all interfaces)
   - Attacker on same network connects to debugging port
   - Full remote control of browser

3. **Malicious JavaScript Injection**
   - Attacker tricks user into running malicious `eval` command
   - Exfiltrates data from authenticated sessions
   - Modifies page behavior

4. **Session Hijacking**
   - Attacker uses `eval` to steal cookies
   - Example: `document.cookie` exposes all cookies
   - Includes HttpOnly cookies via document access

5. **Cross-Session Attacks**
   - Tool connects to wrong browser instance
   - Agent inadvertently accesses sensitive tabs
   - Data leakage between contexts

## Chrome DevTools Protocol Security

### Design Assumptions

CDP was designed for **local developer use**, not production security:
- No authentication by default
- No encryption
- Full access to all browser capabilities
- Assumes localhost = trusted

### Known Security Implications

1. **Full JavaScript Execution**
   ```javascript
   // Attacker can run ANY JavaScript
   Runtime.evaluate({ expression: "document.cookie" })
   ```

2. **Network Interception**
   ```javascript
   // Can intercept/modify all network requests
   Network.setRequestInterception({ patterns: [{urlPattern: "*"}] })
   ```

3. **Cookie/Storage Access**
   ```javascript
   // Read all cookies (including HttpOnly)
   Network.getCookies()

   // Read localStorage/sessionStorage
   Runtime.evaluate({ expression: "localStorage" })
   ```

4. **Credential Access**
   ```javascript
   // Can read credentials from password managers
   Runtime.evaluate({
     expression: "document.querySelector('input[type=password]').value"
   })
   ```

## Mitigation Strategies

### 1. Localhost-Only Binding

**Always bind to localhost, never 0.0.0.0**

**Good**:
```bash
chrome --remote-debugging-port=9222  # Binds to 127.0.0.1 by default
```

**Bad**:
```bash
chrome --remote-debugging-address=0.0.0.0 --remote-debugging-port=9222
```

**Validation in Tool**:
```rust
fn validate_connection_security(url: &str) -> Result<()> {
    let parsed = Url::parse(url)?;

    // Only allow localhost connections
    match parsed.host_str() {
        Some("127.0.0.1") | Some("localhost") | Some("::1") => Ok(()),
        Some(host) => Err(SecurityError::NonLocalhostConnection(host.to_string())),
        None => Err(SecurityError::InvalidUrl),
    }
}
```

### 2. Connection Verification

**Verify we're connecting to expected browser**

```rust
async fn verify_browser_identity(conn: &Connection) -> Result<()> {
    // Get browser version info
    let version = conn.send_command("Browser.getVersion", json!({})).await?;

    // Check if it matches expected browser
    // Log connection details for audit
    log::info!("Connected to {}", version.product);

    // Optional: Require user confirmation for first connection
    if is_first_connection(&version) {
        prompt_user_confirmation(&version)?;
    }

    Ok(())
}
```

### 3. Command Whitelisting (Optional)

For high-security environments, restrict allowed CDP commands:

```rust
const ALLOWED_COMMANDS: &[&str] = &[
    "Runtime.evaluate",
    "Page.captureScreenshot",
    "Target.getTargets",
    "Target.activateTarget",
];

fn validate_command(method: &str) -> Result<()> {
    if !ALLOWED_COMMANDS.contains(&method) {
        return Err(SecurityError::CommandNotAllowed(method.to_string()));
    }
    Ok(())
}
```

### 4. JavaScript Sandboxing

**Validate JavaScript before execution** (basic checks):

```rust
fn validate_javascript(code: &str) -> Result<()> {
    // Block obvious credential theft
    let dangerous_patterns = [
        r"document\.cookie",
        r"localStorage",
        r"sessionStorage",
        r"type\s*=\s*['\"]password['\"]",
    ];

    for pattern in dangerous_patterns {
        if Regex::new(pattern)?.is_match(code) {
            log::warn!("Potentially dangerous JS: {}", code);
            // Either block or require confirmation
            return Err(SecurityError::DangerousJavaScript(pattern.to_string()));
        }
    }

    Ok(())
}
```

**Note**: This is security theater; sophisticated attacks can bypass regex patterns. Real protection comes from:
- User awareness
- Audit logging
- Principle of least privilege

### 5. Audit Logging

**Log all commands for security review**:

```rust
fn log_command(command: &Command) {
    // Log to secure file
    let entry = AuditLogEntry {
        timestamp: Utc::now(),
        command: command.method.clone(),
        params: command.params.clone(),
        user: std::env::var("USER").ok(),
        pid: std::process::id(),
    };

    append_to_audit_log(&entry);
}
```

**Log Location**: `~/.browser-utils/audit.log`

**Log Format**:
```json
{"timestamp":"2025-01-05T10:30:00Z","command":"Runtime.evaluate","params":{"expression":"document.title"},"user":"alice","pid":12345}
```

### 6. Read-Only Mode

**Optional flag to restrict to read-only operations**:

```bash
browser-utils --read-only eval "document.title"  # OK
browser-utils --read-only eval "document.querySelector('button').click()"  # BLOCKED
```

Detect mutations:
```rust
fn is_readonly_safe(js: &str) -> bool {
    // Simple heuristic: check for assignment, method calls that mutate
    !js.contains('=') && !js.contains("click") && !js.contains("submit")
    // More sophisticated: parse AST and check for side effects
}
```

### 7. User Confirmation for Sensitive Actions

**Prompt for confirmation on dangerous operations**:

```rust
async fn eval_with_confirmation(code: &str) -> Result<Value> {
    if is_sensitive(code) {
        println!("About to execute: {}", code);
        println!("This may access sensitive data. Continue? (y/N)");

        let mut input = String::new();
        std::io::stdin().read_line(&mut input)?;

        if input.trim().to_lowercase() != "y" {
            return Err(Error::UserCancelled);
        }
    }

    execute(code).await
}

fn is_sensitive(code: &str) -> bool {
    code.contains("cookie") ||
    code.contains("localStorage") ||
    code.contains("password")
}
```

## Agent-Specific Risks

### Risk: Unintended Data Exfiltration

Agent may inadvertently extract sensitive data:

```javascript
// Agent trying to debug, but exposes PII
browser-utils eval "document.body.innerText"
// Might contain SSN, credit cards, etc.
```

**Mitigation**:
- Agent prompts should warn about sensitive data
- Tool could redact common patterns (SSN, credit cards) from output
- User awareness training

### Risk: Cross-Tab Data Leakage

Agent switches to wrong tab:

```bash
browser-utils tabs list
# Shows: Gmail, Banking, Work Document

browser-utils tabs focus 2  # Intended: Work Document
browser-utils eval "document.body.innerText"  # Accidentally on Banking tab
```

**Mitigation**:
- Always verify active tab before sensitive operations
- `tabs active` command to confirm context
- Require explicit tab IDs for sensitive commands

### Risk: Persistent Modifications

Agent makes persistent changes:

```javascript
// Sets cookie that persists
browser-utils eval "document.cookie = 'tracking=true'"

// Modifies localStorage
browser-utils eval "localStorage.setItem('modified', 'true')"
```

**Mitigation**:
- Document that browser state changes are persistent
- Provide `--dry-run` mode for testing
- Consider snapshot/restore functionality

## Network Security

### Firewall Rules

**Block remote debugging ports from external access**:

```bash
# Linux (iptables)
iptables -A INPUT -p tcp --dport 9222 -i lo -j ACCEPT
iptables -A INPUT -p tcp --dport 9222 -j DROP

# macOS (pf)
block drop in proto tcp from any to any port 9222
pass in proto tcp from 127.0.0.1 to any port 9222

# Windows (netsh)
netsh advfirewall firewall add rule name="Block CDP" ^
  dir=in action=block protocol=TCP localport=9222
```

**Tool could verify firewall rules**:
```bash
browser-utils security check
# Verifies:
# - Port bound to localhost
# - Firewall rules in place
# - No remote connections active
```

### TLS/Authentication (Future)

CDP doesn't support TLS/auth natively, but could add proxy layer:

```
browser-utils (client)
    ↓ TLS + auth token
browser-utils-proxy (localhost:9223)
    ↓ Plain CDP
Chrome (localhost:9222)
```

## User Education

### Security Warnings

Show warnings on first run:

```
⚠️  SECURITY NOTICE ⚠️

Remote debugging provides FULL control of your browser:
- Access to all cookies and sessions
- Ability to execute arbitrary JavaScript
- Access to all browsing data

Only use in trusted environments.
Only run commands you understand.

For more info: browser-utils security --help

Type 'I UNDERSTAND' to continue:
```

### Documentation

Provide clear security documentation:

```bash
browser-utils security docs
# Opens: https://github.com/user/browser-utils/blob/main/SECURITY.md
```

## Compliance Considerations

### GDPR / Privacy

Using this tool on browsers with user data may have privacy implications:
- Logs may contain PII
- Screenshots may contain sensitive info
- Agents may inadvertently process personal data

**Recommendations**:
- Document in privacy policy
- Provide opt-out mechanism
- Implement data minimization
- Auto-expire audit logs

### Enterprise Environments

Corporate environments may prohibit remote debugging:
- Security policies may block it
- DLP tools may detect/block
- Audit requirements

**Recommendations**:
- Provide enterprise-friendly config
- Integration with corporate audit systems
- Support for security policies

## Incident Response

### Detecting Compromise

Signs of unauthorized access:
- Unexpected browser debugging enabled
- Unknown processes connected to debug port
- Audit logs show unfamiliar commands

**Detection Script**:
```bash
#!/bin/bash
# Check for suspicious debugging activity

netstat -an | grep :9222 | grep ESTABLISHED
# Shows active connections to debugging port

lsof -i :9222
# Shows processes using port 9222
```

### Response Procedure

If compromise suspected:
1. Close browser immediately
2. Check audit logs: `~/.browser-utils/audit.log`
3. Review active sessions in services
4. Rotate credentials for accessed sites
5. Scan for malware

## Secure Defaults

Tool should ship with secure defaults:
- Localhost-only connections
- Audit logging enabled
- No remote connections
- Require explicit `--allow-dangerous` for risky operations
- Security warnings enabled

**Override for advanced users**:
```bash
# Disable safety checks (not recommended)
browser-utils --no-safety-checks eval "dangerous.code()"
```

## Code Signing and Distribution

### Binary Integrity

- Sign releases with GPG
- Publish checksums
- Use package managers with verification (brew, apt, chocolatey)

### Supply Chain Security

- Pin dependencies
- Audit dependencies for vulnerabilities
- Use Dependabot/Renovate for updates
- SBOM (Software Bill of Materials)

## Security Testing

### Penetration Testing

Test scenarios:
1. Attempt remote connection from another machine
2. Try to access browser from unprivileged user
3. Inject malicious JavaScript
4. Attempt to bypass validation checks

### Fuzzing

Fuzz inputs:
- JavaScript expressions
- Tab IDs
- File paths (screenshot)
- Port numbers

### Security Audits

Regular audits of:
- Dependency vulnerabilities
- Code for injection vulnerabilities
- Permission model
- Cryptographic usage (if any)

## Responsible Disclosure

If security issues found:
- Email: security@browser-utils.dev
- GPG key: [key ID]
- Response SLA: 48 hours
- Fix SLA: 7 days for critical, 30 days for moderate

## References

- [Chrome DevTools Protocol Security](https://chromedevtools.github.io/devtools-protocol/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [CWE-94: Improper Control of Generation of Code](https://cwe.mitre.org/data/definitions/94.html)
- [Browser Security Handbook](https://code.google.com/archive/p/browsersec/)
