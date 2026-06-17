---
type: Reference
title: Rozetka official documentation summary
description: Condensed source-of-truth summary of the official Rozetka Seller Help pages relevant to XML feed integrations.
tags: [source, official, rozetka, documentation]
timestamp: 2026-06-17T12:40:00Z
---

# What the official docs clearly establish

## XML feed exists as the primary import contract

Rozetka Seller Help documents XML price list import as the standard mechanism for synchronizing products from an external system into the marketplace. This includes creation of new products, characteristics, images, and stock updates. [1] [2]

## Images have explicit marketplace limits

For images in Pricecreator, the official constraints include:

- minimum size `200x200`;
- maximum `15` images;
- accepted formats include `JPEG`, `PNG`, `WebP`, and `GIF`;
- maximum file size `10 MB`. [3]

## Characteristics can be sent via XML

Rozetka documents bulk characteristic updates through XML and also shows bilingual parameter handling via nested `value lang` structures in some Pricecreator scenarios. [4]

## Stock is not automatically decremented in the seller's source system

When products are synchronized via XML, the seller must independently update stock in the source system. Marketplace synchronization alone does not magically maintain upstream stock correctness. [5]

## XML-based additions are source-driven

When a seller uses XML import, new products should be added in the seller's own system and then synchronized to Rozetka. [2]

# What the official docs do not fully solve

The official docs are not enough by themselves for a robust production pipeline. They do not fully answer:

- how to design client-side normalization;
- how to choose among multiple external photo sources;
- how to model reusable `paramid`/`valueid` dictionaries per category;
- how to structure moderation-safe names beyond field-level descriptions.

Those topics belong in the operational knowledge base, but they should still stay anchored to the official contract.

# Citations

[1] [Rozetka Seller Help - XML price list](https://sellerhelp.rozetka.com.ua/p177-xml-price-list.html)  
[2] [Rozetka Seller Help - XML import of new goods](https://sellerhelp.rozetka.com.ua/p844-xml-import.html)  
[3] [Rozetka Seller Help - Product images in Pricecreator](https://sellerhelp.rozetka.com.ua/p397-product-image-pricecreator.html)  
[4] [Rozetka Seller Help - Product characteristics in Pricecreator](https://sellerhelp.rozetka.com.ua/p398-product-characteristics-pricecreator.html)  
[5] [Rozetka Seller Help - Availability and stock](https://sellerhelp.rozetka.com.ua/p342-avaliable-and-stock.html)

