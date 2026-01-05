# Examples and Use Cases

## Overview

Real-world examples demonstrating how AI agents and users can leverage browser-utils effectively.

---

## Agent Use Cases

### Example 1: Check Email

**User Request**: "Check if I have any unread emails in Gmail"

**Agent Workflow**:

```bash
# Step 1: Find Gmail tab
browser-utils tabs list --json
# Response: [{"id": "abc123", "title": "Inbox (3) - Gmail", "url": "https://mail.google.com/..."}]

# Step 2: Focus Gmail tab
browser-utils tabs focus abc123

# Step 3: Extract unread count
browser-utils eval "
  const unreadElements = document.querySelectorAll('.zA.zE');
  Array.from(unreadElements).slice(0, 5).map(el => ({
    sender: el.querySelector('.yW span').textContent,
    subject: el.querySelector('.y6 span').textContent
  }))
" --json

# Response: [
#   {"sender": "John Doe", "subject": "Meeting tomorrow"},
#   {"sender": "Jane Smith", "subject": "Project update"}
# ]
```

**Agent Response**: "You have 3 unread emails. The most recent are from John Doe about 'Meeting tomorrow' and Jane Smith about 'Project update'."

---

### Example 2: Fill Out Form

**User Request**: "Fill out the contact form on example.com with my details"

**Agent Workflow**:

```bash
# Step 1: Find or navigate to page
browser-utils tabs list --json | jq -r '.[] | select(.url | contains("example.com")) | .id'
# If not found, navigate:
browser-utils eval "location.href = 'https://example.com/contact'"

# Wait a moment for navigation
sleep 2

# Step 2: Fill form
browser-utils eval "
  document.querySelector('input[name=name]').value = 'John Doe';
  document.querySelector('input[name=email]').value = 'john@example.com';
  document.querySelector('textarea[name=message]').value = 'Hello, I am interested in your services.';
"

# Step 3: Verify form is filled
browser-utils screenshot ./form-filled.png

# Step 4: Submit (with user confirmation)
# Agent asks user: "Form is filled. Should I submit?"
# If user confirms:
browser-utils eval "document.querySelector('form').submit()"
```

---

### Example 3: Extract Structured Data

**User Request**: "Get the prices of all products on this e-commerce page"

**Agent Workflow**:

```bash
# Extract product data
browser-utils eval "
  Array.from(document.querySelectorAll('.product-card')).map(card => ({
    name: card.querySelector('.product-name')?.textContent.trim(),
    price: card.querySelector('.product-price')?.textContent.trim(),
    inStock: !card.querySelector('.out-of-stock'),
    imageUrl: card.querySelector('img')?.src
  }))
" --json

# Response:
# [
#   {"name": "Widget A", "price": "$29.99", "inStock": true, "imageUrl": "https://..."},
#   {"name": "Widget B", "price": "$39.99", "inStock": false, "imageUrl": "https://..."}
# ]
```

**Agent Response**: "I found 2 products: Widget A ($29.99, in stock) and Widget B ($39.99, out of stock)."

---

### Example 4: Monitor Page Changes

**User Request**: "Let me know when this product comes back in stock"

**Agent Workflow**:

```bash
#!/bin/bash
# Script agent would run in background

while true; do
  # Check stock status
  in_stock=$(browser-utils eval "
    !document.querySelector('.out-of-stock')
  ")

  if [ "$in_stock" = "true" ]; then
    # Notify user
    notify-send "Product Back in Stock!" "The item you're watching is now available."
    break
  fi

  # Wait 5 minutes before checking again
  sleep 300
done
```

---

### Example 5: Multi-Tab Research

**User Request**: "Compare the features listed on these three product pages"

**Agent Workflow**:

```bash
# Get all tabs
tabs=$(browser-utils tabs list --json)

# Identify product tabs
product_tabs=$(echo "$tabs" | jq -r '.[] | select(.url | contains("product")) | .id')

# Extract features from each tab
for tab_id in $product_tabs; do
  browser-utils tabs focus "$tab_id"

  features=$(browser-utils eval "
    Array.from(document.querySelectorAll('.feature-list li')).map(li => li.textContent.trim())
  " --json)

  url=$(echo "$tabs" | jq -r ".[] | select(.id == \"$tab_id\") | .url")

  echo "{\"url\": \"$url\", \"features\": $features}"
done
```

**Agent compiles and compares features across products.**

---

## Developer Use Cases

### Example 6: Automated Testing

```bash
#!/bin/bash
# test-checkout-flow.sh

set -e

# Navigate to store
browser-utils eval "location.href = 'http://localhost:3000'"
sleep 2

# Add item to cart
browser-utils eval "document.querySelector('.add-to-cart').click()"
sleep 1

# Screenshot cart
browser-utils screenshot ./test-screenshots/cart.png

# Verify cart count
cart_count=$(browser-utils eval "document.querySelector('.cart-count').textContent")
if [ "$cart_count" != "1" ]; then
  echo "Test failed: Expected cart count 1, got $cart_count"
  exit 1
fi

# Proceed to checkout
browser-utils eval "document.querySelector('.checkout-button').click()"
sleep 2

# Screenshot checkout page
browser-utils screenshot ./test-screenshots/checkout.png

# Fill shipping info
browser-utils eval "
  document.querySelector('#name').value = 'Test User';
  document.querySelector('#address').value = '123 Test St';
  document.querySelector('#city').value = 'Testville';
"

# Screenshot filled form
browser-utils screenshot ./test-screenshots/checkout-filled.png

echo "✓ Checkout flow test passed"
```

---

### Example 7: Debug Session Recording

```bash
#!/bin/bash
# record-session.sh
# Records screenshots at intervals for debugging

mkdir -p debug-session
timestamp=$(date +%s)

for i in {1..10}; do
  browser-utils screenshot "./debug-session/${timestamp}-${i}.png"

  # Also save page state
  browser-utils eval "({
    url: location.href,
    title: document.title,
    scrollY: window.scrollY
  })" --json > "./debug-session/${timestamp}-${i}.json"

  sleep 5
done

echo "Recorded 10 screenshots to debug-session/"
```

---

### Example 8: Performance Monitoring

```bash
#!/bin/bash
# Monitor page performance

browser-utils eval "
  performance.getEntriesByType('navigation')[0]
" --json | jq '{
  loadTime: .loadEventEnd,
  domContentLoaded: .domContentLoadedEventEnd,
  transferSize: .transferSize
}'
```

---

## Power User Scripts

### Example 9: Bulk Tab Management

```bash
#!/bin/bash
# close-old-tabs.sh
# Close tabs older than 1 hour

tabs=$(browser-utils tabs list --json)

echo "$tabs" | jq -r '.[] | select(.title | contains("YouTube")) | .id' | while read tab_id; do
  echo "Closing YouTube tab: $tab_id"
  browser-utils tabs close "$tab_id"
done
```

---

### Example 10: Export Browser State

```bash
#!/bin/bash
# export-state.sh
# Export current browser state for backup

mkdir -p browser-backup

# Get all tabs
browser-utils tabs list --json > browser-backup/tabs.json

# Screenshot each tab
cat browser-backup/tabs.json | jq -r '.[].id' | while read tab_id; do
  browser-utils screenshot "browser-backup/tab-${tab_id}.png" --tab "$tab_id"
done

# Export cookies (via JS)
browser-utils eval "document.cookie" > browser-backup/cookies.txt

echo "Browser state exported to browser-backup/"
```

---

### Example 11: Dark Mode Toggle

```bash
#!/bin/bash
# toggle-dark-mode.sh

browser-utils eval "
  // Toggle dark mode class
  document.body.classList.toggle('dark-mode');

  // Persist preference
  localStorage.setItem('darkMode', document.body.classList.contains('dark-mode'));
"

echo "Dark mode toggled"
```

---

## Integration Examples

### Example 12: Slack Bot Integration

```python
# slack_bot.py
import subprocess
import json
from slack_sdk import WebClient

client = WebClient(token="xoxb-...")

@bot.command("/check-email")
def check_email(ack, say):
    ack()

    # Run browser-utils to check email
    result = subprocess.run(
        ["browser-utils", "eval", """
            Array.from(document.querySelectorAll('.zA.zE')).length
        """],
        capture_output=True,
        text=True
    )

    count = int(result.stdout.strip())
    say(f"You have {count} unread emails")
```

---

### Example 13: Cron Job Monitoring

```bash
# /etc/cron.hourly/check-website
#!/bin/bash

# Check if website is up and showing expected content
browser-utils eval "location.href = 'https://mywebsite.com'"
sleep 3

title=$(browser-utils eval "document.title")

if [[ "$title" != *"Expected Title"* ]]; then
  echo "Website title changed! Current: $title" | mail -s "Website Alert" admin@example.com
fi
```

---

### Example 14: CI/CD Integration

```yaml
# .github/workflows/e2e-test.yml
name: E2E Tests

on: [push]

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v2

      - name: Start app
        run: npm start &

      - name: Install browser-utils
        run: |
          curl -L https://github.com/user/browser-utils/releases/latest/download/browser-utils-linux -o browser-utils
          chmod +x browser-utils
          sudo mv browser-utils /usr/local/bin/

      - name: Start Chrome with debugging
        run: |
          google-chrome --headless --remote-debugging-port=9222 --no-sandbox &
          sleep 3

      - name: Run E2E tests
        run: |
          ./test/e2e-tests.sh

      - name: Upload screenshots
        if: failure()
        uses: actions/upload-artifact@v2
        with:
          name: screenshots
          path: test-screenshots/
```

---

## Advanced JavaScript Examples

### Example 15: Wait for Element

```bash
# Wait for dynamic content to load
browser-utils eval "
  new Promise(resolve => {
    const check = () => {
      const element = document.querySelector('.dynamic-content');
      if (element && element.textContent.trim() !== '') {
        resolve(element.textContent);
      } else {
        setTimeout(check, 100);
      }
    };
    check();
  })
"
```

---

### Example 16: Infinite Scroll

```bash
# Scroll to bottom and load all content
browser-utils eval "
  async function scrollToBottom() {
    let lastHeight = document.body.scrollHeight;

    while (true) {
      window.scrollTo(0, document.body.scrollHeight);
      await new Promise(resolve => setTimeout(resolve, 1000));

      let newHeight = document.body.scrollHeight;
      if (newHeight === lastHeight) break;
      lastHeight = newHeight;
    }

    return 'Scrolled to bottom';
  }

  scrollToBottom()
"
```

---

### Example 17: Form Validation Check

```bash
# Check if form is valid before submitting
browser-utils eval "
  const form = document.querySelector('form');
  const isValid = form.checkValidity();

  if (!isValid) {
    // Find invalid fields
    const invalidFields = Array.from(form.querySelectorAll(':invalid')).map(field => ({
      name: field.name,
      validity: field.validationMessage
    }));

    throw new Error('Form invalid: ' + JSON.stringify(invalidFields));
  }

  'Form is valid'
"
```

---

### Example 18: Network Request Monitoring

```bash
# Monitor fetch requests (requires injecting early)
browser-utils eval "
  const originalFetch = window.fetch;
  const requests = [];

  window.fetch = function(...args) {
    requests.push({
      url: args[0],
      timestamp: Date.now()
    });
    return originalFetch.apply(this, args);
  };

  // Store in window for later retrieval
  window._requestLog = requests;
  'Fetch monitoring enabled'
"

# Later, retrieve logs
browser-utils eval "window._requestLog"
```

---

## Troubleshooting Examples

### Example 19: Debug Element Selector

```bash
# Find why selector isn't working
browser-utils eval "
  const selector = '.my-button';
  const element = document.querySelector(selector);

  if (!element) {
    // Try to find similar elements
    const similar = Array.from(document.querySelectorAll('button')).map(btn => ({
      class: btn.className,
      id: btn.id,
      text: btn.textContent.trim().substring(0, 30)
    }));

    console.log('Element not found. Similar elements:', similar);
    throw new Error('Selector not found: ' + selector);
  }

  'Element found'
"
```

---

### Example 20: Capture Console Errors

```bash
# Inject error listener and wait for errors
browser-utils eval "
  window._errors = [];

  window.addEventListener('error', (e) => {
    window._errors.push({
      message: e.message,
      filename: e.filename,
      lineno: e.lineno
    });
  });

  'Error listener installed'
"

# Later, check for errors
browser-utils eval "window._errors" --json
```

---

## Tips and Tricks

### Tip 1: JSON Parsing in Shell

```bash
# Extract specific field from JSON output
title=$(browser-utils tabs active --json | jq -r '.title')

# Filter tabs by URL pattern
gmail_tabs=$(browser-utils tabs list --json | jq -r '.[] | select(.url | contains("gmail")) | .id')
```

### Tip 2: Error Handling in Scripts

```bash
# Robust error handling
if ! output=$(browser-utils eval "document.title" 2>&1); then
  echo "Error: $output"
  exit 1
fi

echo "Success: $output"
```

### Tip 3: Composing Commands

```bash
# Chain operations
browser-utils tabs list --json | \
  jq -r '.[0].id' | \
  xargs -I {} browser-utils tabs focus {} && \
  browser-utils screenshot ./first-tab.png
```

### Tip 4: Parallel Operations

```bash
# Screenshot multiple tabs in parallel
browser-utils tabs list --json | \
  jq -r '.[].id' | \
  xargs -P 4 -I {} browser-utils screenshot "./tab-{}.png" --tab {}
```

---

## Common Patterns

### Pattern 1: Find-Focus-Act

```bash
# Find the right tab
tab_id=$(browser-utils tabs list --json | jq -r '.[] | select(.url | contains("target")) | .id')

# Focus it
browser-utils tabs focus "$tab_id"

# Act on it
browser-utils eval "/* do something */"
```

### Pattern 2: Try-Wait-Retry

```bash
# Try action with retry logic
for i in {1..5}; do
  if browser-utils eval "document.querySelector('.loaded')"; then
    break
  fi
  echo "Not ready, waiting..."
  sleep 2
done
```

### Pattern 3: Extract-Transform-Load

```bash
# Extract from browser
data=$(browser-utils eval "/* extract data */" --json)

# Transform (process with jq, python, etc.)
processed=$(echo "$data" | jq 'map(select(.price < 100))')

# Load (save, send, etc.)
echo "$processed" > results.json
```

---

These examples demonstrate the versatility of browser-utils for AI agents, developers, and power users. The key is leveraging the minimal command set (`tabs`, `eval`, `screenshot`) in creative combinations to accomplish complex tasks.
