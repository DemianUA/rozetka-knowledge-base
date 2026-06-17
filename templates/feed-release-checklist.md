---
type: Template
title: Feed release checklist
description: Pre-release checklist for a Rozetka XML feed before upload or moderation.
tags: [template, checklist, release, qa]
timestamp: 2026-06-17T12:40:00Z
---

# Structural checks

- XML parses successfully.
- Public feed URL is static and reachable.
- Encoding is correct.
- Every offer has id, price, category, vendor, stock, and at least one picture.

# Naming checks

- RU titles are unique.
- UA titles are unique.
- Brand in title matches `<vendor>`.
- Article suffix is used where needed to avoid duplicates.

# Parameter checks

- Required category parameters are present.
- Dictionary-backed parameters have valid `valueid`.
- Free-text parameters do not pretend to be enums.

# Image checks

- Every picture URL returns `200`.
- No product has more than 15 pictures.
- Wrong-product or wrong-color images are absent.
- Small images are padded according to the active policy.

# Release checks

- XML uploaded to final host.
- Final URL rechecked after upload.
- Moderation-sensitive changes recorded in the knowledge base if new.

