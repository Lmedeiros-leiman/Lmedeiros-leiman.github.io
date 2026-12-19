# Brief: <name>

Status: draft
Plan: <link to the plan in ../plans/ this brief belongs to>

Copy this file to `briefs/<name>.md` and fill it in. Words for effects are in [`../3d-vocabulary.md`](../3d-vocabulary.md). Anything not yet decided is marked **Open:** so the builder can tell a requirement from a suggestion.

## Why this page exists

One or two sentences: who sees it and what they should think or do after.

## References

Links or files in `references/`, each with one line on exactly what to take from it.

- <link or file>: <what to take: the motion, the colours, the layout, the camera...>

## Moments

One block per moment, in the order a visitor meets them.

### Moment 1: <name>

- **Start:**
- **Action:**
- **Change:**
- **End:**
- **Phone:**
- **Reduced motion / no 3D:**
- **Text on screen:** <the actual words, in English and Portuguese>

## Assets

Models, images, video, fonts: which exist, where they are, and which the builder may find or make. The builder must not use assets with unclear licences.

## Limits

- Performance budget: <default: readable in under 2 s on a mid-range phone; 3D under ~3 MB, loaded after the content>
- Must work with JavaScript off: <what shows instead>
- Browsers and devices that must work:

## Builder's freedom

What the builder may decide alone (exact easing, colour shades, library choice...) and what needs approval first.

## Milestones

1. **Prototype**: one representative moment with rough assets, in a PR for review. Feel and framing get approved here, before anything else is built.
2. **Full build**: all moments, real assets, fallbacks.
3. **Polish**: performance, phone testing, accessibility checks.

## Acceptance checks

- [ ] Content and contact links are readable with JavaScript off.
- [ ] Reduced motion setting is respected.
- [ ] Works by keyboard and by touch, not only with a mouse.
- [ ] Tested on a real phone and on a throttled connection.
- [ ] Checked on the deployed GitHub Pages site, not only locally.
- [ ] No invented clients, numbers or results in the text.
