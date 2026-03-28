# ai-website-cloner-template-antigravity

A reusable template for reverse-engineering any website and rebuilding it as a pixel-perfect clone using **Antigravity** (Google DeepMind's agentic AI coding assistant).

Point it at a URL, run `/clone-website`, and Antigravity will inspect the site via `browser_subagent`, extract design tokens and assets, write component specs, and reconstruct every section — all verified with incremental builds.

> 🔀 Forked from [JCodesMore/ai-website-cloner-template](https://github.com/JCodesMore/ai-website-cloner-template) (originally for Claude Code) and adapted for Antigravity.

## Quick Start

1. **Clone this repo**
   ```bash
   git clone https://github.com/fivenightsatbothra-commits/ai-website-cloner-template-atigravity.git my-clone
   cd my-clone
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Open in Antigravity** and run:
   ```
   /clone-website <target-url>
   ```

4. **Customize** (optional) — after the base clone is built, modify as needed

> **Tip:** You can optionally edit `TARGET.md` before cloning to specify pages, fidelity level, and scope — but it's not required. The `/clone-website` workflow handles everything from just the URL.

## Prerequisites

- [Node.js](https://nodejs.org/) 20+
- [Antigravity](https://deepmind.google/) (agentic AI coding assistant)

## Tech Stack

- **Next.js 16** — App Router, React 19, TypeScript strict
- **shadcn/ui** — Radix primitives + Tailwind CSS v4
- **Tailwind CSS v4** — oklch design tokens
- **Lucide React** — default icons (replaced by extracted SVGs during cloning)

## How It Works

The `/clone-website` workflow runs a multi-phase pipeline:

1. **Reconnaissance** — screenshots, design token extraction, interaction sweep (scroll, click, hover, responsive) via `browser_subagent`
2. **Foundation** — updates fonts, colors, globals, downloads all assets
3. **Component Specs & Build** — writes detailed spec files (`docs/research/components/`) with exact `getComputedStyle()` values, states, behaviors, and content — then builds each component sequentially with verification
4. **Assembly** — wires all components into `page.tsx`, implements page-level behaviors
5. **Visual QA** — side-by-side comparison screenshots against the original site

Each component receives a full specification: exact CSS values, interaction models, multi-state content, responsive breakpoints, and asset paths. No guessing.

### Key Difference from Claude Code Version

| Claude Code | Antigravity |
|---|---|
| Chrome MCP | `browser_subagent` (built-in browser automation) |
| `.claude/skills/` | `.agent/workflows/clone-website.md` |
| Parallel worktree sub-agents | Sequential extract → spec → build → verify |
| `$ARGUMENTS` variable | URL provided in prompt |

## Project Structure

```
src/
  app/              # Next.js routes
  components/       # React components
    ui/             # shadcn/ui primitives
    icons.tsx       # Extracted SVG icons
  lib/
    utils.ts        # cn() utility (shadcn)
  types/            # TypeScript interfaces
  hooks/            # Custom React hooks
public/
  images/           # Downloaded images from target
  videos/           # Downloaded videos from target
  seo/              # Favicons, OG images
docs/
  research/         # Extraction output & component specs
  design-references/ # Screenshots
scripts/            # Asset download scripts
.agent/
  workflows/
    clone-website.md # The Antigravity workflow
TARGET.md           # Clone target configuration
AGENTS.md           # Agent instructions & code style
```

## Commands

```bash
npm run dev    # Start dev server
npm run build  # Production build
npm run lint   # ESLint check
```

## Configuration (Optional)

Edit `TARGET.md` before cloning for fine-grained control:

- **Pages** — which pages to replicate (default: home page)
- **Fidelity** — pixel-perfect, high fidelity, or structural
- **Scope** — what's in/out of scope
- **Customization plans** — modifications to apply after the base clone

If you skip this, `/clone-website <url>` will default to a pixel-perfect clone of the home page.

## License

MIT
