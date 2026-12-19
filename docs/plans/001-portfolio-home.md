# 001: Portfolio home page

Status: draft
Owner: Leonardo · Planned with: Claude · Builder: Codex Astra

## Goal

Turn `/` into a page that sells Leonardo as a freelance developer, while keeping the blog intact at `/blog/`.

## Out of scope

- 3D or heavy motion. That is a separate plan with its own brief (see [`../briefs/TEMPLATE.md`](../briefs/TEMPLATE.md)), built on top of this page once it works without it.
- Translating blog posts.
- Contact forms or anything that needs a server.

## Before building

The contact details listed under "Still missing" in [`../context.md`](../context.md) must be filled in. Until then, build steps 1 and 2 with the contact section hidden, not with placeholder values.

## Steps

Each step is its own pull request.

### Step 1: free up `/`

- `src/pages/index.astro`: replace the intro and post list with a short placeholder pitch and a link to `/blog/`.
- `src/components/Header.astro`: nav becomes Home / Blog (`/blog/`).
- Give the home page its own description (a new constant, for example `HOME_DESCRIPTION` in `src/consts.ts`) that describes a freelance developer. Leave `SITE_DESCRIPTION` alone: `src/pages/rss.xml.js` uses it for the feed.
- Leave `/blog/`, the post pages, RSS and the sitemap unchanged.

Done when: `npm run build` passes, every existing `/blog/...` URL still resolves, and the home page links to the blog.

### Step 2: portfolio sections

Sections on `/`, in order:

1. **Hero**: name, "Freelance developer", one sentence on what he does, a button that jumps to Contact. While the contact section is hidden, the button and any Contact nav link are hidden too.
2. **Services**: the four services from `context.md`, each with two or three concrete examples taken from his real projects.
3. **Selected work**: five or six project cards (title, one-line summary, tech used, link to the repo or post). Candidates are in `context.md`. Each summary says what was broken or missing, what was built, and what it did. Label personal projects as personal, and use only results that can be backed up; never invent clients or numbers.
4. **About**: a short paragraph in first person.
5. **Contact**: email (`mailto:`), WhatsApp (`https://wa.me/<number>`), LinkedIn.

Implementation notes:

- Project and service data live in one typed file, for example `src/data/portfolio.ts`, so adding a project is a data change.
- Reuse the existing fonts, colours and light/dark handling from `src/styles/global.css`.
- Header gets anchor links to the sections on the home page.

Done when: build passes, the page reads well at 360 px and at 1440 px wide, in light and dark themes, and with JavaScript disabled.

### Step 3: English and Portuguese

- Turn on Astro's i18n routing: English at `/`, Portuguese at `/pt/`.
- Portfolio text comes from `src/i18n/en.ts` and `src/i18n/pt.ts`; no hard-coded copy in components.
- `src/layouts/Page.astro` takes a `lang` prop instead of hard-coding `lang="en"`, and pages emit `hreflang` alternates.
- A language switch in the header links to the same page in the other language.
- Blog posts stay English-only; the Portuguese header links to the same `/blog/`.

Done when: build passes, both `/` and `/pt/` render with their own text, and the switch goes back and forth on every portfolio page.

## Open questions

- **The pitch.** "All sorts of computer work" tells a buyer what you'll accept, not what to hire you for. Suggested lead: one problem you solve, for example "I build web tools and connect the systems your business already uses", with the four services underneath and servers/IT support lower down. Which line do you want?
- **Where 3D goes.** Recommendation: keep this page fast and readable, and put the fancy 3D work on its own demo page (a later plan), linked from Selected work with a still image or short preview. Alternative: a light 3D touch on the hero, loaded after the text. Which do you prefer?
- Should the old photo appear in the hero or About section?
- Which five or six projects go in Selected work?
- Prices or "starting at" ranges on the page, or "ask for a quote" only?
