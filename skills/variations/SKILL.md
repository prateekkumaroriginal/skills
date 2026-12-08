---
name: variations
description: Show labeled design variations inline for the user to pick from.
disable-model-invocation: true
---

1. Make the number of variations asked for. Default to 5.
2. Label them 1, 2, 3, ... so the user can pick by number. Give each a short name at most.
3. Show them inline here as a rendered HTML preview, one after another. Not images, not only a file path.
4. Make each one genuinely different from the others, not the same design with different colors.
5. Build them from the project's real components, tokens, icons and assets. No placeholder shapes or made-up icons.
6. Show only the element in question on its real page background. Not the full page.
7. Build every effect in: hover, focus, animations and transitions should be live. Give animations a replay control.
8. No descriptions, captions or subtexts under the variations.
9. Do not change project code while showing variations.

# Rounds

- The user answers with numbers, like "like 2, 6. hate 3, 7". Drop what they hate, iterate on what they like, and keep what they accept.
- Keep numbering going across rounds (round 2 starts at 11 if round 1 ended at 10), so earlier numbers stay valid.
- Implement only the variation the user picks, and only when they say so.
