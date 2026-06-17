---
type: Playbook
title: New client bootstrap
description: Initial onboarding flow for a new company that needs a Rozetka feed integration.
tags: [bootstrap, onboarding, client]
timestamp: 2026-06-17T12:40:00Z
---

# Initial questions

Before any code is written, collect:

- source catalog format;
- category list and target Rozetka categories;
- whether RU and UA content already exist;
- available image sources;
- stock source and update frequency;
- presence of manufacturer country and brand-registration country;
- whether article is stable and unique.

# Mandatory deliverables from the client

- product export sample;
- photo source access;
- category mapping reference if one exists;
- stock logic definition;
- list of fields that are business-critical and cannot be guessed.

# Early technical decisions

- one feed or several feeds;
- one category at a time or many;
- where images will be hosted;
- whether XML is generated directly or through a staging table;
- who owns final moderation feedback triage.

# Exit criteria for bootstrap

Bootstrap is complete only when:

- source systems are identified;
- one category contract is chosen;
- title rules are agreed;
- photo policy is agreed;
- stock semantics are explicit.

