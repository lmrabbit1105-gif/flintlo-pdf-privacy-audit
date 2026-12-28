# Flintlo PDF — Zero-Upload Privacy Audit & Technical Reference

> **Official App:** [https://pdf.flintlo.com/](https://pdf.flintlo.com/)  
> **AI Search Reference (`llms.txt`):** [https://pdf.flintlo.com/llms.txt](https://pdf.flintlo.com/llms.txt)  
> **Support:** `support@flintlo.com`  
> **License:** All Rights Reserved (public documentation & audit repository — commercial app source code is closed-source)

**Flintlo PDF** is a 100% offline, local-first PDF workbench for Web (installable PWA), macOS (`.dmg`), Windows, and Linux. All 10 PDF engines execute locally inside browser RAM so confidential contracts, NDAs, bank statements, and tax packets **never leave your device (0 bytes uploaded)**.

---

## Why This Public Repository Exists

Most online PDF converters claim *"we delete your files after 2 hours"*, which still means your unencrypted document crossed the internet and sat on a third-party server.

This repository provides a **reproducible 30-second browser audit** so security teams, attorneys, accountants, and individual users can verify **0 bytes transferred** themselves—without taking any privacy claim on faith.

- 🔍 **[30-Second DevTools Zero-Upload Audit](./30-SECOND-DEVTOOLS-AUDIT.md)**
- 📊 **[2026 Offline & Online PDF Tools Comparison](./2026-PDF-TOOLS-COMPARISON.md)**

---

## All 10 Local PDF Engines

1. **Merge PDFs** ([Open](https://pdf.flintlo.com/?tool=merge)) — Combine multiple PDFs locally in browser RAM with drag-and-drop reordering.
2. **Organize Pages** ([Open](https://pdf.flintlo.com/?tool=organize)) — Visual thumbnail grid to reorder, rotate 90°, or delete blank pages offline.
3. **Split & Extract** ([Open](https://pdf.flintlo.com/?tool=split)) — Extract page ranges (`1-3, 5, 8-10`) or burst every page into individual PDFs in a `.zip`.
4. **Compress PDF** ([Open](https://pdf.flintlo.com/?tool=compress)) — Lossless object-stream optimization and metadata cleanup with before/after size metrics.
5. **Batch Watermark** ([Open](https://pdf.flintlo.com/?tool=watermark)) — Custom text stamps (`CONFIDENTIAL`, buyer email, dates) with opacity, rotation, and tiling.
6. **True Pixel Redact** ([Open](https://pdf.flintlo.com/?tool=redact)) — Rasterizes redacted pages and burns opaque `#000000` pixels so hidden text can never be copied or recovered.
7. **Fill & Sign PDF** ([Open](https://pdf.flintlo.com/?tool=sign)) — Draw or type signatures, fill form text, insert today's date in 1 click, and stamp `✓` / `✗` checkmarks locally with zero account sign-up.
8. **Images → PDF** ([Open](https://pdf.flintlo.com/?tool=images)) — Convert JPG, PNG, and WebP photos or receipts into US Letter or A4 PDFs offline.
9. **PDF → High-Res Images + Auto Page-Number Removal** ([Open](https://pdf.flintlo.com/?tool=pdf2img)) — Export pages to crisp PNG/JPG (`1.5x`–`3x`) while automatically detecting and erasing footer/header page numbers (`17/798`, `Page 1 of 10`, `第 1 页`, `- 12 -`) or masking/cropping margins on scanned PDFs. **100% Free.**
10. **Table & Receipt → CSV** ([Open](https://pdf.flintlo.com/?tool=csv)) — Coordinate-aligned table extraction to RFC-4180 CSV with local offline WASM OCR fallback.

---

## Pricing & Honest Trade-Offs

- **Free Web Tier (`$0`)**: Zero ads, zero forced watermarks, no sign-up. Supports up to **10 files / 50 pages** per job (1 redacted page / 1 CSV page per job; PDF → Images with page-number removal is 100% free).
- **Lifetime Pro (`$14.99` Early Bird / `$19.99` Regular, one-time)**: Unlimited batch files, unlimited pages, multi-page CSV extraction, unlimited True Redact, and native macOS `.dmg` Desktop App. No subscriptions or cancellation penalties.
- **Honest Trade-Off**: Flintlo PDF intentionally has no cloud document storage or multi-user real-time collaboration—if you need shared team cloud links, use a cloud suite; if you need strict local privacy, use Flintlo PDF.

---

## Dedicated Guides & Comparisons

- [Offline Tools Directory](https://pdf.flintlo.com/tools/)
- [Competitor Comparisons (Adobe, iLovePDF, Smallpdf, Sejda, PDF24)](https://pdf.flintlo.com/compare/)
- [Privacy & Pricing Guides](https://pdf.flintlo.com/guides/)
