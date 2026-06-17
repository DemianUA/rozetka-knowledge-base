---
type: Concept
title: Rozetka product content
description: Rules for building RU and UA descriptions that are structured, consistent, and safe for XML import.
tags: [descriptions, content, html, bilingual]
timestamp: 2026-06-17T12:40:00Z
---

# Content principles

Descriptions in a Rozetka feed should be treated as structured product content, not as arbitrary copied HTML.

The feed should preserve:

- clear product identity;
- meaningful technical information;
- language separation;
- valid XML encoding.

# RU and UA strategy

Maintain two independent description fields:

- RU description for `<description>`;
- UA description for `<description_ua>`.

Do not generate one language by mechanically copying the other if the client already has stable bilingual content.

# Recommended structure

Good long descriptions usually work better when they are segmented:

- short intro;
- what the product is;
- key features;
- controls and functions;
- connectors;
- materials or body;
- dimensions and weight.

This structure improves moderation readability and supports future extraction into marketplace attributes.

# HTML strategy

Allowed practical approach:

- store rich description as HTML fragments;
- wrap in CDATA at XML generation time;
- normalize malformed HTML before emission if source quality is poor.

Keep HTML simple:

- headings;
- paragraphs;
- short lists;
- light emphasis.

Avoid:

- embedded scripts;
- style-heavy markup;
- copied layout fragments from website templates.

# Consistency rules

- `<h2>` should usually match the generated feed title in that language.
- Description should not contradict the mapped category.
- Parameter claims in text should not conflict with emitted `<param>` values.

# Content that should not be invented

- country of manufacture;
- exact connector set;
- warranty terms;
- color variants;
- bundled accessories;
- stock claims.

If these are not trustworthy in the source, omit them from prose rather than hallucinate them.

# Citations

[1] [Rozetka Seller Help - XML price list](https://sellerhelp.rozetka.com.ua/p177-xml-price-list.html)  
[2] [Rozetka Seller Help - Product characteristics in Pricecreator](https://sellerhelp.rozetka.com.ua/p398-product-characteristics-pricecreator.html)

