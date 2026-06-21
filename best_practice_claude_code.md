# Claude Code Best Practices & Setup Guide

## Extended Thinking (Built-in)

### What You Need to Know
- **Extended thinking is enabled by default** in Claude Code
- Allocates up to 31,999 tokens for internal reasoning before responding
- Phrases like "think", "ultrathink", "think hard", or "think more" are **NOT special commands** — they're treated as regular prompt text
- These phrases do NOT allocate additional thinking tokens

### How to Use Extended Thinking

**View the thinking process:**
- Press `Ctrl+O` to toggle verbose mode
- You'll see Claude's internal reasoning displayed as gray italic text

**Toggle thinking on/off for current session:**
- macOS: `Option+T`
- Windows/Linux: `Alt+T`

**Configure globally:**
- Run `/config` to set your default thinking preference
- Saves to `~/.claude/settings.json`

**Limit the thinking budget:**
```bash
export MAX_THINKING_TOKENS=10000
```
- Caps the maximum tokens Claude can use for thinking
- Useful for controlling resource usage

### When Extended Thinking Excels
- Complex architectural decisions
- Challenging debugging tasks
- Multi-step implementation planning
- Evaluating tradeoffs between different approaches
- Self-correcting mistakes through reasoning

---

## MCP Servers Setup

### Currently Installed MCP Servers

#### 1. Chrome DevTools MCP ✓ Connected
**Status:** Globally installed and ready to use

**Installation command used:**
```bash
claude mcp add chrome-devtools --scope user npx chrome-devtools-mcp@latest
```

**Location:** `~/mcp-servers/chrome-devtools-mcp/`

**Capabilities:**
- Performance analysis (record traces, extract insights)
- Advanced browser debugging (network requests, screenshots, console)
- Reliable automation (puppeteer-based browser control)
- Input automation (click, fill forms, drag, type, dialogs)
- Navigation control (manage browser pages/tabs)
- Emulation (resize viewport, device emulation)

**Requirements:**
- Node.js v20.19 or newer LTS
- Chrome (current stable or newer)
- npm

**Test it with:**
```
Check the performance of https://developers.chrome.com
```

#### 2. Agent Skills (Collection)
**Status:** Repository cloned, not an MCP server

**Location:** `~/mcp-servers/agent-skills/`

**What it is:** A collection of skill guidelines and best practices for AI agents

**Available Skills:**
- `react-best-practices` — React/Next.js performance optimization (40+ rules)
- `web-design-guidelines` — UI code compliance audit (100+ rules)
- `vercel-deploy-claimable` — Deploy to Vercel instantly

**Note:** Individual skills are integrated separately, not as a unified MCP server

---

## Key Configuration Files

### User-Wide MCP Configuration
**File:** `~/.claude.json`

**Example entries:**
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

### Thinking Settings
**File:** `~/.claude/settings.json`

**Key property:**
```json
{
  "alwaysThinkingEnabled": true
}
```

---

## Chrome DevTools MCP Configuration Options

### Common Options

```bash
# Run with specific browser channel
npx chrome-devtools-mcp@latest --channel=beta

# Run in headless mode
npx chrome-devtools-mcp@latest --headless=true

# Use isolated profile (auto-cleaned after browser closes)
npx chrome-devtools-mcp@latest --isolated=true

# Connect to existing Chrome instance
npx chrome-devtools-mcp@latest --browser-url=http://127.0.0.1:9222
```

### For Claude Code config:
```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": [
        "chrome-devtools-mcp@latest",
        "--channel=stable",
        "--headless=false",
        "--isolated=true"
      ]
    }
  }
}
```

---

## Available MCP Tools in Claude Code

**List all connected MCP servers:**
```bash
claude mcp list
```

**Add a new MCP server:**
```bash
claude mcp add [name] --scope user [command]
```

**Status Check:**
- ✓ Connected — Server is running and available
- ✗ Failed to connect — Server failed to initialize
- ⚠ Needs authentication — Server requires credentials

---

## Quick Reference: Thinking vs. Phrases

| What You Say | What Happens | Tokens Used |
|---|---|---|
| "think" | Regular text, no special handling | 0 extra |
| "ultrathink" | Regular text, no special handling | 0 extra |
| "think harder" | Regular text, no special handling | 0 extra |
| Press `Ctrl+O` | Toggle verbose mode to see thinking | N/A |
| Press `Option+T` (macOS) | Toggle thinking on/off | N/A |
| Default behavior | Extended thinking is ON | Up to 31,999 tokens |

---

## Troubleshooting

### Chrome DevTools Not Starting
- Ensure Chrome is installed (current stable version)
- Check Node.js version: `node --version` (need v20.19+)
- Try adding `--isolated=true` flag

### MCP Server Health Check
```bash
claude mcp list
```
Check if `chrome-devtools` shows "✓ Connected"

### WebSocket Connection Issues
- Don't run multiple chrome-devtools-mcp instances on the same port
- Use `--isolated=true` for temporary profiles
- Check firewall if connecting to remote browser

---

## Session Setup Checklist

✓ Extended thinking enabled by default
✓ Chrome DevTools MCP installed globally
✓ Can view thinking process with `Ctrl+O`
✓ Can toggle thinking with `Option+T` (macOS) or `Alt+T` (Windows/Linux)
✓ Ready to use browser automation for debugging

---

## Resources

- [Claude Code Docs](https://code.claude.com/docs)
- [Chrome DevTools MCP Repo](https://github.com/ChromeDevTools/chrome-devtools-mcp)
- [Agent Skills Repo](https://github.com/vercel-labs/agent-skills)
- [Extended Thinking Documentation](https://code.claude.com/docs/en/common-workflows#use-extended-thinking-thinking-mode)
