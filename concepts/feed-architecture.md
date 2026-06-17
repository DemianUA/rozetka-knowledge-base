---
type: Concept
title: Rozetka feed architecture
description: Canonical architecture for building Rozetka marketplace XML feeds from arbitrary source catalogs.
tags: [architecture, xml, feed, pipeline]
timestamp: 2026-06-17T12:40:00Z
---

# Core model

A reusable Rozetka integration should be modeled as five layers:

1. Source catalog layer.
2. Normalization layer.
3. Rozetka mapping layer.
4. XML generation layer.
5. Validation and release layer.

# Layer responsibilities

## Source catalog layer

This is the client's original data: ERP, CMS, website export, spreadsheets, API, or manual supplements.

It may contain:

- non-normalized attribute names;
- multilingual inconsistencies;
- duplicate models;
- weak image quality;
- incomplete manufacturer data.

This layer is never treated as Rozetka-ready.

## Normalization layer

This layer creates a stable internal model independent of the client's schema.

Typical normalized entities:

- product id;
- article / vendor code;
- brand;
- model;
- product type;
- color;
- dimensions;
- weight;
- stock state;
- photo set;
- normalized attributes in RU and UA;
- canonical long descriptions in RU and UA.

The goal is to separate "what the client has" from "what Rozetka expects."

## Rozetka mapping layer

This layer contains category-dependent rules:

- category id;
- required parameters;
- optional parameters worth sending;
- parameter type (`TextInput`, `TextArea`, `Decimal`, `ComboBox`, `List`, `ListValues`, `CheckBoxGroup`);
- `valueid` dictionaries for enum parameters;
- title construction rules;
- image constraints;
- release validation thresholds.

This is the layer that should be reusable between projects in the same category family.

## XML generation layer

This layer turns normalized products plus mapping rules into a YML-like Rozetka XML feed.

Typical emitted entities:

- `<offer id="...">`
- `<price>`
- `<currencyId>`
- `<categoryId>`
- `<picture>`
- `<vendor>`
- `<article>`
- `<name>`
- `<name_ua>`
- `<description>`
- `<description_ua>`
- `<stock_quantity>`
- `<param ...>`

Generation should be deterministic. The same normalized input and same mapping bundle should produce the same feed.

## Validation and release layer

This layer checks feed correctness before upload or moderation.

Minimum validation domains:

- XML structure;
- required tags present;
- names unique in RU and UA;
- `paramid`/`valueid` validity;
- picture count and picture reachability;
- stock and price completeness;
- category consistency.

# Design principles

- Keep client-specific raw data out of the mapping layer.
- Keep category logic out of ad hoc scripts and in explicit mapping artifacts.
- Treat moderation feedback as reusable operational knowledge, not as one-off chat notes.
- Prefer stable, testable normalization rules over manual edits in generated files.

# Citations

[1] [Rozetka Seller Help - XML price list](https://sellerhelp.rozetka.com.ua/p177-xml-price-list.html)  
[2] [GoogleCloudPlatform/knowledge-catalog OKF SPEC](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/main/okf/SPEC.md)

