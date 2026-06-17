---
type: Knowledge Base
title: Rozetka Marketplace Feed Knowledge Base
description: Reusable OKF-style knowledge bundle for building, validating, and operating Rozetka XML feed integrations for different companies and product domains.
resource: https://github.com/DemianUA/rozetka-knowledge-base
tags: [rozetka, marketplace, xml, feed, okf, ecommerce]
timestamp: 2026-06-17T12:40:00Z
---

# Purpose

This repository stores reusable knowledge for building Rozetka marketplace feed pipelines for any future company, not for one implementation only.

It is intended to answer four recurring questions:

1. What structure and rules does a valid Rozetka XML feed require?
2. How should titles, descriptions, images, stock, and parameters be prepared so moderation passes with minimal rework?
3. How should category parameters and `valueid` mappings be modeled so the same logic can be reused in new projects?
4. What launch and QA process should be repeated every time a new seller or category is onboarded?

# Scope

Included:

- Rozetka XML feed structure and field semantics.
- Category bootstrap process.
- Rules for names, descriptions, photos, parameters, and validation.
- General source-priority logic and fallback patterns.
- Operational runbooks and reusable checklists.

Excluded:

- Client-specific credentials.
- One-off exceptions that are useful for only one seller.
- Project code and runtime artifacts.

# How to navigate

Start from [index.md](index.md), then read:

- [Feed Architecture](concepts/feed-architecture.md)
- [Product Naming](concepts/product-naming.md)
- [Product Images](concepts/product-images.md)
- [Parameters and Value IDs](concepts/parameters-and-valueids.md)
- [New Client Bootstrap](runbooks/new-client-bootstrap.md)

# Citations

[1] [Rozetka Seller Help - XML price list](https://sellerhelp.rozetka.com.ua/p177-xml-price-list.html)  
[2] [Google Cloud Blog - Introducing the Open Knowledge Format](https://cloud.google.com/blog/products/data-analytics/how-the-open-knowledge-format-can-improve-data-sharing)  
[3] [GoogleCloudPlatform/knowledge-catalog OKF README](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/main/okf/README.md)  
[4] [GoogleCloudPlatform/knowledge-catalog OKF SPEC](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/main/okf/SPEC.md)
