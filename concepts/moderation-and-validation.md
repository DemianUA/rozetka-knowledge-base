---
type: Concept
title: Rozetka moderation and validation
description: Operational rules for pre-moderation checks, feed validation, and typical marketplace rejection patterns.
tags: [moderation, validation, qa, release]
timestamp: 2026-06-17T12:40:00Z
---

# Validation domains

A release-quality Rozetka feed should be validated in at least six domains:

1. XML structure.
2. Naming.
3. Parameters.
4. Images.
5. Availability and stock.
6. Category consistency.

# Naming validation

- Titles must be unique in each language.
- Brand token in title must match `<vendor>`.
- Title pattern must be stable across the category.

# Parameter validation

- Every required category parameter should be reviewed for coverage.
- Dictionary-backed params must have valid `valueid`.
- Free-text params should only be emitted when source confidence is sufficient.

# Image validation

- Every product must have at least one public image.
- No more than fifteen images.
- URLs must return successfully.
- Wrong-product or wrong-color images are release blockers.

# Availability and stock

The feed should not treat source availability text as final business truth unless the client has defined that mapping explicitly.

At minimum, the integration must decide:

- how to calculate `available`;
- how to calculate `stock_quantity`;
- how often stock refreshes;
- what happens after marketplace orders reduce stock.

# Moderation-driven corrections

Some rules become visible only after real moderation feedback. These should be promoted into the knowledge base once they repeat:

- title formatting preferences;
- hidden uniqueness expectations;
- image presentation expectations;
- category-specific parameter emphasis.

These are still valuable operational rules even when the official docs do not state them explicitly.

# Release policy

A feed should not be considered releasable until:

- XML parses cleanly;
- required business fields are present;
- names are unique;
- images are reachable;
- category mapping is verified against the current dictionary.

# Citations

[1] [Rozetka Seller Help - XML import of new goods](https://sellerhelp.rozetka.com.ua/p844-xml-import.html)  
[2] [Rozetka Seller Help - XML price list](https://sellerhelp.rozetka.com.ua/p177-xml-price-list.html)

