---
title: "12 Rules for a Software Factory That Doesn't Ship Slop"
tags: [source, software-engineering, software-factory, harness-engineering, code-review]
sources: [raw/articles/12-rules-software-factory-doesnt-ship-slop-dex-horthy-2026-11-28.md]
date: 2026-11-28
---

# 12 Rules for a Software Factory That Doesn't Ship Slop

**Source:** [[dex-horthy|Dex Horthy]] (Factory), AI Engineer, [YouTube](https://www.youtube.com/watch?v=-NFMsM2y0Vk), uploaded 2026-11-23 (20:24). See the [official talk page](https://ai.engineer/talks/-NFMsM2y0Vk-12-rules-software-factory-that-doesnt-ship) and the [archived transcript](../../raw/articles/12-rules-software-factory-doesnt-ship-slop-dex-horthy-2026-11-28.md).

## Thesis

Horthy frames an [[agentic-software-factory|agentic software factory]] as familiar software engineering with agents doing the implementation. Faster building does not remove the need to decide what to build, verify what was built, or keep a system maintainable over successive changes. The talk groups several practices together; the sections below follow the spoken themes rather than reconstructing a numbered list from the slides.

## Practices from the talk

- **[4:07](https://www.youtube.com/watch?v=-NFMsM2y0Vk&t=247s) — Forward and back pressure.** Forward pressure is what starts work, such as a feature request or incident. Back pressure is the feedback that keeps poor work from proceeding, such as review, tests, CI, and lint. Use automated feedback to fix routine problems before asking humans to review.
- **[6:24](https://www.youtube.com/watch?v=-NFMsM2y0Vk&t=384s) — Know what the model does poorly.** Solving a stand-alone task is not the same as preserving code quality over a series of feature additions. Horthy uses Slop Code Bench, with successive checkpoints, to argue for retaining human understanding of long-lived systems.
- **[9:27](https://www.youtube.com/watch?v=-NFMsM2y0Vk&t=567s) — Plan in proportion to expected pain.** Consider how likely a choice is to change and how difficult it would be to change later. A button color can usually wait; a database schema merits discussion before implementation. A long spec can cost more than cheap rework.
- **[11:02](https://www.youtube.com/watch?v=-NFMsM2y0Vk&t=662s) — Show the work and make it testable.** Use mockups, tables, or charts to settle what prose leaves ambiguous. Give agents an environment in which they can run the product and inspect evidence such as screenshots or browser behavior.
- **[11:39](https://www.youtube.com/watch?v=-NFMsM2y0Vk&t=699s) — Encode recurring quality checks, but tolerate disposable experiments.** Use lint rules to catch recurring patterns. Rough work can be useful for prototypes; feature flags let teams try a change and judge it from outcomes. Use evaluations and past sessions to improve the process over time.
- **[12:42](https://www.youtube.com/watch?v=-NFMsM2y0Vk&t=762s) — Unify the forge.** Keep designs and decisions close enough to code that people and agents can recover why something was built. Buying infrastructure or a harness does not supply the team-specific knowledge needed to verify its own code.
- **[14:39](https://www.youtube.com/watch?v=-NFMsM2y0Vk&t=879s) — Launch the [[anti-slop-manifesto-slopmanifesto-com-2026-11-28|No AI Slop manifesto]].** Prioritize outcomes, understanding, and ownership. Automated checks are useful but do not replace judgment. Exactly what humans review—code, plan, design, or result—depends on the stakes. See [[ai-code-review|AI Code Review as a Layered Control System]].

## Evidence boundaries

The archive comes from the official AI Engineer talk corpus (604 machine-source-reviewed segments); YouTube caption endpoints returned no transcript during the original capture. This summary uses the spoken transcript, not the slides. The roughly 16% benchmark figure is a score reported in the talk, not a general model success rate or a result independently reproduced here. The speaker also mentions a PR-review and incident study without enough citation or methodological detail in the transcript to verify the figures. The planning percentages are illustrative, not measured probabilities.
