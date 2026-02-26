# 🔌 Recommended Claude Code Skills for Web App Development

> Installable SKILL.md packages to supercharge your Claude Code workflow for building web apps.

---

## How to Install Skills

```bash
# Install from official Anthropic marketplace
/plugin marketplace add anthropics/skills

# Install from community marketplaces
/plugin marketplace add obra/superpowers-marketplace
/plugin marketplace add alirezarezvani/claude-skills
/plugin marketplace add mhattingpete/claude-skills-marketplace

# Install from local directory
/plugin add /path/to/skill-directory

# Or manually: copy SKILL.md to ~/.claude/skills/skill-name/
```

---

## 🔴 Essential — Install First

| Skills | Description | Source / Link |
|---|---|---|
| **frontend-design** | Creates production-grade, visually distinctive frontend interfaces. Avoids generic AI aesthetics. Guides typography, color, motion, spatial composition, and backgrounds. | `anthropics/skills` (built-in) |
| **skill-creator** | Interactive skill builder — Claude asks about your workflow, generates SKILL.md, bundles resources, runs evals. Use this to create all your custom skills below. | `anthropics/skills` (built-in) |
| **web-artifacts-builder** | Full React + TypeScript + Tailwind + shadcn/ui toolkit. Initializes projects, develops components, bundles into single HTML. Great for prototyping. | `anthropics/skills` (example) |
| **theme-factory** | 10 pre-set professional themes (colors + font pairings). Apply to any artifact, or generate custom themes on-the-fly. Ensures design consistency. | `anthropics/skills` (example) |
| **canvas-design** | Creates visual art, posters, and static design pieces using design philosophy methodology. Useful for hero graphics, OG images, and visual assets. | `anthropics/skills` (example) |

---

## 🟠 Highly Recommended — Workflow & Engineering

| Skills | Description | Source / Link |
|---|---|---|
| **superpowers** | 20+ battle-tested skills: TDD, debugging, brainstorming, planning, and execution. Includes `/brainstorm`, `/write-plan`, `/execute-plan` commands. | `obra/superpowers-marketplace` — [GitHub](https://github.com/obra/superpowers) |
| **git-pushing** | Automates git workflows — commit message formatting, branch management, push strategies. Reduces friction between coding and version control. | `mhattingpete/claude-skills-marketplace` |
| **feature-planning** | Structured feature planning skill. Breaks features into tasks, defines acceptance criteria, and creates implementation plans. | `mhattingpete/claude-skills-marketplace` |
| **test-fixing** | Automated test debugging and fixing. Reads test failures, identifies root cause, proposes and applies fixes. | `mhattingpete/claude-skills-marketplace` |
| **review-implementing** | Code review skill — reviews code for quality, suggests improvements, implements review feedback. | `mhattingpete/claude-skills-marketplace` |

---

## 🟡 Recommended — Documentation & Visual

| Skills | Description | Source / Link |
|---|---|---|
| **architecture-diagram-creator** | Generates architecture diagrams from project structure. Useful for visualizing your app's component tree and data flow. | `mhattingpete/claude-skills-marketplace` |
| **dashboard-creator** | Creates stunning visual HTML dashboards with modern UI design. Good reference for data-heavy sections. | `mhattingpete/claude-skills-marketplace` |
| **flowchart-creator** | Generates flowcharts for user journeys, data flow, and process documentation. | `mhattingpete/claude-skills-marketplace` |
| **doc-coauthoring** | Collaborative document writing with structured editing, commenting, and revision workflows. Great for writing project specs and briefs. | `anthropics/skills` (example) |
| **brand-guidelines** | Template for applying brand colors, typography, and identity consistently. Customize with your own brand tokens. | `anthropics/skills` (example) |

---

## 🟢 Custom Skills — Create These Yourself

Use the **skill-creator** skill to build these tailored to your workflow.

| Skills | Description | Why Create It |
|---|---|---|
| **vibe-coding-workflow** | Your personal web app development workflow: milestone-based building, `CLAUDE.md` template, prompt layering patterns, and checkpoint system. | Encodes your exact process so every new project starts with your methodology baked in. |
| **cinematic-frontend** | Your specific aesthetic: dark moody palette, GSAP scroll animations, editorial typography, poetry-focused design. Include your color tokens, font choices, animation presets. | Ensures every frontend output matches your seated.nyc-inspired vision without re-explaining every time. |
| **nextjs-scaffold** | Your preferred Next.js project structure: App Router, file organization, component hierarchy, Tailwind config, global CSS tokens. | Claude Code sets up every new project identically to your standard. |
| **responsive-qa** | Automated responsive testing checklist: test at 375px, 768px, 1024px, 1440px. Check typography scaling, spacing, layout shifts, touch targets. | Run `/responsive-qa` after any milestone to catch mobile issues instantly. |
| **deploy-checklist** | Pre-deployment audit: Lighthouse scores, SEO meta tags, OG images, favicon, error boundaries, 404 pages, analytics. | Never forget a deployment step again. |
| **component-spec** | Template for specifying new components: props, states (default/hover/active/loading/error), responsive behavior, a11y requirements. | Standardizes how you describe components to Claude Code for consistent output quality. |
| **commit-convention** | Your preferred commit message format, branch naming, and PR description template. | Clean git history without thinking about it. |
| **rss-blog-integration** | Instructions for fetching and rendering Medium RSS feed: parsing, caching strategy, card layout, fallback states. | Solves your specific blog integration once, reusable across projects. |

---

## 📦 Skill Stack — Recommended Install Order

For your personal website and future web app projects, install in this sequence:

```
Step 1: Official essentials
  → frontend-design
  → skill-creator
  → web-artifacts-builder
  → theme-factory

Step 2: Community workflow tools
  → obra/superpowers (planning + execution commands)
  → mhattingpete engineering-workflow-plugin (git, review, tests)

Step 3: Create your custom skills (using skill-creator)
  → cinematic-frontend (your design system)
  → nextjs-scaffold (your project template)
  → vibe-coding-workflow (your methodology)
  → responsive-qa (your testing checklist)
  → deploy-checklist (your launch checklist)
```

---

## 🔗 Skill Directories & Marketplaces

| Platform | Link | Notes |
|---|---|---|
| **Anthropic Official** | [github.com/anthropics/skills](https://github.com/anthropics/skills) | Official skills, high quality, maintained |
| **SkillsMP** | [skillsmp.com](https://skillsmp.com) | Community marketplace, 2+ stars filter |
| **SkillHub** | [skillhub.club](https://www.skillhub.club) | 7,000+ AI-evaluated skills, rated S/A/B |
| **Awesome Claude Skills** | [github.com/travisvn/awesome-claude-skills](https://github.com/travisvn/awesome-claude-skills) | Curated list, well-organized by category |
| **Superpowers** | [github.com/obra/superpowers](https://github.com/obra/superpowers) | Battle-tested workflow skills collection |
| **Claude Code Docs** | [code.claude.com/docs/en/skills](https://code.claude.com/docs/en/skills) | Official documentation on creating skills |
| **Support Guide** | [support.claude.com — Custom Skills](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills) | Step-by-step skill creation guide |

---

> **Pro tip:** Start with the official skills, then create 2–3 custom skills tailored to your aesthetic and workflow. That combination of generic power + personal customization is what makes Claude Code feel like *your* tool, not just *a* tool.
