---
title: Documenting Architecture Decisions
author: Michael Nygard
source_url: https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions
published: 2011-11-15
retrieved: 2026-11-28
---

# Documenting Architecture Decisions

Selected verbatim paragraphs from the Decision section; HTML whitespace normalized.

We will keep a collection of records for "architecturally significant" decisions: those that affect the structure, non-functional characteristics, dependencies, interfaces, or construction techniques.

We will keep ADRs in the project repository under doc/arch/adr-NNN.md

If a decision is reversed, we will keep the old one around, but mark it as superseded. (It's still relevant to know that it was the decision, but is no longer the decision.)

Status A decision may be "proposed" if the project stakeholders haven't agreed with it yet, or "accepted" once it is agreed. If a later ADR changes or reverses a decision, it may be marked as "deprecated" or "superseded" with a reference to its replacement.

Consequences This section describes the resulting context, after applying the decision. All consequences should be listed here, not just the "positive" ones. A particular decision may have positive, negative, and neutral consequences, but all of them affect the team and project in the future.
