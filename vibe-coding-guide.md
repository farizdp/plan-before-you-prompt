# 🧠 Vibe Coding Mastery: The Complete Guide to Prompting & Planning Web Apps with Claude Code

> _"Don't code the app. Describe the world you want — and let the AI build it."_

---

## Table of Contents

1. [The Vibe Coding Mindset](#1-the-vibe-coding-mindset)
2. [Phase 1 — Discovery & Vision](#2-phase-1--discovery--vision)
3. [Phase 2 — Crafting the Master Prompt](#3-phase-2--crafting-the-master-prompt)
4. [Phase 3 — The Implementation Plan](#4-phase-3--the-implementation-plan)
5. [Phase 4 — Execution Strategy with Claude Code](#5-phase-4--execution-strategy-with-claude-code)
6. [Phase 5 — Iteration & Refinement Loop](#6-phase-5--iteration--refinement-loop)
7. [Pro Patterns & Anti-Patterns](#7-pro-patterns--anti-patterns)
8. [Templates & Quick References](#8-templates--quick-references)

---

## 1. The Vibe Coding Mindset

Vibe coding isn't about writing code — it's about **thinking in systems** and **communicating intent**. You are the architect. Claude Code is the builder. The quality of what gets built depends entirely on the clarity of your blueprint.

Three core principles:

**Principle 1: Think in outcomes, not implementation.** Instead of "make a React component with useState," say "I need a counter that feels satisfying to click, with smooth animations and haptic-like visual feedback."

**Principle 2: Constrain before you create.** Paradoxically, the more constraints you define upfront (tech stack, design system, file structure), the more creative and accurate the output becomes.

**Principle 3: Iterate in layers, not rewrites.** Build the skeleton first, then layer on styling, then interactions, then polish. Never try to do everything in a single prompt.

---

## 2. Phase 1 — Discovery & Vision

Before you write a single prompt, answer these questions. This is your **project DNA**.

### Step 1: Define the Core Purpose

```
What does this app DO in one sentence?
→ Example: "A personal dashboard that aggregates my productivity data into a single beautiful view."
```

### Step 2: Identify Your User

```
Who uses this and what is their journey?
→ Primary user:
→ Entry point (how do they arrive?):
→ Core action (what do they DO?):
→ Exit state (what do they leave with?):
```

### Step 3: Set Your Aesthetic North Star

Find 2–3 reference sites or screenshots. Don't describe vague feelings — get specific:

```
Visual References:
→ Site 1: [URL] — I like the [typography / layout / animation / color]
→ Site 2: [URL] — I like how [specific interaction] feels
→ Anti-reference: [URL] — I do NOT want this because [reason]
```

### Step 4: Define Technical Boundaries

```
Tech Stack:
→ Framework: [Astro / Nuxt / SvelteKit / etc.]
→ Styling: [Tailwind / UnoCSS / CSS Modules / Vanilla CSS]
→ Dependencies: [Minimal / None / Specific libraries]
→ Deployment: [Netlify / Cloudflare Pages / Static / etc.]
→ Responsive: [Mobile-first / Desktop-first / Both]
```

---

## 3. Phase 2 — Crafting the Master Prompt

The master prompt is the **single source of truth** for your entire project. This is the document you'll feed to Claude Code (typically as a `CLAUDE.md` or a project brief).

### The Anatomy of a Perfect Prompt

A great prompt has **7 layers**, each building on the last:

---

### Layer 1 — Role & Context

Tell Claude who it is and what world it's operating in.

```markdown
You are a senior full-stack developer and UI/UX designer building a
[type of app]. You write clean, production-quality code with a focus
on performance, accessibility, and visual polish.
```

### Layer 2 — Project Overview

One paragraph. What is this thing?

```markdown
## Project Overview

Build a [app name] — a [one-line description]. The app should feel
[aesthetic adjectives: minimal, cinematic, editorial, playful, etc.].
The target audience is [who]. The app will be deployed on [where].
```

### Layer 3 — Tech Stack & Constraints

Be explicit. Ambiguity here = chaos later.

```markdown
## Tech Stack

- Framework: Astro (or Nuxt / SvelteKit)
- Styling: Tailwind CSS (or UnoCSS)
- Animations: GSAP (or Motion One or Framer Motion)
- Icons: Iconify / Lucide
- Font: Inter (headings), JetBrains Mono (code)
- No external API calls unless specified
- Mobile-responsive (mobile-first approach)
- All code in TypeScript
```

### Layer 4 — Design System

Define the visual language before any code is written.

```markdown
## Design System

### Colors

- Background: #0A0A0A
- Surface: #141414
- Primary text: #FAFAFA
- Secondary text: #888888
- Accent: #E85D04
- Border: rgba(255,255,255,0.06)

### Typography

- H1: 4rem/5rem, font-weight 700, letter-spacing -0.02em
- H2: 2.5rem/3rem, font-weight 600
- Body: 1rem/1.6rem, font-weight 400
- Caption: 0.875rem, font-weight 400, color secondary

### Spacing

- Section padding: 120px vertical
- Content max-width: 1200px
- Component gap: 24px

### Effects

- Border radius: 12px (cards), 8px (buttons), 4px (inputs)
- Shadows: Use subtle glow effects, not drop shadows
- Transitions: 0.3s ease for hovers, 0.6s ease-out for entrances
```

### Layer 5 — Page-by-Page Specification

Break the app into pages/sections. For each one, describe **what the user sees and does**.

```markdown
## Pages

### Page 1: Landing / Hero

**What the user sees:**

- Full-viewport hero with large headline typography
- Subtle animated background (gradient mesh or noise)
- A single CTA button that pulses gently
- Navigation bar: transparent, fixed, logo left, links right

**What the user does:**

- Scrolls down to discover content
- Clicks CTA to navigate to main dashboard

**Technical notes:**

- Hero text uses clip-path reveal animation on load
- Nav becomes solid on scroll (use Intersection Observer)
- Background animation must not affect performance (< 2% CPU)

### Page 2: Dashboard

[...continue for each page...]
```

### Layer 6 — Component Inventory

List every reusable component and its behavior.

```markdown
## Components

### <NavBar />

- Fixed top, transparent → solid on scroll
- Logo (left), links (center), CTA button (right)
- Mobile: hamburger menu with slide-in drawer
- Active link: underline accent animation

### <Card />

- Props: title, description, icon, link
- Hover: subtle scale(1.02) + border glow
- Mobile: full width, stacked layout

### <Button variant="primary|secondary|ghost" />

- Primary: filled accent, white text
- Secondary: outlined, accent border
- Ghost: no border, text only
- All: 0.2s hover transition, focus ring for a11y
```

### Layer 7 — File Structure

Define it upfront so Claude doesn't improvise.

```markdown
## File Structure

src/
├── pages/
│ ├── index.astro
│ ├── dashboard.astro
│ └── [...slug].astro
├── layouts/
│ └── BaseLayout.astro
├── components/
│ ├── ui/
│ │ ├── Button.tsx
│ │ ├── Card.tsx
│ │ └── NavBar.tsx
│ ├── sections/
│ │ ├── Hero.tsx
│ │ ├── Features.tsx
│ │ └── Footer.tsx
│ └── layout/
│ └── Container.tsx
├── lib/
│ └── utils.ts
├── styles/
│ └── tokens.css
└── public/
└── fonts/
```

---

## 4. Phase 3 — The Implementation Plan

Never say "build the whole app." Break it into **milestones**, each one testable and demonstrable.

### The 5-Milestone Framework

```
Milestone 1: SKELETON
→ Set up project, install dependencies, create file structure
→ Build layout shell (nav + footer + page containers)
→ Establish design tokens (colors, fonts, spacing)
→ Result: App runs, shows empty structured pages

Milestone 2: CORE CONTENT
→ Build all static pages with real content
→ Implement all components with basic styling
→ No animations, no interactions yet — just the bones
→ Result: Full app is navigable with all content visible

Milestone 3: STYLING & POLISH
→ Apply full design system (typography, colors, spacing)
→ Responsive breakpoints for all pages
→ Hover states, focus states, active states
→ Result: App looks production-ready on all devices

Milestone 4: INTERACTIONS & ANIMATION
→ Scroll-triggered animations
→ Page transitions
→ Micro-interactions (button clicks, card hovers)
→ Loading states and skeleton screens
→ Result: App feels alive and premium

Milestone 5: OPTIMIZATION & DEPLOY
→ Lighthouse audit (aim for 95+ on all metrics)
→ SEO meta tags, Open Graph, favicon
→ Error boundaries and fallback states
→ Final deploy to production
→ Result: App is live and polished
```

---

## 5. Phase 4 — Execution Strategy with Claude Code

### How to Actually Use Claude Code Effectively

**Rule 1: One Milestone Per Session**

Don't try to build the whole app in one long conversation. Start a new session for each milestone. At the start of each session, reference your `CLAUDE.md`:

```
Read the CLAUDE.md file first, then let's work on Milestone 2: Core Content.
Start by building the Hero section component.
```

**Rule 2: Use CLAUDE.md as Your Persistent Brain**

Create a `CLAUDE.md` file in your project root. This is the file Claude Code reads automatically at the start of every session.

```markdown
# CLAUDE.md

## Project: [App Name]

## Current Milestone: 2 — Core Content

## Last Completed: NavBar, Footer, Layout shell

## Commands

- `npm run dev` → starts dev server on port 3000
- `npm run build` → production build
- `npm run lint` → linting

## Rules

- Always use TypeScript
- Always use Tailwind for styling
- Components go in src/components/
- No inline styles
- Mobile-first responsive design
- Commit after each major component is complete

## Current Task

Build the Hero section with animated headline reveal.
See design spec in docs/DESIGN.md for colors and typography.
```

**Rule 3: Prompt in Layers, Not Monoliths**

Bad:

```
Build me a full landing page with hero, features, pricing, testimonials,
FAQ, and footer with animations and responsive design.
```

Good:

```
Let's build the Hero section for the landing page.

Requirements:
- Full viewport height
- Centered headline: "Yesterday's cries, Tomorrow Laughs."
- Font: 5rem, weight 700, letter-spacing -0.03em
- Subtitle underneath in secondary color
- Single CTA button below
- Subtle gradient background animation
- Fade-in animation on load (stagger headline → subtitle → button)

Reference the design tokens in globals.css for colors and spacing.
```

**Rule 4: Review Before Moving On**

After each component:

```
Before moving on, review what we just built:
1. Does it match the design spec?
2. Is it responsive on mobile?
3. Are there any accessibility issues?
4. Is the code clean and well-organized?

Fix any issues before we proceed to the next component.
```

**Rule 5: Use Checkpoints**

After completing each milestone:

```
Let's do a checkpoint. Run the app and verify:
- [ ] All pages render without errors
- [ ] Navigation works between all routes
- [ ] Responsive on 375px, 768px, 1440px viewports
- [ ] No console errors or warnings
- [ ] Performance is acceptable (no jank or lag)
```

---

## 6. Phase 5 — Iteration & Refinement Loop

Vibe coding is fundamentally iterative. Here's the loop:

```
DESCRIBE → BUILD → REVIEW → REFINE → REPEAT
    ↑                                    |
    └────────────────────────────────────┘
```

### Effective Refinement Prompts

When something doesn't look right:

```
"The spacing between the hero headline and subtitle feels too tight.
Increase it to 24px and make the subtitle font-weight 300 instead of 400."
```

When the vibe is off:

```
"This section feels too corporate. I want it to feel more like a personal
journal — warmer, more intimate. Reduce the max-width to 680px, use serif
fonts for the body text, and add more vertical breathing room between
paragraphs."
```

When you want to explore:

```
"Show me 3 different approaches for the features section:
1. A bento grid layout
2. A horizontal scroll carousel
3. A vertical alternating layout (image left/right)
Just build the structure, no need for real content yet."
```

---

## 7. Pro Patterns & Anti-Patterns

### ✅ Pro Patterns

| Pattern                        | Why It Works                                                         |
| ------------------------------ | -------------------------------------------------------------------- |
| **Define design tokens first** | Every future prompt can reference a shared visual language           |
| **One component per prompt**   | Focused output, easier to review and refine                          |
| **Reference existing files**   | "Match the style of Hero.tsx" keeps things consistent                |
| **Give anti-examples**         | "Don't make it look like a SaaS template" prevents generic output    |
| **Ask for self-review**        | "Review this for accessibility and performance" catches issues early |
| **Use relative terms**         | "Make it feel more spacious" works better than random pixel values   |
| **Commit frequently**          | After every working component, commit so you can always roll back    |

### ❌ Anti-Patterns

| Anti-Pattern                         | What to Do Instead                                    |
| ------------------------------------ | ----------------------------------------------------- |
| **"Build me a full app"**            | Break into milestones and components                  |
| **Vague aesthetics: "make it cool"** | Reference specific sites, colors, typography          |
| **No file structure defined**        | Define it before writing any code                     |
| **Changing tech stack mid-project**  | Lock it in during Phase 1                             |
| **Ignoring mobile until the end**    | Mobile-first from the first component                 |
| **Never testing until "done"**       | Test after every milestone                            |
| **Overloading a single prompt**      | One clear task per prompt, layer complexity gradually |

---

## 8. Templates & Quick References

### Quick-Start Master Prompt Template

Copy and customize this for any project:

```markdown
# [PROJECT NAME] — Build Specification

## Role

You are a senior full-stack developer building a [type] application.
Write clean, production-quality [TypeScript/JavaScript] code.

## Overview

[One paragraph describing the app, its purpose, and its feel.]

## Tech Stack

- Framework: [e.g., Astro / Nuxt / SvelteKit]
- Styling: [e.g., Tailwind CSS / UnoCSS]
- Animations: [e.g., GSAP / Motion One / CSS only]
- Deployment: [e.g., Netlify / Cloudflare Pages]
- Constraints: [e.g., No external APIs, vanilla only, etc.]

## Design System

- Colors: [list key colors with hex codes]
- Fonts: [list font families and weights]
- Spacing: [section padding, max-widths]
- Effects: [border-radius, shadows, transitions]

## Pages

### Page 1: [Name]

- What user sees: [describe]
- What user does: [describe]
- Key components: [list]

### Page 2: [Name]

[...repeat...]

## Components

### <ComponentName />

- Purpose: [what it does]
- Props: [what it accepts]
- States: [default, hover, active, loading, error]

## File Structure

[paste your planned structure]

## Milestones

1. [Skeleton]
2. [Core content]
3. [Styling]
4. [Interactions]
5. [Deploy]
```

### CLAUDE.md Template

```markdown
# CLAUDE.md

## Project

Name: [App Name]
Description: [One line]
Tech: [Framework] + [Styling] + [Key libs]

## Commands

- dev: `npm run dev`
- build: `npm run build`
- lint: `npm run lint`

## Rules

- [Language: TypeScript / JavaScript]
- [Styling approach]
- [File organization rules]
- [Any absolute constraints]

## Status

Current milestone: [#]
Last completed: [component/feature]
Next up: [component/feature]

## Design Reference

See: docs/DESIGN.md (or inline key tokens here)
```

### Prompt Cheat Sheet for Common Tasks

| Task           | Prompt Pattern                                                                                                                             |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| New component  | "Create a `<Name />` component that [does X]. It should accept [props]. Style it with [approach]. Place it in `src/components/[folder]/`." |
| Fix styling    | "The [element] in [component] has [problem]. Change [property] to [value]."                                                                |
| Add animation  | "Add a [type] animation to [element] that triggers on [event]. Duration: [X]s, easing: [curve]."                                           |
| Responsive fix | "On mobile (< 768px), [component] should [change]. Currently it [problem]."                                                                |
| Performance    | "Run a performance audit on [page]. Identify any render-blocking resources, unnecessary re-renders, or heavy assets."                      |
| Refactor       | "Refactor [component] to extract [logic/styling] into a reusable [hook/utility/component]."                                                |

---

## Final Thought

> The best vibe coders don't write more prompts — they write **better** ones.
> Spend 80% of your time on the plan. The building becomes effortless.

---

_Built for vibe coders who treat AI as a creative partner, not just a code generator._
