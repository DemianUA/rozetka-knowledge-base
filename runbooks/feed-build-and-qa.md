---
type: Playbook
title: Feed build and QA
description: Standard end-to-end flow for preparing, validating, and releasing a Rozetka XML feed.
tags: [runbook, xml, qa, release]
timestamp: 2026-06-17T12:40:00Z
---

# Build flow

1. Ingest source catalog.
2. Normalize core product data.
3. Normalize RU and UA attributes.
4. Build category mappings and `valueid` dictionaries.
5. Prepare image sets and public URLs.
6. Generate XML.
7. Validate XML structure and business rules.
8. Publish the feed URL.
9. Monitor moderation feedback and feed refresh behavior.

# QA flow

Check every release for:

- duplicate names;
- empty required fields;
- invalid `valueid`;
- image count and image reachability;
- stock and price completeness;
- category mismatch;
- wrong-language or mixed-language content.

# Post-release checks

- feed URL reachable;
- import does not time out;
- Rozetka accepts the XML structurally;
- moderation comments are captured and converted into reusable rules.

