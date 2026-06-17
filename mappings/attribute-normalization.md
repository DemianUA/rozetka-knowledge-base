---
type: Concept
title: Attribute normalization
description: Strategy for converting raw client attributes into a stable internal schema before Rozetka-specific mapping.
tags: [normalization, attributes, schema]
timestamp: 2026-06-17T12:40:00Z
---

# Why normalization exists

Different clients describe the same concept with different field names, languages, and formatting. If feed logic depends directly on those raw names, reuse collapses.

# Recommended layers

1. Raw source attribute.
2. Canonical internal attribute.
3. Rozetka parameter.
4. Rozetka enum value if applicable.

# Example domains

- channel count;
- connectors;
- color;
- brand registration country;
- manufacturer country;
- stereo channels;
- microphone inputs;
- effects;
- EQ;
- built-in amplifier.

# Rules

- Normalize spelling and separators.
- Keep RU and UA source attributes, but map both into one canonical concept.
- Track whether a value is exact, derived, or manually supplied.
- Never lose the original raw value; it is needed for debugging and future rule refinement.

