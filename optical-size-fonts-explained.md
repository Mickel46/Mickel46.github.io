---
layout: default
title: "Optical Size Explained: Why Headlines and Small Text Need Different Fonts"
description: "The same font design rarely works at 8 points and 80 points. What optical size is, how opsz variable fonts handle it, and how to use it."
permalink: /optical-size-fonts-explained/
---

# Optical Size Explained: Why Headlines and Small Text Need Different Fonts

**Optical size means adjusting a font's design for the size it's used at. Small text needs sturdier strokes, wider spacing and bigger details to stay readable, while large headlines look better with finer details and tighter spacing. Some fonts come in separate "Text", "Caption" or "Display" styles, and variable fonts can include an optical size axis, called opsz, that adjusts automatically.**

## Why one design doesn't fit every size

When you shrink a delicate headline font, its thin strokes fade and its tight spacing makes letters bump into each other. When you enlarge a sturdy small-text font, it looks heavy and clumsy. Before digital type, metal fonts were cut separately for each size to solve this. Optical sizes bring that idea back.

## What changes between optical sizes?

| | Small sizes (caption / text) | Large sizes (display) |
|---|---|---|
| Stroke contrast | Lower: thin strokes are thicker | Higher: thin strokes can be very fine |
| Spacing | Looser | Tighter |
| x-height | Often larger | Often smaller |
| Details | Simplified, open shapes | Sharper, more refined details |

## How to spot fonts with optical sizes

- Style names like **Caption, Text, Subhead, Display, Poster** or **Micro**
- Variable fonts that list an **opsz** axis
- Examples of variable fonts with an optical size axis include Roboto Flex, Source Serif 4, Fraunces and Literata

## How to use optical sizes

- **Websites:** modern browsers apply the opsz axis automatically to matching variable fonts with `font-optical-sizing: auto`, which is the default.
- **Design apps:** choose the Display style for big headlines and the Text or Caption style for body copy and labels. In apps that support variable fonts, adjust the optical size slider.
- **No optical sizes?** Add a little letter spacing to small text and reduce it slightly in large headlines. It mimics the same effect.

## Why it matters for readability

Optical sizes make small labels, captions and footnotes easier to read and make large headlines look sharper and more polished. They help on phones too, where text is often small: see [why text looks blurry on Instagram and WhatsApp](/blurry-text-instagram-whatsapp-images/).

## Find fonts by details

Font pages on [DafontStyle (dafontstyle.io)](https://dafontstyle.io) show details such as styles and OpenType features, and the live previewer lets you test a headline at large and small sizes before downloading.

## FAQ

**What does opsz mean in a font?**
It's the optical size axis in a variable font. It changes the design to suit the text size.

**Do I need optical sizes for my website?**
Not always, but if your font has them, they improve both headlines and small text for free.

**What is a Display font?**
A style designed for large sizes, with finer details and tighter spacing than the Text style.

---

*Back to [all guides](/).*
