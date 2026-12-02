---
name: saudi-riyal-sign
description: Write, render and check amounts in Saudi riyals with the Saudi Central Bank's riyal sign (U+20C1) and its ten usage rules — in apps, games, websites, documents, slides and spreadsheets. Use whenever a price, balance or amount in Saudi riyals is shown, a store price arrives as "SAR 9.99" or "٩٫٩٩ ر.س.", the sign shows as an empty box, or a project needs auditing for «ر.س», «SAR», «﷼» or «ريال» beside a number. Unofficial: follows the guidelines the Saudi Central Bank publishes; not made or endorsed by the bank.
---

# The Saudi riyal sign

Unofficial skill. Everything below follows the **Saudi Riyal Symbol Guidelines** the Saudi Central Bank (SAMA) publishes at
https://www.sama.gov.sa/en-US/Currency/SRS/Pages/Guideline.aspx (the guidelines PDF, a font designers' guide, and the sign as SVG,
PNG and EPS "for general use"). When anything here and SAMA's current guidelines differ, SAMA's guidelines win: read them again
before relying on this file.

## 1. The character

- **U+20C1 SAUDI RIYAL SIGN** (⃁), Currency Symbols block, added in **Unicode 17.0 (September 2025)**.
- **Not U+20C0.** U+20C0 is the SOM SIGN (Kyrgyzstan). Several tutorials and fonts published in 2025 put the riyal there: wrong.
- **Not U+FDFC** (﷼, the old "rial" ligature) and not the letters «ر.س».
- Some community fonts also draw the sign at a **private-use code point, U+E900**. It renders only with that font, copies as
  garbage elsewhere, and is invisible to search and screen readers. Use it only as a temporary fallback inside one product whose
  font you ship, and map U+20C1 to the same glyph in that font.

## 2. SAMA's ten usage rules (Guidelines, "Usage Rules")

1. **Position** — the sign is always to the **left** of the numeral, in every language: `⃁ 123`, never `123 ⃁`.
2. **Spacing** — a space between the sign and the numeral: `⃁ 123`, never `⃁123`.
3. **Written value** — the sign is to the left of an amount written with words, the whole amount and its word: `⃁ 123 million`;
   in Arabic too the sign stands visually at the far left of the number and its word, never between them.
4. **Negative value** — the sign is to the left of the minus sign and the numeral: `⃁ -123`, never `-⃁ 123`.
5. **Proportions** — keep the sign's shape; never stretch or squash it.
6. **Geometry** — keep its geometric structure; never redraw or alter the strokes.
7. **Alignment** — the sign's height matches the height of the text beside it (not smaller, not larger).
8. **Direction** — the sign's direction matches the text's direction; never mirror it (a right-to-left layout that mirrors
   icons must exclude the sign).
9. **Negative space** — inside a shape (a circle, a badge), keep clear space of one third of the sign's height around it.
10. **Contrast** — enough colour contrast between the sign and its background.

## 3. Getting rule 1 right in both directions

The sign is a currency symbol (bidi class ET); a space after it makes the space and the sign follow the paragraph direction.
So the same characters land on different sides in English and in Arabic. Reliable recipes:

- **Left-to-right text** (English, French, German…): write `⃁ 123` (sign, space, number).
- **Right-to-left text** (Arabic, Urdu): the sign must still be visually left of the number. Either write it in logical order
  `123 ⃁` (number, space, sign — the paragraph direction puts the sign on the left), or, safest in mixed or unknown direction,
  wrap the whole amount in a left-to-right isolate: `U+2066 ⃁ 123 U+2069` (LRI … PDI). The isolate gives the same visual result
  in every paragraph direction; prefer it in code that builds strings for several languages.
- A shorter form that also holds in both directions, proven in seven Godot games: a LEFT-TO-RIGHT MARK, the sign, a NO-BREAK
  SPACE, the number — `"\u200e\u20c1\u00a0" + amount`. The mark makes the run left to right, and the no-break space keeps the
  sign from wrapping away from its number.
- **Always check the rendered result**, not the string: take a screenshot in each language and look at which side the sign is.
- Negative amounts: `⃁ -123` inside the isolate.

## 4. Making the sign appear (not an empty box)

Font support is still arriving. Do not assume a system or office font draws U+20C1; check the device or file.

- **Apps and games:** ship a font that has the sign and put it first or as a fallback for the price text. Map both U+20C1 and,
  if your font uses it, U+E900 to the glyph. Keep the text as U+20C1 so copying, search and accessibility work.
- **Websites:** an `@font-face` for the sign with `unicode-range: U+20C1;` placed before the main font, so only this character
  comes from it; give it an accessible label where it stands alone (`aria-label="Saudi riyal"`).
- **PowerPoint / Word / Excel:** the sign takes the font of the text around it. Use a font that contains it, and embed the font
  in the file (Windows: File → Options → Save → Embed fonts in the file; Mac: PowerPoint → Settings → Save) so it shows on other machines; or place SAMA's SVG as a small inline
  graphic sized to the text height (rule 7) when the file must open anywhere.
- **PDF:** fonts are embedded when exporting; check the exported PDF, not only the source.
- **Images of the sign:** use SAMA's own SVG/PNG/EPS files from the page above. Do not redraw the sign, do not redistribute it as
  your own work, and do not present your project as official or endorsed by the bank.

## 5. Converting store prices

App stores and payment SDKs format prices for the device's locale, e.g. `SAR 9.99`, `9.99 SAR`, `٩٫٩٩ ر.س.`, `ر.س.‏ 9.99`.
Before display:

1. Convert Arabic-Indic digits (U+0660–U+0669) and Eastern Arabic-Indic digits (U+06F0–U+06F9) to 0–9 if the product shows
   Western digits.
2. Convert U+066B (Arabic decimal separator) to `.` and U+066C (Arabic thousands separator) to `,`.
3. Remove the store's riyal marks: `ر.س.`, `ر.س`, `SAR`, `﷼`, and the invisible marks around them (U+200E, U+200F, U+00A0,
   U+202F, extra spaces).
4. Build the amount with rule 1 and 2: `⃁ 9.99` inside an LRI/PDI isolate.
5. Keep the store's own amount; never recompute prices from a table.

## 6. Audit before release

Search the whole project, texts, translations and store listings for an amount next to: `ر.س`, `ر. س`, `SAR`, `SR`, `﷼`,
`ريال`, `U+20C0`, and for the sign on the wrong side (`[0-9] ⃁` in left-to-right text) or without a space (`⃁[0-9]`).
Then look at screenshots in every language: rule 1, rule 2 and rule 7 are visual.

## 7. Sources

- Saudi Central Bank, Saudi Riyal Symbol Guidelines (usage rules 1–10, symbol downloads):
  https://www.sama.gov.sa/en-US/Currency/SRS/Pages/Guideline.aspx
- Unicode 17.0 character data: `20C1;SAUDI RIYAL SIGN;Sc;0;ET` and `20C0;SOM SIGN;Sc;0;ET`
  (https://www.unicode.org/Public/17.0.0/ucd/UnicodeData.txt), ages 17.0 and 14.0 (DerivedAge.txt).
- Unicode proposal on the sign's shape: https://www.unicode.org/L2/L2025/25074-saudi-riyal-shape.pdf

## 8. What this skill does not decide

- Whether a product shows prices in riyals at all, or which currency the store charges: that is the store's and the owner's.
- Legal or tax wording (VAT inclusive/exclusive).
- Other currencies' signs.
