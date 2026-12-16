---
name: visual-explainer
description: Generate a self-contained HTML explainer for plans, comparisons, architecture, and data tables. Use when the user wants a diagram, visual recap, 4+ row comparison, or says "show me" / "make it visual". Do not use for one-line answers or production app UI.
last_updated: 2026-09-09
---

# Visual explainer

Curated from [nicobailon/visual-explainer](https://github.com/nicobailon/visual-explainer) (MIT). Upstream: [skills.sh listing](https://www.skills.sh/nicobailon/visual-explainer/visual-explainer). Do **not** `npx skills add --all` that repo.

## When

| Trigger | Output |
|---------|--------|
| Plan, architecture, diff recap, 4×3+ table | HTML page + 5-line chat summary |
| Production Next.js / app UI | Not this skill |

## Paths

Write to `.scratch/diagrams/{kebab-name}.html` unless the user names a path. Do not write to `~/.agent/diagrams/`.

`install.ps1` copies this folder into the target repo `.cursor/skills/visual-explainer/`.

## Brand (default)

| Token | Value |
|-------|-------|
| Navy | `#1c2a4a` |
| Gold | `#b8923a` |
| Page | `#0c1220` |
| Card | `#121a2e` |
| Text | `#f4f6f8` |
| Muted | `#9aa4b8` |
| Font | Inter |

No invented logos. Forbidden: neon cyan/magenta dashboards, gradient mesh, Inter + violet + gradient text.

If the host repo has a brand file, use that instead of inventing a second palette.

## Workflow

1. Pick one aesthetic: **Editorial navy/gold** (default) or Blueprint (systems).
2. One self-contained HTML file (`<style>` + optional Mermaid CDN).
3. Verdict at the top. Tables and flow first.
4. Mermaid: `flowchart TD`, `theme: 'base'`, brand colors. Prefer TD over LR.
5. Open the file in the browser. Chat reply = path + short takeaway.

## Render map

| Content | How |
|---------|-----|
| Funnel / sequence | Mermaid `flowchart TD` |
| Comparison | HTML table in cards |
| Architecture | CSS cards, or Mermaid if edges matter |
| Timeline | CSS line + cards |

## Do not

- Dump ASCII box tables when this skill is in play
- Vendor-dump the upstream template tree
