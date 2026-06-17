---
type: Playbook
title: Category bootstrap
description: Repeatable process for creating a new Rozetka category contract with ids, value dictionaries, and validation expectations.
tags: [category, mapping, bootstrap, paramid, valueid]
timestamp: 2026-06-17T12:40:00Z
---

# Objective

Create a reusable category mapping artifact that can drive XML generation for any new seller in the same category.

# Required inputs

- category id;
- category dictionary export from Rozetka or Pricecreator;
- sample client catalog;
- confirmed business rules for title, stock, and image handling.

# Steps

1. Extract the full category parameter dictionary.
2. Group parameters into required, useful optional, and low-value optional.
3. For each dictionary-backed parameter, store all allowed values and `valueid`.
4. For each source attribute, map it first to a canonical internal attribute, then to a Rozetka parameter.
5. Define confidence policy for each mapped parameter:
   - exact;
   - derived;
   - manual-only;
   - unsupported.
6. Define validation rules for missing required parameters.

# Output artifacts

A good category bootstrap produces:

- category metadata;
- parameter dictionary;
- enum value dictionary;
- canonical attribute map;
- validation checklist;
- known moderation-sensitive rules.

# Anti-pattern

Do not write category mapping directly into feed-generation code with hardcoded client field names. That makes every future category expensive.

