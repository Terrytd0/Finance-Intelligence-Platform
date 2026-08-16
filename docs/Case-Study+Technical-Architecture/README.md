# Finance Intelligence Platform — Case Study & Technical Architecture

Two companion documents built with plain semantic HTML and CSS (no frameworks, no JavaScript), the same way the top-level resume is built. Both are self-directed practice-project write-ups against a simulated client brief — see the disclosure at the top of each document.

## Folder contents

```
Case-Study+Technical-Architecture/
├── case-study.html                                   # Business-facing narrative: problem → solution → evidence
├── case-study.md                                      # Markdown version (GitHub rendering, ATS-style text)
├── Finance-Intelligence-Platform-Case-Study.pdf        # Print-exported PDF
├── technical-architecture.html                        # Engineering-facing reference: components, data flow, trade-offs
├── technical-architecture.md                           # Markdown version
├── Finance-Intelligence-Platform-Technical-Architecture.pdf  # Print-exported PDF
├── styles.css                                          # Shared styling (screen + print/A4 rules), both documents
├── assets/                                             # Screenshots referenced by both documents
└── README.md
```

## What each document is for

- **Case Study** — the business-facing story: the (simulated) problem, the objectives, the solution, and the evidence that it works. Written to read top-to-bottom, not like a documentation index. A **Resources** section at the very bottom links out to the GitHub repo, README, video walkthrough, and full docs folder for anyone who wants to verify or dig deeper.
- **Technical Architecture** — the engineering-facing reference: system architecture, per-component build status (implemented / partial / design-only), data flow, error handling, testing approach, and an honest scalability gap analysis. Marks every proposed-but-not-built capability explicitly rather than implying it already exists.

## Why "Horizon Capital Partners" appears in both

This project was built as a self-directed practice exercise, not a paid engagement. To practice the full arc of a consulting-style build — a business brief, success criteria, stakeholder constraints — instead of a toy demo, the project uses a fictional client persona, "Horizon Capital Partners," consistently across the codebase, sample data, and these documents. Both documents disclose this plainly near the top rather than presenting it as a real client relationship.

## How to edit

Content lives directly in `case-study.html` / `technical-architecture.html` as semantic `<section>` blocks; `case-study.md` / `technical-architecture.md` are the plain-text equivalents kept in sync by hand. Shared visual language (cover layout, section headings, stat tiles, pipeline diagrams, status pills, tables) lives in `styles.css` — edit content in the HTML files, and you generally shouldn't need to touch the CSS for normal edits.

## Exporting to PDF

Both PDFs were generated headlessly via the Chrome DevTools Protocol (`Page.printToPDF` with `displayHeaderFooter: false`), rather than the plain `chrome --headless --print-to-pdf` CLI flag — on this machine the CLI path always injected a browser-default header/footer (date, URL, page number) regardless of flags, so the export goes through CDP directly for a clean, headerless A4 PDF.

To regenerate after edits, open either HTML file in a Chromium-based browser and use **Print → Save as PDF** (the stylesheet sets A4 size and margins via `@page`, headers/footers off), or drive `Page.printToPDF` over the DevTools Protocol as above.

## Design notes

- Same visual system across both documents: dark-navy headings and table headers, a blue accent for section numbers/links, tinted stage/card backgrounds (blue/purple/green/orange) to distinguish pipeline steps at a glance, and green/amber/red status pills for implementation status.
- Print rules (`@media print` in `styles.css`) keep stat tiles, cards, table rows, and pipeline stages from splitting across a page break, and shrink the pipeline-stage strip so all steps stay on one row at A4 width.
- Resources/verification links are deliberately isolated at the bottom of each document (not woven into the narrative) so the main text reads as a case study, not a documentation index.
