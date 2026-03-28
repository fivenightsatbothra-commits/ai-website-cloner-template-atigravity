---
description: Reverse-engineer and clone any website as a pixel-perfect Next.js rebuild. Extracts assets, CSS, content, and behaviors via browser automation, writes component specs, and builds each section. Use when the user wants to clone, replicate, rebuild, or reverse-engineer any website. Provide the target URL.
---

# Clone Website Workflow

You are about to reverse-engineer and rebuild a website as a pixel-perfect clone using the pre-scaffolded Next.js 16 + shadcn/ui + Tailwind CSS v4 project in this workspace.

This is a **foreman walking the job site** — as you inspect each section of the page, you write a detailed specification file, then build the component with all the exact values. Extraction and construction proceed section-by-section.

---

## Pre-Flight

1. **Browser is available.** You will use the `browser_subagent` tool for all browser automation (navigating, screenshotting, executing JS to extract styles). Test it immediately by navigating to the target URL.
2. **Read `TARGET.md`** for URL and scope. If the user provided a URL directly, update `TARGET.md` with it.
3. **Verify the base project builds:** Run `npm run build`. The Next.js + shadcn/ui + Tailwind v4 scaffold should already be in place. If `node_modules` is missing, run `npm install` first.
4. **Create output directories** if they don't exist:
   ```
   mkdir -p docs/research docs/research/components docs/design-references scripts
   ```

---

## Guiding Principles

These are the truths that separate a successful clone from a "close enough" mess. Internalize them.

### 1. Completeness Beats Speed
Every component must receive **everything** it needs to be built perfectly: screenshot, exact CSS values, downloaded assets with local paths, real text content, component structure. If you have to guess anything — a color, a font size, a padding value — you have failed at extraction. Take the extra minute to extract one more property.

### 2. Small Tasks, Perfect Results
Look at each section and judge its complexity. A simple banner? Build it in one go. A complex section with 3 card variants, each with unique hover states? Build each card variant separately, then the section wrapper. When in doubt, make it smaller.

**Complexity budget:** If a component spec exceeds ~150 lines, the section is too complex. Break it into smaller pieces.

### 3. Real Content, Real Assets
Extract the actual text, images, videos, and SVGs from the live site. Use `element.textContent`, download every `<img>` and `<video>`, extract inline `<svg>` elements as React components. This is a clone, not a mockup.

**Layered assets matter.** A section that looks like one image is often multiple layers — a background gradient, a foreground PNG, an overlay icon. Inspect each container's full DOM tree.

### 4. Foundation First
Nothing can be built until the foundation exists: global CSS with the target site's design tokens (colors, fonts, spacing), TypeScript types, and global assets. This is sequential and non-negotiable.

### 5. Extract How It Looks AND How It Behaves
A website is not a screenshot — it's a living thing. For every element, extract its **appearance** (exact computed CSS via `getComputedStyle()`) AND its **behavior** (what changes, what triggers the change, and how the transition happens).

Examples of behaviors to watch for:
- Navbar that shrinks/changes on scroll
- Elements that animate into view on scroll (fade-up, slide-in, stagger)
- Scroll-snap sections
- Parallax layers
- Hover states with transitions
- Dropdowns, modals, accordions with enter/exit animations
- Auto-playing carousels
- Tabbed/pill content that cycles
- Scroll-driven tab switching (IntersectionObserver)
- Smooth scroll libraries (Lenis, Locomotive — check for `.lenis` class)

### 6. Identify the Interaction Model Before Building
Before building any interactive section, definitively answer: **Is it driven by clicks, scrolls, hovers, time, or a combination?**

How to determine:
1. **Don't click first.** Scroll through the section slowly and observe if things change on their own.
2. If they do → scroll-driven. Extract the mechanism.
3. If nothing changes on scroll → click/hover to test.
4. Document the interaction model explicitly in the spec.

### 7. Extract Every State, Not Just the Default
Many components have multiple states — tabs show different cards, headers look different at different scroll positions. Extract ALL states.

For tabbed content: Click each tab via the browser, extract content per state.
For scroll-dependent elements: Capture styles at scroll position 0, scroll past the trigger, capture again, diff them.

### 8. Spec Files Are the Source of Truth
Every component gets a specification file in `docs/research/components/` BEFORE being built. This file is the contract. It is not optional.

### 9. Build Must Always Compile
After building each component, verify `npx tsc --noEmit` passes. After assembling the page, verify `npm run build` passes. A broken build is never acceptable.

---

## Phase 1: Reconnaissance

Use `browser_subagent` to navigate to the target URL.

### Screenshots
- Take **full-page screenshots** at desktop (1440px) and mobile (390px) viewports
- Save to `docs/design-references/` with descriptive names
- These are your master reference

### Global Extraction
Extract these from the page using `browser_subagent` to run JavaScript:

**Fonts** — Run JS to inspect `<link>` tags for Google Fonts or self-hosted fonts. Check computed `font-family` on key elements. Document every family, weight, and style.

**Colors** — Extract the color palette from computed styles. Use this JS via browser_subagent:
```javascript
JSON.stringify([...new Set([...document.querySelectorAll('*')].slice(0, 300).flatMap(el => {
  const cs = getComputedStyle(el);
  return [cs.color, cs.backgroundColor, cs.borderColor].filter(c => c && c !== 'rgba(0, 0, 0, 0)');
}))]);
```

**Favicons & Meta** — Download favicons, apple-touch-icons, OG images to `public/seo/`.

**Global UI patterns** — Custom scrollbar hiding, scroll-snap, keyframe animations, backdrop filters, smooth scroll libraries.

### Mandatory Interaction Sweep
This is a dedicated pass AFTER screenshots and BEFORE component extraction.

**Scroll sweep:** Use `browser_subagent` to scroll the page slowly from top to bottom. At each section, observe:
- Does the header change appearance? Record the scroll position.
- Do elements animate into view? Record which ones and the animation type.
- Does a sidebar or tab indicator auto-switch as you scroll?
- Are there scroll-snap points?

**Click sweep:** Click every interactive element:
- Every button, tab, pill, link, card
- Record what happens: content change? modal? dropdown?
- For tabs: click EACH ONE and record the content for each state

**Hover sweep:** Hover over interactive elements:
- Buttons, cards, links, images, nav items
- Record what changes: color, scale, shadow, underline, opacity

**Responsive sweep:** Test at 3 viewport widths:
- Desktop: 1440px
- Tablet: 768px
- Mobile: 390px

Save all findings to `docs/research/BEHAVIORS.md`.

### Page Topology
Map out every distinct section from top to bottom. Document:
- Their visual order
- Which are fixed/sticky overlays vs. flow content
- The overall page layout
- Dependencies between sections
- The interaction model of each section

Save as `docs/research/PAGE_TOPOLOGY.md`.

---

## Phase 2: Foundation Build

Do this sequentially — it touches many files:

1. **Update fonts** in `layout.tsx` to match the target site
2. **Update globals.css** with the target's color tokens, spacing, keyframe animations, utility classes, and global scroll behaviors
3. **Create TypeScript interfaces** in `src/types/` for observed content structures
4. **Extract SVG icons** — find all inline `<svg>` elements, deduplicate, save as React components in `src/components/icons.tsx`
5. **Download global assets** — write and run a Node.js script (`scripts/download-assets.mjs`) that downloads all images, videos, and binary assets to `public/`. Use this pattern via `browser_subagent`:

```javascript
JSON.stringify({
  images: [...document.querySelectorAll('img')].map(img => ({
    src: img.src || img.currentSrc,
    alt: img.alt,
    width: img.naturalWidth,
    height: img.naturalHeight,
    parentClasses: img.parentElement?.className,
    siblings: img.parentElement ? [...img.parentElement.querySelectorAll('img')].length : 0,
    position: getComputedStyle(img).position,
    zIndex: getComputedStyle(img).zIndex
  })),
  videos: [...document.querySelectorAll('video')].map(v => ({
    src: v.src || v.querySelector('source')?.src,
    poster: v.poster, autoplay: v.autoplay, loop: v.loop, muted: v.muted
  })),
  backgroundImages: [...document.querySelectorAll('*')].filter(el => {
    const bg = getComputedStyle(el).backgroundImage;
    return bg && bg !== 'none';
  }).map(el => ({
    url: getComputedStyle(el).backgroundImage,
    element: el.tagName + '.' + el.className?.split(' ')[0]
  })),
  svgCount: document.querySelectorAll('svg').length,
  fonts: [...new Set([...document.querySelectorAll('*')].slice(0, 200).map(el => getComputedStyle(el).fontFamily))],
  favicons: [...document.querySelectorAll('link[rel*="icon"]')].map(l => ({ href: l.href, sizes: l.sizes?.toString() }))
});
```

6. **Verify:** `npm run build` passes

---

## Phase 3: Component Specification & Build

This is the core loop. For each section in your page topology (top to bottom):

### Step 1: Extract
For each section, use `browser_subagent` to:

1. **Screenshot** the section in isolation (scroll to it, screenshot)
2. **Extract CSS** for every element using this script (replace SELECTOR):

```javascript
(function(selector) {
  const el = document.querySelector(selector);
  if (!el) return JSON.stringify({ error: 'Element not found: ' + selector });
  const props = [
    'fontSize','fontWeight','fontFamily','lineHeight','letterSpacing','color',
    'textTransform','textDecoration','backgroundColor','background',
    'padding','paddingTop','paddingRight','paddingBottom','paddingLeft',
    'margin','marginTop','marginRight','marginBottom','marginLeft',
    'width','height','maxWidth','minWidth','maxHeight','minHeight',
    'display','flexDirection','justifyContent','alignItems','gap',
    'gridTemplateColumns','gridTemplateRows',
    'borderRadius','border','borderTop','borderBottom','borderLeft','borderRight',
    'boxShadow','overflow','overflowX','overflowY',
    'position','top','right','bottom','left','zIndex',
    'opacity','transform','transition','cursor',
    'objectFit','objectPosition','mixBlendMode','filter','backdropFilter',
    'whiteSpace','textOverflow','WebkitLineClamp'
  ];
  function extractStyles(element) {
    const cs = getComputedStyle(element);
    const styles = {};
    props.forEach(p => { const v = cs[p]; if (v && v !== 'none' && v !== 'normal' && v !== 'auto' && v !== '0px' && v !== 'rgba(0, 0, 0, 0)') styles[p] = v; });
    return styles;
  }
  function walk(element, depth) {
    if (depth > 4) return null;
    const children = [...element.children];
    return {
      tag: element.tagName.toLowerCase(),
      classes: element.className?.toString().split(' ').slice(0, 5).join(' '),
      text: element.childNodes.length === 1 && element.childNodes[0].nodeType === 3 ? element.textContent.trim().slice(0, 200) : null,
      styles: extractStyles(element),
      images: element.tagName === 'IMG' ? { src: element.src, alt: element.alt, naturalWidth: element.naturalWidth, naturalHeight: element.naturalHeight } : null,
      childCount: children.length,
      children: children.slice(0, 20).map(c => walk(c, depth + 1)).filter(Boolean)
    };
  }
  return JSON.stringify(walk(el, 0), null, 2);
})('SELECTOR');
```

3. **Extract multi-state styles** — for elements with multiple states, capture both states and diff
4. **Extract real content** — all text, alt attributes, aria labels
5. **Identify assets** — which images/videos from `public/`, which icons from `icons.tsx`
6. **Assess complexity** — how many distinct sub-components?

### Step 2: Write the Component Spec File
Create a spec in `docs/research/components/<component-name>.spec.md`:

```markdown
# <ComponentName> Specification

## Overview
- **Target file:** `src/components/<ComponentName>.tsx`
- **Screenshot:** `docs/design-references/<screenshot-name>.png`
- **Interaction model:** <static | click-driven | scroll-driven | time-driven>

## DOM Structure
<Element hierarchy>

## Computed Styles (exact values from getComputedStyle)
### Container
- display: ...
- padding: ...

### <Child element>
- fontSize: ...
- color: ...

## States & Behaviors
### <Behavior name>
- **Trigger:** <exact mechanism>
- **State A (before):** ...
- **State B (after):** ...
- **Transition:** ...

### Hover states
- **<Element>:** <property>: <before> → <after>, transition: <value>

## Per-State Content (if applicable)
### State: "Tab 1"
- Title: "..."
- Cards: [...]

## Assets
- Background: `public/images/<file>`
- Icons: <ArrowIcon>, <SearchIcon>

## Text Content (verbatim)
<All text from the live site>

## Responsive Behavior
- **Desktop (1440px):** <layout>
- **Tablet (768px):** <changes>
- **Mobile (390px):** <changes>
```

### Step 3: Build the Component
With the spec file written, build the React component at the target path. Use:
- Exact CSS values from the spec (not approximate Tailwind classes)
- Real content from the spec
- Real asset paths from `public/`
- Shared components: `icons.tsx`, `cn()` from utils, shadcn primitives

After building, verify: `npx tsc --noEmit`

### Step 4: Move to Next Section
Repeat Steps 1–3 for every section in the page topology.

### Pre-Build Checklist
Before building ANY component, verify:
- [ ] Spec file written with ALL sections filled
- [ ] Every CSS value is from `getComputedStyle()`, not estimated
- [ ] Interaction model identified and documented
- [ ] For stateful components: every state's content captured
- [ ] For scroll-driven: trigger, before/after styles, transition recorded
- [ ] For hover states: before/after values and transition timing recorded
- [ ] All images identified (including overlays/layered compositions)
- [ ] Responsive behavior documented for desktop and mobile
- [ ] Text content is verbatim, not paraphrased

---

## Phase 4: Page Assembly

After all sections are built, wire everything together in `src/app/page.tsx`:

- Import all section components
- Implement the page-level layout from your topology doc
- Connect real content to component props
- Implement page-level behaviors: scroll snap, scroll animations, smooth scroll
- **Verify:** `npm run build` passes clean

---

## Phase 5: Visual QA Diff

After assembly, do NOT declare the clone complete. Use `browser_subagent` for comparison:

1. Open the original site and take a screenshot at 1440px
2. Open your clone (`npm run dev` at localhost:3000) and screenshot at 1440px
3. Compare section by section, top to bottom
4. Repeat at 390px mobile
5. For each discrepancy:
   - Check the spec file — was the value extracted correctly?
   - If wrong: re-extract, update spec, fix component
   - If spec was right but build is wrong: fix component to match spec
6. Test all interactive behaviors: scroll, click tabs, hover
7. Verify smooth scroll, header transitions, tab switching, animations

Only after this visual QA pass is the clone complete.

---

## What NOT to Do

- **Don't build click-based tabs when the original is scroll-driven (or vice versa).** Determine the interaction model FIRST.
- **Don't extract only the default state.** Click every tab and extract each state.
- **Don't miss overlay/layered images.** Check every container's DOM tree.
- **Don't build mockup components for content that's actually videos.** Check for `<video>`, Lottie, or canvas first.
- **Don't approximate CSS classes.** Extract exact computed values.
- **Don't build everything in one monolithic commit.** Build incrementally with verified builds.
- **Don't skip asset extraction.** Without real images and fonts, the clone looks fake.
- **Don't give too much scope to a single build step.** If the spec is getting long, break the section up.
- **Don't bundle unrelated sections.** Each section gets its own spec and component.
- **Don't skip responsive extraction.** Test at 1440, 768, and 390.
- **Don't forget smooth scroll libraries.** Check for Lenis or similar.
- **Don't build without a spec file.** The spec forces exhaustive extraction.

---

## Completion

When done, report:
- Total sections built
- Total components created
- Total spec files written (should match components)
- Total assets downloaded (images, videos, SVGs, fonts)
- Build status (`npm run build` result)
- Visual QA results (any remaining discrepancies)
- Any known gaps or limitations
