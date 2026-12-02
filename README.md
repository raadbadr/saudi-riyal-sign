# saudi-riyal-sign

An agent skill (Claude Code, Codex and other skill hosts) for writing Saudi riyal amounts with the riyal sign **⃁ (U+20C1)**
exactly as the Saudi Central Bank's published guidelines say: the ten usage rules, the right code point (not U+20C0), the sign
on the correct side in Arabic and English, making it render in apps, websites, PowerPoint, Word and PDF, converting store
prices such as `SAR 9.99` / `٩٫٩٩ ر.س.`, and auditing a project before release.

**Unofficial.** It follows the guidelines the Saudi Central Bank publishes at
https://www.sama.gov.sa/en-US/Currency/SRS/Pages/Guideline.aspx and is not made or endorsed by the bank. It ships no image or
font of the sign: take those from the bank's own page.

## Install

```bash
npx skills add raadbadr/saudi-riyal-sign
```

Or copy `skills/saudi-riyal-sign/` into your agent's skills folder (for Claude Code: `~/.claude/skills/`).

## مهارة رمز الريال السعودي

مهارة لوكلاء الذكاء الاصطناعي تكتب المبالغ بالريال السعودي برمزه **⃁** كما يقول دليل البنك المركزي السعودي المنشور: القواعد
العشر، والحرف الصحيح، وموضع الرمز في العربية والإنجليزية، وإظهاره في التطبيقات والمواقع والعروض والمستندات، وتحويل أسعار
المتاجر، وفحص المشروع قبل النشر. غير رسمية، ولا تحمل صورة الرمز ولا خطه.

Built from the practice of a small game studio whose seven games show prices in riyals. By Raad Badr.

License: MIT.
