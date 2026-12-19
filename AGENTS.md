## Writing posts

Writing or editing anything in `src/content/blog`: read `.agents/skills/blog-writing/SKILL.md` first, and run `npm run check:writing` on the posts you changed before opening a pull request.

## Development

When starting the dev server, use background mode:

```
astro dev --background
```

Manage the background server with `astro dev stop`, `astro dev status`, and `astro dev logs`.

## Documentation

Full documentation: https://docs.astro.build

Consult these guides before working on related tasks:

- [Adding pages, dynamic routes, or middleware](https://docs.astro.build/en/guides/routing/)
- [Working with Astro components](https://docs.astro.build/en/basics/astro-components/)
- [Using React, Vue, Svelte, or other framework components](https://docs.astro.build/en/guides/framework-components/)
- [Adding or managing content](https://docs.astro.build/en/guides/content-collections/)
- [Adding styles or using Tailwind](https://docs.astro.build/en/guides/styling/)
- [Supporting multiple languages](https://docs.astro.build/en/guides/internationalization/)

## Plans and context

Read `docs/context.md` before starting work. Build only plans in `docs/plans/` whose status is `approved`, one plan step per pull request, and update the plan's status when you open and when you finish the PR. Interactive or 3D work follows its brief in `docs/briefs/`. See `docs/README.md` for how the folder works.
