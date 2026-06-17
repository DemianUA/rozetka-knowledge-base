---
type: Concept
title: Source priority and fallbacks
description: Reusable decision model for selecting the best data and media source when multiple sources exist.
tags: [fallbacks, sources, priority, media]
timestamp: 2026-06-17T12:40:00Z
---

# Problem

In real feed projects, one source rarely covers everything:

- one source has more products;
- another has more photos;
- a third has cleaner attributes.

# General strategy

Define priority separately per data domain:

- product identity;
- descriptions;
- photos;
- category parameters;
- stock.

Do not use one global source priority for all fields.

# Photo-source pattern

Reasonable generic pattern:

1. Pick the product match with highest confidence.
2. Compare candidate photo sets by correctness first, then completeness, then cleanliness.
3. If primary source images are watermarked or weak, allow fallback to secondary source.
4. If no source is good enough, keep the field empty or route to manual completion.

# Parameter-source pattern

- Prefer structured attributes over parsing prose.
- Prefer direct client-provided values over values guessed from descriptions.
- Allow derived values only when the rule is stable and explainable.

