# Agent Skills

Reusable AI agent skills formatted with `SKILL.md` frontmatter for installation across coding agents via `npx skills`.

## Available Skills

### `product-ui-standards`

Domain-adaptive, anti-AI-slop design, UX, and engineering standards for designing, building, redesigning, auditing, or polishing any website, web app, SaaS product, dashboard, landing page, or authentication flow.

Key rules covered:
- Brand-adapted color systems with no pure black ink or default pure-black shadows.
- Background-free status, severity, type, and priority labels, icon placement without wrapper boxes, and zero decorative dots.
- Cohesive typography with `tabular-nums`, plain professional English, zero em dashes, and zero AI buzzwords.
- Tailored geometric SVG brand marks, favicons, uniform icons, and domain-relevant imagery.
- Full landing pages and 50/50 split-screen authentication layouts.
- Collapsible navigation, non-duplicative controls, role-based UI and API enforcement, proper drawer/modal stacking, and 1440px table fit.
- On-brand white toasts and inline notices, minimal purposeful motion respecting `prefers-reduced-motion`, and zero horizontal overflow on mobile (`375x812`) and desktop (`1440x900`).
- Mandatory pre-ship static, build, and visual audit checklist.

Source: [`skills/product-ui-standards/SKILL.md`](./skills/product-ui-standards/SKILL.md)

## Install from GitHub

```bash
# List available skills in this repository
npx skills add gozi-rim/agent-skills --list

# Interactive global install (choose target agents)
npx skills add gozi-rim/agent-skills --skill product-ui-standards -g

# Non-interactive global install for all detected agents
npx skills add gozi-rim/agent-skills --skill product-ui-standards -a '*' -g -y

# Non-interactive global install for a specific agent (claude-code, cursor, codex, opencode, etc.)
npx skills add gozi-rim/agent-skills --skill product-ui-standards -a claude-code -g -y
```

## Install from a Local Folder

Copy `skills/product-ui-standards/SKILL.md` into a local folder named `product-ui-standards/`, then run:

```bash
# Interactive global install
npx skills add ./product-ui-standards -g

# Non-interactive global install for all detected agents
npx skills add ./product-ui-standards -a '*' -g -y

# Specific agent globally
npx skills add ./product-ui-standards -a claude-code -g -y
```

## Verify Installation

```bash
npx skills ls -g
```
