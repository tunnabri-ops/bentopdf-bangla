# 📄 bentopdf-bangla

[![PDF Tools](https://img.shields.io/badge/type-pdf%20tools-blue)](https://github.com/tunnabri-ops/bentopdf-bangla)
[![Language](https://img.shields.io/badge/UI-Bangla-orange)](https://github.com/tunnabri-ops/bentopdf-bangla)

**A real working PDF tool in your browser — merge, split, rotate, reorder and watermark, with files that never leave your device.**

> বাংলা সংস্করণ নিচে আছে। / Bangla version below.

## ✨ Features

- **Merge** — join pages from several PDFs into one PDF
- **Split** — save every page as its own PDF file
- **Rotate** — turn any page 90° at a time
- **Reorder / remove** — change page order, untick pages to drop them
- **Watermark** — add your own text watermark (optional)
- **Vendored engine** — pdf-lib 1.17.1 ships in this repo as `pdf-lib.min.js`; nothing is loaded from a CDN, so it works on slow networks too

## 🚀 How to use

1. Open `index.html` in a browser (also works hosted on GitHub Pages).
2. Drop PDF files in, or click to pick them.
3. Tick pages, rotate, reorder — then press **Merge** or **Split**.

## ✅ Verified (2026-11-23)

Tested in Node with pdf-lib: merging 2 pages from two PDFs (3 + 2 pages, one page rotated 90° + watermark) produced a valid 2-page PDF with 90° rotation; splitting produced valid 1-page PDFs. The page script passes `node --check`.

## ⚠️ Honest limits

- **Privacy first** — files are never uploaded anywhere; all work happens in your browser.
- This page ships these five tools. `tools.json` lists 10 tool categories as a reference for what a full PDF toolbox covers — they are not all implemented on this page.

## 🇧🇩 বাংলা

**PDF বাংলা — ব্রাউজারেই আসল PDF টুল, ফাইল কোথাও যায় না।**

- `index.html` খুলে PDF ছাড়ুন বা বেছে নিন
- পাতা টিক দিন, ঘোরান, সাজান — তারপর **মার্জ** বা **স্প্লিট** চাপুন
- ওয়াটারমার্ক নিজের লেখায় বসানো যায়

## 📄 License

MIT — use it however you like; credit is appreciated.
