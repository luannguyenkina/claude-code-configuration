# Claude Code Workflows — v1

> Personal daily-driver workflows for a solo founder (full-stack + growth/marketing).
> Tools assumed installed: superpowers, matt-pocock skills (`~/.claude/skills`), vercel, playwright, commit-commands, code-review.

---

## ⭐ Best daily-driver flow (idea → ship)

```
1. SHARPEN   /grilling  (or superpowers:brainstorming) — interrogate the idea first
2. PLAN      Shift+Tab plan mode → superpowers:writing-plans (review before any edit)
3. SPLIT     /to-prd → /to-issues          (only for multi-session builds)
4. BUILD     fresh session per issue → superpowers:test-driven-development
             + give Claude a runnable check (npm test) so it self-verifies
5. PROVE     superpowers:verification-before-completion — evidence, not "looks done"
6. REVIEW    /code-review → fix
7. SHIP      /commit-commands:commit → superpowers:finishing-a-development-branch
```

**Marketing tasks** — same loop, lighter: `/grilling` the angle → draft with SEO/CRO skills →
`/verify` (or Playwright screenshot) the landing page → `/clear`.

### The 3 rules that matter most
1. **`/clear` between tasks** — context hygiene beats any skill (especially code ↔ marketing).
2. **Plan mode before non-trivial work**; skip it for one-sentence diffs.
3. **Always hand Claude a runnable check** (test / build / screenshot) so it closes the loop, not you.

---

## superpowers workflow (discipline-gated, idea → merged branch)

```
brainstorming → writing-plans → using-git-worktrees
  → executing-plans / subagent-driven-development  (build w/ test-driven-development)
     ↳ systematic-debugging   (when something breaks — root-cause before fixing)
  → verification-before-completion  (prove it works)
  → requesting-code-review → receiving-code-review
  → finishing-a-development-branch  (merge / PR / cleanup)
```

Throughline: no creative work without **brainstorming**, no "done" without **verification**,
no fix without **root-causing** first.

---

## Matt Pocock workflow (idea → ship pipeline)

```
/grill-with-docs            sharpen idea by interview (writes CONTEXT.md + ADRs)
   │  question needs a runnable answer?
   │      → /handoff out → /prototype (throwaway) → /handoff back
   ▼
multi-session build?
   ├─ yes → /to-prd → /to-issues → /implement* each issue in a FRESH session
   └─ no  → /implement* here
```

**On-ramp:** `/triage` for incoming bugs/requests (not for issues `/to-issues` made).
**Upkeep:** `/improve-codebase-architecture` → feeds new ideas back to `/grill-with-docs`.
**Cross sessions:** `/handoff` forks (new session, context preserved); `/compact` continues in place.
**Context hygiene:** keep grill→PRD→issues in ONE window (the ~120k-token "smart zone");
then a fresh session per issue.

> *`/implement` not installed (was outside the plugin manifest). Substitute
> `superpowers:test-driven-development` at the build step, or install `/implement` from the repo.*

---

## Browser / verification tools
- **Playwright** → drive UI + author E2E tests (the "runnable check" for UI features).
- **chrome-devtools** → diagnose *why* a UI broke (Lighthouse, perf traces, network, console).
- **claude-in-chrome** → flows needing your real logged-in session; GIF recordings.

---

_Version 1 — initial export._
