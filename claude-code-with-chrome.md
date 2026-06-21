# Claude Code with Chrome: Complete Guide

## The Problem

When debugging web apps with Claude Code, you often need to:
- See what's happening in the browser
- Read console errors
- Interact with the page (click, fill forms)
- Take screenshots

Without browser integration, you'd need **two separate sessions** — Claude Code for code and a browser tool for the page — losing context between them.

## The Solution: MCP Browser Tools

Claude Code can control Chrome **directly within the same conversation** via MCP (Model Context Protocol) servers. This means one session that understands both your code AND your browser.

```
You: "The login page is broken after my last commit"

Claude Code (same session):
  1. Reads your code → understands the change
  2. Opens Chrome → navigates to the login page
  3. Reads console → finds the JS error
  4. Edits the code → fixes the bug
  5. Refreshes browser → confirms it works
```

## Available Browser Tools

### 1. Chrome DevTools MCP

**Best for:** Debugging, performance, network inspection, console logs

**Setup:**

Launch Chrome with remote debugging enabled:

```bash
# macOS
/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --remote-debugging-port=9222
```

Add to `~/.claude.json` under `mcpServers`:

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": ["chrome-devtools-mcp@latest"]
    }
  }
}
```

**Key tools:**

| Tool | What It Does |
|------|-------------|
| `navigate_page` | Go to a URL, back, forward, reload |
| `take_snapshot` | Text snapshot of page (a11y tree) |
| `take_screenshot` | Visual screenshot |
| `evaluate_script` | Run JavaScript in the page |
| `list_console_messages` | Read console output |
| `list_network_requests` | Inspect network traffic |
| `click` | Click an element |
| `fill` | Fill an input field |
| `lighthouse_audit` | Run Lighthouse performance audit |
| `performance_start_trace` | Start performance trace |

**Example prompts:**

```
"Open localhost:3000 and check the console for errors"
"Take a screenshot of the dashboard page"
"Run a Lighthouse audit on the homepage"
"Check what API calls are made when I click the submit button"
```

---

### 2. Claude-in-Chrome (Browser Extension)

**Best for:** Interacting with logged-in apps, visual QA, GIF recording

**Setup:** Install the Claude-in-Chrome browser extension, then add MCP config:

```json
{
  "mcpServers": {
    "claude-in-chrome": {
      "type": "http",
      "url": "http://localhost:PORT/mcp"
    }
  }
}
```

**Key tools:**

| Tool | What It Does |
|------|-------------|
| `tabs_context_mcp` | See all open tabs |
| `tabs_create_mcp` | Open a new tab |
| `read_page` | Read page content semantically |
| `get_page_text` | Extract all text from page |
| `navigate` | Go to a URL |
| `computer` | Mouse/keyboard interaction |
| `find` | Find elements on page |
| `form_input` | Fill form fields |
| `javascript_tool` | Execute JS |
| `gif_creator` | Record interactions as GIF |
| `read_console_messages` | Read console output |
| `read_network_requests` | Inspect network |

**Advantage:** Uses your **actual browser session** — no re-login needed. You see everything happening in real-time.

**Example prompts:**

```
"Look at my current Chrome tabs and tell me what's open"
"Navigate to the settings page and fill in the form"
"Record a GIF of the checkout flow"
```

---

### 3. Playwright MCP

**Best for:** Automated E2E testing, CI/CD, multi-browser testing

**Setup:** Install the Playwright plugin in Claude Code settings.

**Key tools:**

| Tool | What It Does |
|------|-------------|
| `browser_navigate` | Go to URL |
| `browser_snapshot` | Accessibility snapshot |
| `browser_click` | Click elements |
| `browser_fill_form` | Fill entire forms |
| `browser_take_screenshot` | Screenshot |
| `browser_evaluate` | Run JavaScript |
| `browser_console_messages` | Read console |
| `browser_network_requests` | Inspect network |
| `browser_tabs` | Manage tabs |

**Advantage:** Launches a clean browser instance — reproducible, no session state. Works in headless mode for CI.

**Example prompts:**

```
"Open localhost:3000, create a new account, and verify the welcome page"
"Test the checkout flow end-to-end"
"Take screenshots of every page for visual regression"
```

---

### 4. Puppeteer MCP

**Best for:** Simple scraping, basic page interaction

```json
{
  "mcpServers": {
    "puppeteer": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-puppeteer"]
    }
  }
}
```

**Key tools:**

| Tool | What It Does |
|------|-------------|
| `puppeteer_navigate` | Go to URL |
| `puppeteer_screenshot` | Take screenshot |
| `puppeteer_click` | Click element |
| `puppeteer_fill` | Fill input |
| `puppeteer_evaluate` | Run JavaScript |
| `puppeteer_select` | Select dropdown option |
| `puppeteer_hover` | Hover over element |

---

## Which Tool Should I Use?

| Scenario | Best Tool | Why |
|----------|-----------|-----|
| Debug my running app | **Chrome DevTools** | Console, network, performance profiling |
| QA a feature visually | **Claude-in-Chrome** | Uses your real browser, logged-in state |
| Record a demo | **Claude-in-Chrome** | GIF recording built-in |
| Automated E2E tests | **Playwright** | Clean environment, assertions, multi-browser |
| Quick page scraping | **Puppeteer** | Simple, lightweight |
| Performance audit | **Chrome DevTools** | Lighthouse, traces, memory snapshots |
| Test with auth/cookies | **Claude-in-Chrome** | Already logged in — no re-auth |
| CI/CD testing | **Playwright** | Headless, reproducible |

## Common Workflows

### Debug a Broken Page

```
1. "Open localhost:3000/dashboard in Chrome"
2. "Check the console for errors"
3. "Show me the network requests — are any failing?"
4. Claude Code reads the relevant source file
5. Claude Code fixes the bug
6. "Reload the page and confirm it works"
```

### Visual QA After Code Changes

```
1. "Take a screenshot of localhost:3000/settings"
2. Claude Code makes the requested UI changes
3. "Refresh and take another screenshot"
4. Claude compares before/after
```

### Test a Form Flow

```
1. "Navigate to localhost:3000/signup"
2. "Fill the form with: name=Test User, email=test@test.com, password=Test1234"
3. "Click the Submit button"
4. "What does the page show now? Any console errors?"
```

### Performance Investigation

```
1. "Run a Lighthouse audit on localhost:3000"
2. "Start a performance trace, navigate to /dashboard, then stop the trace"
3. "What are the slowest network requests?"
4. Claude Code reads the relevant API routes and suggests optimizations
```

### Record a Bug Report

```
1. "Record a GIF: navigate to /checkout, add an item, click pay"
2. Claude-in-Chrome creates a GIF of the entire flow
3. You attach the GIF to your bug report
```

## Tips

- **Always start with `list_pages` or `tabs_context_mcp`** to see what's already open before creating new tabs
- **Prefer `take_snapshot` over `take_screenshot`** — text snapshots are cheaper and give Claude structured data to work with
- **Use `evaluate_script` for quick checks** — e.g., `document.querySelectorAll('.error').length` to count errors
- **Don't trigger alerts/confirms/prompts** via JavaScript — they block all further browser commands
- **Chrome DevTools needs `--remote-debugging-port=9222`** — add it to your Chrome launch shortcut for convenience
- **Claude-in-Chrome sees your real session** — be careful with sensitive data on screen
- **Playwright is isolated** — if you need auth, you'll need to log in programmatically in each session
