---
layout: default
title: "Why Custom Fonts Don't Show in Email Signatures, and What to Use Instead"
description: "Your brand font shows on your screen but not in your client's inbox. Why email clients ignore custom fonts, and safe font choices for email signatures."
permalink: /email-signature-fonts-that-work/
---

# Why Custom Fonts Don't Show in Email Signatures, and What to Use Instead

**Custom fonts often don't show in email signatures because many email apps, including Gmail and desktop Outlook, don't load web fonts. They fall back to another font, and Outlook may switch to Times New Roman if no fallback is set. Use a widely installed font such as Arial, Helvetica, Verdana, Georgia or Tahoma for signature text, and put your brand font only inside a small logo image.**

## Why your brand font disappears

Your signature is HTML. When it names a font the reader's device or email app doesn't have, the app has to pick something else. Some apps, such as Apple Mail, can load web fonts, but many popular ones can't, so you can't rely on a custom font reaching everyone.

## Fonts that are safe for email signatures

These are installed on most computers and phones or have close equivalents:

- **Sans-serif:** Arial, Helvetica, Verdana, Tahoma, Trebuchet MS
- **Serif:** Georgia, Times New Roman

Always list a **fallback stack**, for example `font-family: Arial, Helvetica, sans-serif;`, so every app has a sensible option.

## How to keep your brand look

1. **Logo as an image:** put your brand font inside a small logo image, with alt text that names your company.
2. **Match the feel:** pick a safe font that resembles your brand font, such as a clean sans-serif for a modern brand.
3. **Use colour and spacing:** brand colours and consistent layout carry your identity even without the exact font.
4. **Keep it light:** avoid making the whole signature one big image. Text stays readable, searchable and accessible.

## Testing your signature

- Send a test email to Gmail, Outlook and an iPhone
- Check it in dark mode
- Check that links, phone numbers and the logo display correctly

## Choosing a logo font

For the logo image itself you can use any font your license allows. On [DafontStyle (dafontstyle.io)](https://dafontstyle.io) you can preview your company name in different fonts and check the license before using it in branding. If you'll build a logo, see [5 letter pairs to always kern in a logo](/logo-kerning-letter-pairs/).

## FAQ

**Can I use Google Fonts in an email signature?**
They'll display in some email apps but not in many others, which will show the fallback font instead. Always set a safe fallback.

**Why does my signature show in Times New Roman in Outlook?**
Outlook couldn't use your font and fell back to its default. Add a fallback font stack, such as Arial, Helvetica, sans-serif.

**Should my email signature be an image?**
Only the logo. A full image signature can't be read by screen readers, may be blocked, and isn't clickable.

---

*Back to [all guides](/).*
