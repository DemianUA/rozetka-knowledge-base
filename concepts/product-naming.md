---
type: Concept
title: Rozetka product naming
description: Moderation-safe strategy for generating unique product names in RU and UA for marketplace feeds.
tags: [naming, moderation, titles]
timestamp: 2026-06-17T12:40:00Z
---

# Naming goal

The product title must be:

- readable;
- category-appropriate;
- unique;
- consistent with `<vendor>`;
- safe for moderation.

# Recommended title order

Operationally safe order:

`Тип товару + Бренд + Модель + Розмір/форма-фактор + Колір + (Артикул)`

RU version mirrors the same order:

`Тип товара + Бренд + Модель + Размер/форм-фактор + Цвет + (Артикул)`

# Practical rules

- Do not use dashes as separators in the title.
- Brand in the title must exactly match `<vendor>`.
- If the model already contains the size or variant, do not duplicate it.
- If the category has common duplicate models, append article in parentheses.
- If color is commercially meaningful and stable, include it.
- If color is absent or unreliable, omit it rather than guess.

# Uniqueness strategy

Default uniqueness ladder:

1. Type + brand + model.
2. Add color if meaningful.
3. Add article in parentheses if duplicates remain or are likely.

The safest generic strategy for marketplace feeds is usually to include article whenever it exists, because it removes ambiguity with minimal moderation risk.

# Bilingual requirement

If the feed provides both RU and UA titles, both languages must remain internally consistent:

- same product identity;
- same brand token;
- same disambiguating suffix logic;
- no accidental cross-language mixing.

# Anti-patterns

- Duplicating brand and model twice in one title.
- Using vendor code as the primary visible name.
- Injecting attributes that are not stable across all products in the category.
- Using title patterns that differ from the actual category.

# Example pattern

UA:

`Аналоговий мікшерний пульт Soundcraft EPM6 (16894)`

RU:

`Аналоговый микшерный пульт Soundcraft EPM6 (16894)`

# Citations

[1] [Rozetka Seller Help - Manual product creation](https://sellerhelp.rozetka.com.ua/p824-add-new-items-in-seller-cabinet.html)

