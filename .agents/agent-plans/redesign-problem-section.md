# Plan: Redesign "The Problem We Solve" Section

**Status**: Done

## Summary
Replace the cluttered Section 2 (`#problem-section`) layout with a calm editorial "diagnosis list" pattern: a two-column split with headline, intro, and CTA on the left, and the four existing diagnostic questions rendered as a single hairline-divided vertical list on the right. Remove the 2x2 boxed card grid, the photo card, the decorative SVG cloud waves, and the overlapping caption card entirely. All existing copy, the section ID, the CTA link, and scroll-reveal behavior are preserved.

## Scope
- **In-Scope**:
  - Restructure only the markup of Section 2 in `index.html` (currently lines 275–368).
  - Visual redesign using existing Tailwind utility classes, DaisyUI 5, and the existing color palette.
  - Preserve the four diagnostic questions verbatim, the main headline and intro paragraph verbatim, and the CTA label/link.
- **Out-of-Scope**:
  - No changes to other sections, header/navigation, footer, JS (`assets/site.js`), or CSS (`assets/styles.css`).
  - Do not delete `assets/image/problem-we-solve.jfif` (it simply becomes unused).
  - No new dependencies, fonts, libraries, or custom CSS.
  - No copy rewriting (unless requested later).

## Design Specification
- **Pattern**: Editorial diagnosis list (light, whitespace-driven, no card grid, no photo, no SVG decoration).
- **Background**: Keep `bg-surface-container-low` from the current section, with `py-12 sm:py-space-xl`, `relative`, `scroll-mt-16`, `reveal-on-scroll`, and `id="problem-section"` (target of the hero scroll cue).
- **Container**: Keep `max-w-[1360px] mx-auto px-4 sm:px-6 lg:px-margin`.
- **Layout**: `grid grid-cols-1 lg:grid-cols-12 gap-space-xl items-start`.
  - **Left column** (`lg:col-span-5`, `space-y-space-md`):
    - Small uppercase eyebrow label: `THE PROBLEM WE SOLVE` in `text-xs font-bold uppercase tracking-[0.2em] text-[#0078D4]` (optional subtle editorial hierarchy; can use amber `text-amber-600` instead if blue feels weak).
    - Existing `h2` headline verbatim: "Managing your digital presence should not depend on technical guesswork." Keep `text-3xl sm:text-4xl lg:text-5xl font-bold text-on-surface tracking-tight leading-[1.15]`.
    - Existing intro paragraph verbatim: "When critical technical layers are fragmented between developers, domain registrars, and email hosts, business owners face blind spots." Keep `text-base text-on-surface-variant max-w-2xl leading-relaxed`.
    - Existing CTA anchor verbatim, href `#assessment`, same amber button styling (`bg-[#F59E0B] hover:bg-[#d97706] text-[#061329] ... rounded shadow font-bold`) with arrow SVG.
  - **Right column** (`lg:col-span-7`):
    - Convert the four numbered cards into a semantic ordered list `<ol>` with hairline dividers: `border-y border-slate-200/80 divide-y divide-slate-200/80`.
    - Each `<li>` is a clean row: `flex items-start gap-4 sm:gap-5 py-5 sm:py-6`, no background card, no shadow, no hover lift. Optional subtle `group` + `group-hover:text-[#0078D4]` on the question text only.
    - Row marker: compact blue numeral `01`–`04` (`flex-shrink-0 w-8 pt-0.5 text-xs font-bold tracking-widest text-[#0078D4] tabular-nums`) — or a minimal warning/diagnostic icon in the same reserved width; keep it monochrome and consistent across all rows.
    - Question text: existing four questions verbatim, styled `text-base sm:text-lg font-semibold text-on-surface leading-snug` with `max-w-2xl`:
      1. "Who actually owns and controls your company domain?"
      2. "Can you quickly add or suspend an employee email account?"
      3. "Is your business protected against email spoofing and weak account security?"
      4. "If your current developer disappeared tomorrow, could you recover your website?"
- **Remove**: The 2x2 grid of white rounded cards, the entire right-column photo card (`assets/image/problem-we-solve.jfif`), the inline cloud-wave `<svg>` with `#cloudMistGrad`, and the overlapping "Zero guesswork. Full executive ownership in company hands." caption block.
- **Accessibility**: Decorative arrow SVG gets `aria-hidden="true"`; list is a real `<ol>`/`<li>`; maintain single `h2`; no color-only meaning.
- **Responsive**: Single column below `lg` (text/CTA then list, or list between intro and CTA if cleanly achievable with grid ordering); 5/7 split at `lg`. No horizontal overflow at 360px.

## Implementation Steps

### Phase 1: Redesign Section 2 Markup
1. Replace the inner content of `<section id="problem-section">` in `index.html` with the editorial diagnosis list layout described above.
   - *Details*: Keep the `<section>` attributes/classes (`w-full py-12 sm:py-space-xl scroll-mt-16 relative bg-surface-container-low reveal-on-scroll`). Update the inline HTML comment if helpful. Keep existing Tailwind theme tokens (`text-on-surface`, `text-on-surface-variant`, `gap-space-xl`, `space-y-space-md`) and amber CTA classes consistent with other sections.
   - *Dependencies*: None.
2. Remove the now-unused photo card, cloud-wave SVG, and caption card markup from the section.
   - *Details*: Do not remove the image file from `assets/image/`. Verify no other references to `problem-we-solve.jfif` or `cloudMistGrad` remain.
   - *Dependencies*: Depends on Step 1.
3. Polish responsive and interaction classes (hover states, mobile spacing, button width).
   - *Details*: On mobile keep CTA `w-full sm:w-auto`; ensure list rows have comfortable padding and dividers align with left column. Keep all motion to the existing section-level `reveal-on-scroll`; avoid per-card animations.
   - *Dependencies*: Depends on Step 2.

## Relevant Files & Symbols
- `index.html`: Section 2 block (`<!-- 2. SECTION 2: THE PROBLEM WE SOLVE -->`, currently lines 275–368) — the only file to modify.
- `assets/styles.css`: Reference only for `.reveal-on-scroll` and theme tokens; no changes expected.
- `assets/site.js`: Reference only for the `IntersectionObserver` reveal logic; no changes expected.
- `assets/image/problem-we-solve.jfif`: Becomes unused; leave in place.
- `index.html` hero scroll cue (line ~181): Confirms `href="#problem-section"` must continue to work.

## Verification Plan
1. **Automated / Static Checks**:
   - `git diff --stat` — confirm only `index.html` changed.
   - Search `index.html` for `problem-we-solve.jfif` and `cloudMistGrad` — expect zero matches.
   - Serve locally (e.g., `python -m http.server 8000`) and open `http://localhost:8000/index.html`.
2. **Manual Verification**:
   - Desktop (1440px): section reads as two clean columns, left text/CTA + right hairline list, no boxed card grid or photo; comfortable whitespace.
   - Tablet (768px) and mobile (375px): single column, no overflow, CTA full-width on mobile, list readable.
   - Click hero "Scroll" cue → lands on Section 2 (`#problem-section`) with correct scroll offset.
   - Click "Request a Digital Presence Review" → navigates to `#assessment`.
   - Scroll into section → reveal animation still triggers once; no console errors.
   - Check keyboard focus visible on CTA link.

## Context & Decisions Log
- **2026-12-14**: User request: "in this website, the `SECTION 2: THE PROBLEM WE SOLVE` is so busy and not looking pleasant, think of another design patern for it".
- **2026-12-14**: User selected design pattern: **Editorial diagnosis list** (calm light split; left headline/intro/CTA; right 4 questions as single vertical hairline list; remove 2x2 cards and cloud-wave/photo card).
- **2026-12-14**: User selected photo treatment: **Remove it entirely** (delete photo card markup; keep asset file unused).

## Key Decisions & Trade-offs
- **Remove card grid for a single hairline list**: Eliminates visual competition between four boxes and removes the false implication of sequence (numbers are used only as quiet markers).
- **Remove photo card & SVG cloud waves**: The decorative photograph, wave SVG, and duplicated caption were the main sources of visual clutter; typography and spacing carry the section instead.
- **Keep copy and CTA unchanged**: Redesign is structural/visual only, minimizing risk and preserving messaging.
- **Reuse existing tokens and patterns**: Matches the rest of the Tailwind/DaisyUI page with no new CSS or JS.
