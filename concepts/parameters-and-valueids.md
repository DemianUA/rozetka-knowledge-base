---
type: Concept
title: Rozetka parameters and value IDs
description: Rules for category parameters, parameter typing, enum mapping, and safe generation of paramid/valueid pairs.
tags: [parameters, paramid, valueid, mapping, categories]
timestamp: 2026-06-17T12:40:00Z
---

# Parameter model

Rozetka parameters are category-bound. A reusable integration must treat every category as its own parameter contract.

Each category contract should contain:

- category id;
- parameter id;
- parameter name;
- parameter type;
- filter role;
- allowed values and `valueid` where applicable;
- source mapping rule;
- confidence / fallback policy.

# Parameter types and `valueid`

`valueid` is required only for parameters whose values come from a Rozetka dictionary.

Typical dictionary-backed types:

- `ComboBox`
- `List`
- `ListValues`
- `CheckBoxGroup`

Typical non-dictionary types:

- `TextInput`
- `TextArea`
- `Decimal`
- `Integer`

Therefore:

- `paramid` without `valueid` is normal for text/numeric free-form parameters;
- `paramid` without `valueid` is not acceptable for dictionary-backed parameters if the feed is claiming a dictionary value.

# Safe generation rules

For every emitted parameter:

1. Identify parameter type from the category dictionary.
2. If dictionary-backed, map exact value to a valid `valueid`.
3. If no exact enum match exists, do not emit a fake `valueid`.
4. Prefer omitting the mapped enum parameter over emitting a structurally invalid one.

# Main vs optional parameters

In practice, category parameters are not equally important.

Useful internal grouping:

- required / filter-driving;
- useful optional;
- low-value or decorative.

Even if Rozetka internally labels them differently, implementation logic should prioritize the parameters that affect:

- moderation success;
- category fit;
- product discoverability;
- filtering.

# Mapping strategy

Recommended abstraction layers:

1. Raw source attributes.
2. Canonical internal attributes.
3. Rozetka parameter mapping.
4. Rozetka value mapping.

This prevents writing client-specific field names directly into feed-generation logic.

# Multi-value parameters

For connectors or feature lists:

- detect all valid values;
- deduplicate them;
- emit comma-separated `valueid` and value text if the target XML consumer expects combined output;
- keep ordering stable.

# Common failure modes

- Reusing one category's `paramid` dictionary in another category.
- Matching value text fuzzily and landing on the wrong `valueid`.
- Emitting enum parameters as free text because mapping is incomplete.
- Treating all source attributes as equally trustworthy.

# Citations

[1] [Rozetka Seller Help - Product characteristics in Pricecreator](https://sellerhelp.rozetka.com.ua/p398-product-characteristics-pricecreator.html)

