# Claude Code Skills Guide

## What Are Skills?

Skills are **SKILL.md files** that extend Claude Code with reusable instructions. They act as programmable slash commands — prompt templates with metadata that Claude can invoke automatically or you trigger manually.

## Where Skills Live

| Level | Path | Scope |
|-------|------|-------|
| **Project** | `.claude/skills/<name>/SKILL.md` | This repo only |
| **Personal** | `~/.claude/skills/<name>/SKILL.md` | All your projects |
| **Plugin** | `<plugin>/skills/<name>/SKILL.md` | Namespaced as `/plugin:skill` |

Priority: Enterprise > Personal > Project. Plugin skills use namespacing so they never conflict.

## SKILL.md Structure

```yaml
---
name: my-skill
description: When to use this. Claude reads this to decide auto-invocation.
disable-model-invocation: false    # true = only user can trigger
user-invocable: true               # false = only Claude can trigger
allowed-tools: Read Grep Bash      # pre-approve tools (no permission prompts)
context: fork                      # run in isolated subagent
paths: src/**/*.ts                 # only activate for certain files
argument-hint: [url]               # shows in autocomplete
---

Instructions here. Use $ARGUMENTS for user input.
Use $0, $1, $2 for positional args.
Dynamic context: !`gh pr diff` executes before Claude sees the content.
```

## Key Frontmatter Fields

| Field | Purpose |
|-------|---------|
| `description` | When to auto-invoke — front-load trigger words |
| `disable-model-invocation` | `true` = only you can trigger (e.g., `/deploy`) |
| `user-invocable` | `false` = hidden from `/` menu, Claude-only |
| `allowed-tools` | Pre-approve tools so Claude doesn't ask permission |
| `context: fork` | Run in isolated subagent context |
| `agent` | Agent type to use with `context: fork` |
| `paths` | Glob patterns limiting when skill auto-activates |
| `model` | Override session model for this skill |

## How to Invoke Skills

### Manual (Slash Command)

```
/skill-name
/plugin-name:skill-name
/skill-name some arguments
```

Examples:
```
/commit
/vercel-plugin:deploy production
/feature-dev:feature-dev
```

### Auto-Invocation

Claude reads every skill's `description` field. When your request matches, it invokes the skill automatically. You don't need to type anything special.

### Browse Available Skills

Type `/` in Claude Code and browse the autocomplete list to see all available skills.

## Creating Custom Skills

```bash
mkdir -p ~/.claude/skills/debug-page
```

Create `~/.claude/skills/debug-page/SKILL.md`:
```yaml
---
name: debug-page
description: Debug a web page by opening Chrome and checking for errors. Use when debugging web pages.
allowed-tools: Bash Read
argument-hint: [url]
---

1. Open $ARGUMENTS in Chrome via MCP
2. Take a page snapshot
3. Read console for errors
4. Read network requests for failures
5. Report findings with suggested fixes
```

Now type `/debug-page localhost:3000/dashboard` and it runs.

---

## Example: Using Vercel Skills to Build a Next.js Page

The Vercel plugin provides specialized skills for Next.js development. Here's how to use them in a real workflow.

### Available Vercel Skills

| Skill | Command | Purpose |
|-------|---------|---------|
| **Next.js Expert** | `/vercel-plugin:nextjs` | App Router, Server Components, routing, data fetching |
| **AI SDK** | `/vercel-plugin:ai-sdk` | Build AI-powered features |
| **Deployment** | `/vercel-plugin:deploy` | Deploy to Vercel (preview or production) |
| **Env Vars** | `/vercel-plugin:env` | Manage environment variables |
| **Functions** | `/vercel-plugin:vercel-functions` | Serverless functions, cron jobs |
| **Storage** | `/vercel-plugin:vercel-storage` | Blob, Edge Config, databases |
| **Shadcn** | `/vercel-plugin:shadcn` | Component installation and theming |
| **Bootstrap** | `/vercel-plugin:bootstrap` | Project setup with Vercel resources |
| **Status** | `/vercel-plugin:status` | Check deployment status |
| **Marketplace** | `/vercel-plugin:marketplace` | Discover and install integrations |
| **Cache** | `/vercel-plugin:next-cache-components` | PPR, caching strategies |
| **Performance** | `/vercel-plugin:turbopack` | Bundler configuration |
| **Auth** | `/vercel-plugin:auth` | Clerk, Auth0 authentication |
| **Middleware** | `/vercel-plugin:routing-middleware` | Request interception, rewrites |
| **Upgrade** | `/vercel-plugin:next-upgrade` | Upgrade Next.js versions |
| **Workflow** | `/vercel-plugin:workflow` | Durable workflows, long-running tasks |

### Workflow: Build a Next.js Dashboard Page

**Step 1: Bootstrap the project (if new)**

```
/vercel-plugin:bootstrap
```

This links the repo to Vercel, provisions integrations, pulls env vars, and runs initial setup.

**Step 2: Ask Claude to build the page**

Claude auto-invokes the Next.js skill when it detects you're working with Next.js:

```
"Create a dashboard page at /dashboard with:
- A stats overview section
- A recent activity table
- A sidebar navigation"
```

Claude will use App Router conventions automatically:
- Server Components by default
- `'use client'` only where interactivity is needed
- Proper `layout.tsx` and `page.tsx` structure

**Step 3: Add components with shadcn**

```
/vercel-plugin:shadcn
```

Then ask:
```
"Add a data table component for the activity list using shadcn"
```

This will run the correct `npx shadcn@latest add` commands and set up the component.

**Step 4: Add data fetching**

```
"Fetch dashboard stats from /api/stats using Server Components"
```

Claude uses the Next.js skill knowledge to:
- Use `async` Server Components for data fetching
- Apply proper caching with Cache Components
- Handle loading states with `loading.tsx`

**Step 5: Deploy**

```
/vercel-plugin:deploy          # preview deployment
/vercel-plugin:deploy prod     # production deployment
```

**Step 6: Check status**

```
/vercel-plugin:status
```

### Example Prompts That Auto-Trigger Vercel Skills

These prompts will cause Claude to automatically invoke the relevant skill:

```
"Create an API route for user authentication"     → nextjs + auth skills
"Add a cron job that runs every hour"              → vercel-functions skill
"Set up Neon Postgres for this project"            → marketplace + storage skills
"Optimize the bundle size"                         → turbopack skill
"Add caching to the product listing page"          → next-cache-components skill
"Set up middleware for auth redirects"              → routing-middleware skill
"Upgrade to the latest Next.js version"            → next-upgrade skill
```

---

## Example: Using shadcn Skills

The shadcn skill helps you install, compose, and theme components from the shadcn/ui registry.

### Available via Vercel Plugin

```
/vercel-plugin:shadcn
```

### What It Can Do

| Action | Example Prompt |
|--------|---------------|
| **Initialize shadcn** | "Set up shadcn in this project" |
| **Add components** | "Add the button, card, and dialog components" |
| **Compose UI** | "Build a settings form with shadcn components" |
| **Theme** | "Change the theme to dark mode with blue accents" |
| **Custom registry** | "Create a custom component registry" |

### Workflow: Add shadcn Components to a Page

**Step 1: Initialize (first time only)**

```
"Initialize shadcn/ui in this project"
```

This runs `npx shadcn@latest init` and configures Tailwind, CSS variables, and `components.json`.

**Step 2: Add components**

```
"Add these shadcn components: table, card, badge, dropdown-menu, avatar"
```

Claude runs the correct add commands:
```bash
npx shadcn@latest add table card badge dropdown-menu avatar
```

**Step 3: Compose a page**

```
"Build a user management page using the shadcn components we just added:
- A table showing users with name, email, role, status badge
- Each row has a dropdown menu for actions (edit, delete)
- A card at the top showing user count stats"
```

**Step 4: Browse the registry**

The shadcn skill can also search for components:

```
"What chart components are available in shadcn?"
"Show me examples of the data-table component"
```

### Also Available: Standalone shadcn MCP

You also have the **shadcn MCP server** which provides direct tools:

| Tool | Purpose |
|------|---------|
| `search_items_in_registries` | Search for components by name |
| `view_items_in_registries` | View component source and examples |
| `get_add_command_for_items` | Get the install command |
| `list_items_in_registries` | Browse all available components |
| `get_project_registries` | Check project's shadcn config |
| `get_audit_checklist` | Audit component usage quality |
| `get_item_examples_from_registries` | Get usage examples |

---

## Tips

- **Type `/` to discover** — browse all available skills in autocomplete
- **Good descriptions matter** — front-load trigger words for auto-invocation
- **Use `allowed-tools`** — pre-approve tools to avoid permission prompts
- **Use `disable-model-invocation: true`** for dangerous skills (deploy, delete)
- **Use `context: fork`** for skills that should run in isolation
- **Skills auto-detect changes** — edit SKILL.md mid-session, no restart needed
- **Dynamic context** with `` !`command` `` runs shell commands before Claude sees the skill
- **Supporting files** (reference.md, examples.md) load on demand, keeping context efficient
