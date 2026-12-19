# 002: Three.js hero and components

Status: draft
Owner: Leonardo · Planned with: Claude · Builder: Codex Astra
Depends on: [001](001-portfolio-home.md) step 2 (the sections exist and work without 3D).

## Goal

Make the portfolio pages feel impressive with Three.js: a 3D hero and a few 3D touches in other sections. The 3D decorates real content; it never replaces it. Terms used here are defined in [`../3d-vocabulary.md`](../3d-vocabulary.md).

## Out of scope

- A game, or a site where the whole page is one 3D world (see "Someday ideas" in [`../context.md`](../context.md)).
- 3D on blog posts.

## Pick a hero

Choose one (or describe a mix). Each line says what the visitor sees.

| # | Name | What it looks like | Cost |
|---|---|---|---|
| A | **Particle name** | Thousands of glowing points drift in, assemble into "Leonardo" or a logo, and scatter softly around the cursor. | Medium |
| B | **Glass objects** | A few floating frosted-glass or chrome shapes (`{ }`, `</>`, a gear, a terminal window) that slowly turn, catch reflections from a studio HDRI, and lean toward the mouse. | Medium |
| C | **Shader aurora** | A full-width animated gradient that flows like liquid or northern lights behind the headline, reacting gently to the cursor. No models at all. | Low |
| D | **Wireframe grid** | A glowing wireframe landscape or grid with the camera drifting over it; synthwave or blueprint look. | Low–medium |
| E | **Globe** | A stylised globe with a dot on Porto Alegre and arcs to the places clients are; says "remote, works with anyone". | Medium |
| F | **Desk scene** | A small low-poly desk with laptop, server and phone; scrolling moves the camera from object to object, one per service. | High (needs a model) |

Suggestion: **C** or **B** for the first version. They look good on phones, need no custom models, and leave the headline readable. **F** is the most memorable but needs a 3D model made or bought first.

## Pick components

Smaller 3D or motion touches for the other sections. Choose any.

- **Tilt cards**: project cards lean toward the cursor with a light glare across the surface. (CSS-only; cheap.)
- **Service icons**: each service gets a small 3D object that turns slowly and spins once on hover.
- **Scroll reveal**: sections and headlines slide or fade in as they enter the screen.
- **Hero hand-off**: as you scroll past the hero, the 3D shrinks, fades or flies into the next section instead of just scrolling away.
- **Project preview**: hovering a project card shows a small 3D or animated preview (for example, RaceSlop's kart).
- **Cursor glow**: a soft light follows the cursor over dark sections.

## How it must be built

- Plain Three.js, no UI framework. Each piece is an `.astro` component whose client script waits until its canvas is near the screen (`IntersectionObserver`) and then loads Three.js with a dynamic `import()`. (`client:visible` only works on framework components, so it does not apply here.) No React unless a later plan needs it.
- The page text is in the HTML and readable before any 3D loads. The canvas sits behind or beside the content, never on top of links.
- Each 3D piece has a still image fallback, shown when JavaScript is off, WebGL is unavailable, the canvas fails, or `prefers-reduced-motion: reduce` is set.
- Pause rendering when the canvas is off screen or the tab is hidden. Cap pixel ratio at 2.
- Motion that starts on its own either settles within 5 seconds or has a visible, keyboard-reachable pause button (WCAG 2.2.2). Motion that only follows the cursor or scroll is fine.
- Budget: 3D JavaScript and assets under ~3 MB total, loaded after the content; the page stays readable in under 2 s on a mid-range phone.
- Phones: a lighter version (fewer particles, no post-processing, or the still image), decided per piece in the brief.

## Before approval

Leonardo picks a hero and components; Claude writes `briefs/hero.md` from [`../briefs/TEMPLATE.md`](../briefs/TEMPLATE.md) with the moments, colours, references and phone behaviour. This plan is approved only once that brief exists.

## Steps

1. **Prototype.** Astra builds the hero alone with rough settings. Pull requests are not deployed (the Pages workflow only builds them), so the PR includes a short screen recording at desktop and phone width, and Leonardo can look at it locally with `npm run build && npm run preview`. He approves the look and feel or sends changes back into the brief.
2. **Hero, full.** Fallbacks, reduced motion, pause control, phone version, performance budget checked.
3. **Components.** One PR for the chosen components.

## Acceptance checks

- [ ] Content and contact links are readable with JavaScript off and with WebGL disabled.
- [ ] Reduced motion shows the still image or a fade, no large movement.
- [ ] Smooth on a mid-range phone; no scroll jank.
- [ ] Lighthouse performance score for the home page stays at 90 or above on mobile.
- [ ] Checked on the deployed GitHub Pages site.

## Open questions

- Which hero (A–F, or a mix)?
- Which components?
- Colours: keep the current site palette, or a new accent for the 3D (for example a single neon colour on dark)?
- Any sites whose hero you like? Drop screenshots in `briefs/references/` with a line on what you like.
