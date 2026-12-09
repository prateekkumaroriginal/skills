---
name: notes
description: Deploy an HTML page to the notes site.
disable-model-invocation: true
---

This skill only deploys a page. Write the page with `html-plans`, not here.

The notes site is the repo `prateekkumaroriginal/notes`, usually at `~/PRATEEK/projects/notes`. Clone it if it is missing. Pull before changing anything.

1. Put the page at the repo root as `<kebab-case-slug>.html`. Use a folder named after the slug only when the page has its own assets.
2. Link the page on the homepage, `index.html`, inside the folder that fits it. Make a new folder only when asked or when nothing fits.
3. Add a clean-URL rewrite for it in `vercel.json`, like the existing ones.
4. Commit and push only the files for this page.
5. Do not deploy with the Vercel CLI unless the user asks for it.
6. Return the deployed URL: `https://notes-roan-sigma-72.vercel.app/<slug>`. Vercel deploys on push, so check it returns HTTP 200 before reporting it. If it doesn't yet, say the deploy is still pending and give the URL anyway.
