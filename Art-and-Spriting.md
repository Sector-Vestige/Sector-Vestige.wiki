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

<img width="500" height="313" alt="image" src="https://github.com/user-attachments/assets/a023036e-5e0c-4000-8017-5b23374483f0" />

_This poor sprite has been the victim of anti-aliasing, a process where edges are blurred to stop something from appearing jagged_

Most upstream sprites use a **strong outline** to create contrast and help items stand out against the background.
You can shade the outline, but keep the contrast between shades reasonable.

> In-hand sprites generally don't use outlines — it's up to the artist whether to include them.

---

## Dithering

Do **not** use dithering to compensate for a lack of detail. Dithering adds visual noise that makes sprites dizzying rather than interesting.

Instead, consider subtle off-colour details (rust marks, wear patterns, small highlights) to add visual interest to larger sprites.

Not every sprite needs a high level of detail — keep it appropriate to the object's size.

<img width="358" height="349" alt="image" src="https://github.com/user-attachments/assets/315e72b7-c1ad-45f7-8d9c-8becb90505f6" /> 
<img width="358" height="349" alt="image" src="https://github.com/user-attachments/assets/1dd97c0e-ca42-4d9c-a8e9-56f321ef99c8" />

_A door with dithering, compared to a door with no dither_

---

## Colour Palettes (KISS Rule)

**Keep It Simple, Stupid.**

Match your colour palette to the size of the object:

- **Small items** (weapons, in-hands) → small palette
- **Large items** (doors, machines) → larger palette is fine

<img width="385" height="73" alt="image" src="https://github.com/user-attachments/assets/868c4ad4-67fc-4ad2-b51e-7e45c7092571" />
<img width="295" height="36" alt="image" src="https://github.com/user-attachments/assets/6f2e1236-4cdd-45a8-9773-99e3a436b10a" />

_Colour palette of the Airlock compared to the Mk58 Magazine_

Tips:
- Choose colours that don't blend together when viewed from a distance
- Look at similar existing items and borrow from their palette to stay consistent with the game's artstyle

---

## Mixels

**Mixels** are an artifact of mixing multiple resolutions in an image. Avoid using 2x2 blobs of hard contrasting colours, as they make sprites look strange and lose the feeling of a consistent artstyle.

Avoid this. It makes sprites look inconsistent and breaks the visual artstyle.

<img width="317" height="377" alt="image" src="https://github.com/user-attachments/assets/79072f3b-ea3e-4647-b3e1-c47e5e39277b" />
<img width="317" height="377" alt="image" src="https://github.com/user-attachments/assets/f3181536-6bb5-4591-aad2-9a9cb8e9f944" />

_The side and pages of the first book shows very well what mixels look like, and how they can be fixed. (Courtesy of Maria64)_

---

## Animation

No special rules for animation — just make sure **every individual frame** passes all of the above guidelines when inspected on its own.

---

## Contributing Your Sprites

When you're ready to submit, follow the general contributing guidelines:
[Contributing](Contributing)
