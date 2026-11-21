---
title: lib-editor-begonia-dev-log
tags: [begonia, dev-log]
created: 2026-11-20T01:21:47.291Z
modified: 2026-11-20T01:22:46.338Z
---

# lib-editor-begonia-dev-log

# guide

# devops

# prompts

# dev-feat
- ## 

- ## 

- ## 

- ## 
# discuss-stars
- ## 

- ## 

- ## 

- ## 
# discuss
- ## 

- ## 

- ## 

- ## 

- ## 

- ## 

- ## 

- ## 

- ## 

- ## Two-Layer Best-Effort 1:1 PDF ↔ Begonia Page Engine for Text Pages View: 
- Currently a single PDF page routinely overflows into 2–3 Begonia pages because: 
  - (a) buildDocument leaves doc.attrs null so Begonia defaults to Letter 816×1056, massive 96px/88px Word margins, and 16px/24px typography; 
  - (b) build-document.ts hardcodes image width: 600 with no height, causing Begonia's flow-estimator-image-block.ts to reserve 600×336px per image regardless of original PDF bbox; 
  - (c) once page 2 overflows, visiblePageNumbers[0] drifts by +1 for every remaining page!
- Layer 1 (Prevent overflow): Feed real per-page PDF dimensions (width × height in pt → CSS px @ 96 DPI from EmbedPDF's pdfDocument.pages) into doc.attrs.page and per-page section_break; use compact PDF margins & typography; 
- Layer 2 (Zero-drift Logical Page Map + Bidirectional Sync): Map every rendered Begonia page back to { pdfPageNumber, subPageIndex, subPageCount } from ResolvedLayoutProjection and break offsets, so even extreme overflow pages (or user-added text) never cause +1 drift. Also add loop-proof bidirectional sync for scrolling

- 
- 
