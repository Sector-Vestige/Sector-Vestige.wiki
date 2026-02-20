# Art and Spriting Guidelines

So you want to contribute art to Vestige? Great!
This page will walk you through the guidelines to make sure your contribution goes smoothly without needing revisions.
If you have questions, reach out to the maintaining team on Discord.

---

## Table of Contents

- [Creating Sprites](#creating-sprites)
- [File and Folder Naming](#file-and-folder-naming)
- [Readability and Outlines](#readability-and-outlines)
- [Dithering](#dithering)
- [Colour Palettes (KISS Rule)](#colour-palettes-kiss-rule)
- [Mixels](#mixels)
- [Animation](#animation)

---

## Creating Sprites

The software you need to create sprites needs to support alpha level, such as Paint.net (free software), photoshop or asperite. The choice boils down to personal choice as this will not matter when you make a contribution.

Your choice of tool doesn't matter for contributions use whatever you're comfortable with.

Most of the sprites in the game are 32x32, so when making a new file, try to generally stick to this convention - when drawing bigger objects, you can always use a multitude of 32, such as 64. 

---

## File and Folder Naming

The folder and naming structure should genuinely be sensical and follow its upstream contemporary to the best of its abilities. When naming your .rsi files use lowercase with underscores between each word. 

| What | Convention | Example |
|------|-----------|---------|
| `.rsi` files | `lowercase_with_underscores` | `ducky_galoshes.rsi` |
| Folders (non-`.rsi`) | `CamelCase` (no spaces) | `ClothingShoesMisc` |
| Contribution location | Must go in the `_SV/` folder | `Resources/Textures/_SV/...` |

This keeps random files from ending up in unrelated places.

For details on how `.rsi` and `meta.json` files work, see the SS14 spec:
https://docs.spacestation14.com/en/specifications/robust-station-image.html

---

## Readability and Outlines

Readability is key. When adding new sprites, make sure they can be easily recognised at a glance.

- Sprites must be **centered within the canvas**
- **No anti-aliasing** — it conflicts with the item outline shader and doesn't fit the artstyle

Most upstream sprites use a **strong outline** to create contrast and help items stand out against the background.
You can shade the outline, but keep the contrast between shades reasonable.

> In-hand sprites generally don't use outlines — it's up to the artist whether to include them.

---

## Dithering

Do **not** use dithering to compensate for a lack of detail. Dithering adds visual noise that makes sprites dizzying rather than interesting.

Instead, consider subtle off-colour details (rust marks, wear patterns, small highlights) to add visual interest to larger sprites.

Not every sprite needs a high level of detail — keep it appropriate to the object's size.

---

## Colour Palettes (KISS Rule)

**Keep It Simple, Stupid.**

Match your colour palette to the size of the object:

- **Small items** (weapons, in-hands) → small palette
- **Large items** (doors, machines) → larger palette is fine

Tips:
- Choose colours that don't blend together when viewed from a distance
- Look at similar existing items and borrow from their palette to stay consistent with the game's artstyle

---

## Mixels

**Mixels** are what happen when you mix multiple resolutions in a single sprite — most commonly seen as 2×2 blobs of hard-contrasting colours.

Avoid this. It makes sprites look inconsistent and breaks the visual artstyle.

---

## Animation

No special rules for animation — just make sure **every individual frame** passes all of the above guidelines when inspected on its own.

---

## Contributing Your Sprites

When you're ready to submit, follow the general contributing guidelines:
[Contributing](Contributing)
