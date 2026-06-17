---
type: Concept
title: Rozetka product images
description: Rules for selecting, validating, transforming, and publishing product images for Rozetka feeds.
tags: [images, photos, media, quality]
timestamp: 2026-06-17T12:40:00Z
---

# Source requirements

Rozetka image handling should assume:

- minimum 1 image;
- maximum 15 images;
- public static URLs;
- valid image formats;
- stable server reachability.

# General selection rules

- Prefer the source with the most complete valid image set.
- Do not mix photos from different products.
- If one source has better coverage but another source has cleaner images, decide by rule, not manually per file.

# Quality rules

- Reject images that belong to a different model or color.
- Detect and avoid marketplace watermarks if an alternate clean source exists.
- Keep the original product proportions.
- Do not upscale aggressively unless there is a separately approved image-improvement workflow.

# Padding and aspect ratio normalization

When a selected image is too narrow or short for a marketplace-friendly presentation:

1. Trim uniform outer border if the source file contains a solid framing background.
2. If the smaller side is below the configured threshold, center the image on a white square background.
3. Keep the product itself unscaled unless a scaling rule is explicitly approved.

Recommended generic policy:

- if one side is below threshold but the other is already large enough, square to the larger side;
- if both sides are below threshold, use a fixed square canvas such as `500x500`;
- use white background unless the category has an explicit different standard.

# Publication rules

- Preserve deterministic names such as `{product_id}-photo-{n}.jpg`.
- Convert to JPEG only if that fits downstream serving strategy.
- Deduplicate identical files before upload.
- Keep URLs stable after publication.

# QA checks

Before release, validate:

- image count within `1..15`;
- URL returns `200`;
- MIME type is correct;
- file is not empty;
- no obvious wrong-product photos;
- small photos are padded according to policy.

# Citations

[1] [Rozetka Seller Help - Product images in Pricecreator](https://sellerhelp.rozetka.com.ua/p397-product-image-pricecreator.html)

