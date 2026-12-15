# Plan: Staggered Editorial Scroll Animations

**Status**: Draft

## Summary
Upgrade the generic section fade-up into a staggered editorial reveal system for Sections 2–10 (all sections except the hero). Each section becomes a `.reveal-group` observed by the existing `IntersectionObserver`; when it enters the viewport, its key child blocks animate in sequence with a 700ms ease-out rise/slide and small delays. The hero keeps its existing page-load `reveal-on-scroll` fade-up.

## Scope
- **In-Scope**:
  - `assets/styles.css`: add `.reveal-group` / `[data-reveal]` keyframe animation styles, direction variants (`up`, `left`, `right`), delay via `--reveal-delay`, and reduced-motion override. Keep existing `.reveal-on-scroll` styles for the hero.
  - `assets/site.js`: observe `.reveal-on-scroll, .reveal-group` with the existing observer.
  - `index.html`: convert Sections 2, 3, 4, 5, 6, 7, 8, 10 from `reveal-on-scroll` to `reveal-group`, and mark key child blocks with `data-reveal` + `style="--reveal-delay: Xms"`.
- **Out-of-Scope**:
  - Hero (`#heroSection`) animation behavior stays exactly as-is.
  - No scroll-scrubbed/parallax effects, no new libraries, no layout/copy changes.

## Animation System Design
- **Trigger**: Existing `IntersectionObserver` in `assets/site.js` (threshold `0.05`, rootMargin `0px 0px -40px 0px`), adds `is-revealed` and unobserves once.
- **Mechanism**: Use CSS `@keyframes`, not `transition`, so cards with Tailwind `transition-all` / `hover:-translate-y-1` do not conflict with reveal transforms or inherit animation delays on hover.
  - `.js-reveal .reveal-group:not(.is-revealed) [data-reveal] { opacity: 0; }`
  - `.reveal-group.is-revealed [data-reveal] { animation: sectionReveal 0.7s cubic-bezier(0.16, 1, 0.3, 1) backwards; animation-delay: var(--reveal-delay, 0ms); }`
  - Keyframes animate `opacity` 0→1 and `transform: translate3d(var(--reveal-x, 0), var(--reveal-y, 24px), 0)` → `translate3d(0,0,0)`.
  - `backwards` fill ensures hidden state during delay, then releases `transform` after completion so hover transforms work normally.
  - Direction attributes: default/`data-reveal="up"` (`--reveal-y: 24px`), `data-reveal="left"` (`--reveal-x: -24px; --reveal-y: 0`), `data-reveal="right"` (`--reveal-x: 24px; --reveal-y: 0`).
- **Timing**: Duration `0.7s`, easing `cubic-bezier(0.16, 1, 0.3, 1)`, stagger steps `80ms` (headings/blocks) with max delay ~`360ms`.
- **Reduced motion**: Inside `@media (prefers-reduced-motion: reduce)`, disable animation and force `opacity: 1; transform: none;` for `.reveal-group [data-reveal]`.
- **No nested reveal items**: Never put `data-reveal` on both a parent and its descendants (avoids compounded transforms).

## Per-Section Reveal Map
Use `data-reveal` on these direct content elements inside each `.reveal-group` section:

1. **Sections 2 (`#problem-section`)**:
   - Left column children: eyebrow (`left`, 0ms), `h2` (`left`, 80ms), intro `p` (`left`, 160ms), CTA wrapper (`left`, 240ms).
   - Right `<ol>` rows: each `<li>` (`right`, delays 80 / 160 / 240 / 320ms).
2. **Section 3 (`#services`)**:
   - Header wrapper (`up`, 0ms).
   - Four service card root divs (`up`, 80 / 160 / 240 / 320ms).
3. **Section 4 (`#email`)**:
   - Left column: `h2` (`left`, 0ms), intro `p` (`left`, 80ms), three feature cards (`left`, 160 / 220 / 280ms), action-link wrapper (`left`, 360ms).
   - Right illustration inner card (`right`, 120ms).
4. **Section 5 (`#assessment`)**:
   - Centered `h2` (`up`, 0ms), `p` (`up`, 100ms), CTA wrapper (`up`, 200ms). Leave background decor static.
5. **Section 6 (`#setup`)**:
   - Header wrapper (`up`, 0ms).
   - Five step cards (`up`, 80 / 140 / 200 / 260 / 320ms).
6. **Section 7 (domains/web cards, section has no id)**:
   - `#domains` card (`left`, 0ms); `#web` card (`right`, 120ms).
7. **Section 8 (`#why`)**:
   - Header wrapper (`up`, 0ms).
   - Four pillar cards (`up`, 80 / 160 / 240 / 320ms).
8. **Section 10 (`#contact`)**:
   - Left column: `h2` (`left`, 0ms), intro `p` (`left`, 80ms), direct-contacts wrapper (`left`, 160ms).
   - Right form (`right`, 120ms). Leave hidden `#form-success` untouched.

## Implementation Steps
1. Add reveal-group CSS system and reduced-motion handling to `assets/styles.css`.
   - *Dependencies*: None.
2. Update `assets/site.js` observer selector to `.reveal-on-scroll, .reveal-group`.
   - *Dependencies*: None (parallel with Step 1).
3. Update `index.html` sections 2–10: swap `reveal-on-scroll` → `reveal-group` (keep `#heroSection` unchanged) and add `data-reveal` + `--reveal-delay` attributes per the Per-Section Reveal Map.
   - *Dependencies*: Depends on Steps 1 and 2.
4. Audit markup for conflicts (no nested `data-reveal`, no duplicate `--reveal-delay` issues, cards retain hover transitions) and update the plan status.
   - *Dependencies*: Depends on Step 3.

## Relevant Files & Symbols
- `assets/styles.css`: replace/extend "Scroll Reveal Animations" block; keep `.reveal-on-scroll` rules for hero, add `.reveal-group`, `[data-reveal]` variants, `@keyframes sectionReveal`, reduced-motion rule.
- `assets/site.js`: `document.querySelectorAll('.reveal-on-scroll')` (~line 89) → include `.reveal-group`.
- `index.html`: sections at `#problem-section`, `#services`, `#email`, `#assessment`, `#setup`, section 7 cards (`#domains`, `#web`), `#why`, `#contact`; hero `#heroSection` untouched.

## Verification Plan
1. **Static Checks**:
   - `git diff --stat` — only `assets/styles.css`, `assets/site.js`, `index.html` changed.
   - Confirm `#heroSection` still has `reveal-on-scroll` and no `data-reveal`.
   - Confirm sections 2–10 have `reveal-group` and no longer have `reveal-on-scroll`.
2. **Manual Verification** (serve `index.html` locally):
   - Scroll down: each section's blocks cascade in sequentially; cards still lift/change on hover after reveal completes.
   - Scroll back up: revealed sections stay visible (observer unobserves).
   - Reload with reduced-motion enabled: all content visible immediately, no animation.
   - Mobile width: no horizontal scrollbar from left/right reveals; CTA/form remain usable.
   - Hero still fades up on load; no console errors.

## Context & Decisions Log
- **2026-12-15**: User request: "i need a scrole animation on each section, think about this".
- **2026-12-15**: User selected animation approach: **Staggered editorial reveal** (children animate in sequence; subtle directional motion; lightweight IntersectionObserver).
- **2026-12-15**: User selected scope: **All sections except hero** (hero keeps current page-load reveal).

## Key Decisions & Trade-offs
- **Keyframes instead of transitions**: Prevents Tailwind `transition-all`/hover translate classes on cards from fighting reveal transforms or inheriting reveal delays.
- **Dedicated `.reveal-group` class**: Keeps hero's existing section-level fade-up intact without special-case CSS.
- **Section-level trigger with staggered children**: Uses the existing observer with no per-element observers or scroll listeners; lightweight and predictable.
