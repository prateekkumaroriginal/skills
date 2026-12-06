---
name: elementation
description: Use after a motion-graphic video's script is confirmed, to list every element the script calls for and get the video's look approved from one HTML page of its elements before style frames or animation.
---

# Elementation

**Elementation** turns a confirmed script into the video's cast of elements and one HTML page that shows their look. It is the user's first look at the video, so it stays small: one composed frame, the palette and type, and each element kind once in its resting state, approved before any further visual work. Everything later (style frames, beat sheet, cuts) draws elements as approved here.

Render with the same renderer and assets the video will use, at the video's resolution, so what the user approves is what the cuts will show. In a `director` project that is the kit in `src/`, with stills from `render.mjs --stills`.

Inputs: `brief.md` and the confirmed `script.md`. Outputs go in the project folder:

```
style.md                 palette, type, inventory, and each element kind's look
style/elements.html      the page the user approves from
style/frames/look.png    the composed frame
style/frames/type-<n>.png  one sample line per text size
style/frames/icons.png   every Lucide icon in a bare grid
style/frames/icons-blind.png  the same grid, shuffled
style/frames/el-<kind>.png  one tile per element kind
style/vendor/<name>.svg  each official vendor icon, as published
```

## Steps

### 1. Inventory

List every element the script's **On screen** lines call for, grouped by kind: actors (cards, windows, devices), messages (pills, bubbles, packets), connections (lines, lanes), text (titles, labels, code) and emphasis (rings, highlights, cursors). Give each its role in one line, and mark it **icon** or **word**. An element gets an icon when a viewer would name it from a familiar picture (a server, a user, a lock, a file, a clock); the term the video teaches, numbers and abstract ideas stay words. Draw every icon from one family at one stroke weight: the kit's Lucide set.

**Official icons.** A real vendor's product or service (an AWS or Azure service) takes the vendor's official architecture icon instead of a Lucide one, from [AWS](https://aws.amazon.com/architecture/icons/) or [Azure](https://learn.microsoft.com/en-us/azure/architecture/icons/). Draw it as published (its own colours and proportions, uncropped) and only for that service. These are filled SVGs: the kit draws them with `svgImage`, and they enter and move like images rather than drawing on.

Done when every On screen line maps to listed elements and each element is marked.

### 2. Stills

Render these stills:

- **Look frame**: the script's busiest scene composed in full, with real labels, icons and text, so it shows as many element kinds as one frame can hold.
- **Type samples**: one strip per text size, a real line from the script in that size, weight and colour, as `type-<n>.png`. The strip holds only the sample; its name and size go in the page as text.
- **Icon grid**: every Lucide icon-marked element's icon in one row of equal cells, at the size it has in the video and with no labels, as `icons.png`; and the same grid in shuffled order as `icons-blind.png`. Official vendor icons are not on either grid.
- **Element tiles**: one per inventoried element kind, showing that element alone on the video's background in its resting state, with real content, drawn at the size it has in the video and cropped close. Other states and motion belong to style frames.

Every reading text is at least 28 px at 1080p, so it stays legible at 480×270. Copy each official vendor icon's SVG to `style/vendor/`. Done when the look frame is rendered at output resolution, every text size has a strip and every inventoried kind has a tile.

### 3. Icon check

Official vendor icons skip this check, since each stands for its own named service. Give a fresh subagent only `icons-blind.png`, with no script or labels, and ask it to name each icon in a word or two. Every icon it names wrongly becomes a word, or takes a different icon that passes a recheck. Done when every icon left on the sheet was named correctly, and both grids are re-rendered without the ones that became words.

### 4. Elements page

Write `style/elements.html`, a single self-contained page that shows, in this order:

1. the look frame at full width;
2. the palette as HTML: for each colour a swatch, its hex value as selectable text and the meaning it carries;
3. the type: each strip with its use, family, size and weight as text beside it;
4. the icon grid (`icons.png`), with each icon's element name and icon name as text in a matching row of cells beneath it;
5. the official vendor icons, each `style/vendor/<name>.svg` shown at about 72 px with its service name and the elements that use it;
6. the inventory, grouped by kind as in step 1, with each element's tile, name and one-line role.

Reference the stills and SVGs by relative path (`frames/look.png`, `vendor/s3.svg`) so the page opens straight from disk with no server, and keep CSS inline with no external fonts or scripts. Give the page the video's background colour so the tiles sit on it as they will in the video. Facts (colour values, names, sizes, roles) are page text so the user can copy and search them; anything drawn is a renderer still or the vendor's own SVG. Never redraw an element, text sample or icon in HTML or CSS, because the user must approve what the renderer draws.

Done when the page opens from disk and shows every still and vendor SVG.

### 5. Approval

Show the user the elements page, in the harness's HTML preview when it has one and otherwise by giving its path, and ask what to change. Revise the stills, rebuild the page and show it again until the user explicitly approves the look. Then write `style.md` with:

- the palette with meanings and the type sizes;
- the inventory, and for each element kind its look (shape, fill, stroke, radius, icon, type), taken from its tile;
- the **icon list**: each icon-marked element and its icon name;
- a **Motion** section that says motion is not yet approved.

Done when the user has explicitly approved the look and `style.md` gives every inventoried element kind a look.

## Later changes

When feedback on a cut is about how a kind of element looks (every pill, every card) and the project has no style frames, update the look frame and that kind's tile, rebuild the elements page, get it approved, update `style.md`, then carry the change into the cut.
