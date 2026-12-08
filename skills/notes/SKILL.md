---
name: notes
description: Publish an HTML page to the notes site.
disable-model-invocation: true
---

The notes site is the repo `prateekkumaroriginal/notes`, usually at `~/PRATEEK/projects/notes`. Clone it if it is missing. Pull before changing anything.

1. Read its `AGENTS.md`, `DESIGN.md` and `COLORS.md` and follow them. Take colors and styling from the existing pages.
2. Write the content with `unslop`. No fluff, metadata or subtexts that a reader does not need.
3. Save the page at the repo root as `<kebab-case-slug>.html`. Use a folder named after the slug only when the page has its own assets.
4. Link the page on the homepage, `index.html`, inside the folder that fits it. Make a new folder only when asked or when nothing fits.
5. Add a clean-URL rewrite for it in `vercel.json`, like the existing ones.
6. Deploy with the Vercel CLI from the repo root: `vercel --prod`.
7. Commit and push only the files for this page. Pages that are deployed but not committed get lost on the next deploy.
8. Open the live URL to check that it loads, then give it to the user.
