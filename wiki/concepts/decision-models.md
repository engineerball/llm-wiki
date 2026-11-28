---
title: "Decision Models"
tags: [concept, decision-models, decision-theory, decision-analysis, model-routing]
sources:
  - raw/articles/decision-model-wikipedia-2026-11-28.md
  - raw/articles/decision-theory-sep-2026-11-28.md
  - raw/articles/decision-model-and-notation-1-5-omg-2026-11-28.md
  - raw/articles/documenting-architecture-decisions-nygard-2026-11-28.md
  - raw/articles/decision-models-explained-samanvya-tripathi-2026-11-28.md
date: 2026-11-28
---

# Decision Models

A **decision model** makes aspects of a choice explicit so that people or systems can examine or apply them. The phrase has different meanings: a formal representation for decision analysis, a specification for repeatable decisions, or a specialized machine-learning classifier. These are related by their use in making choices, but they are not interchangeable.

## Decision analysis under uncertainty

A formal decision analysis can represent alternatives, uncertain outcomes, probabilities, and the decision maker's preferences. The [[decision-theory-sep-2026-11-28|Stanford Encyclopedia of Philosophy entry]] describes expected-utility theory as an orthodox normative approach: prefer the alternative with greatest probability-weighted utility. The result depends on the model's assumptions, the available evidence, and the values assigned to outcomes; a calculation does not establish that those inputs are correct.

The [[decision-model-wikipedia-2026-11-28|Wikipedia overview]] describes an iterative cycle of formulation, evaluation, appraisal, and refinement. Its sourcing is limited, so use it as a starting point rather than a definitive account. Sensitivity analysis helps reveal whether a recommendation changes when uncertain assumptions change.

## Repeatable decision logic

[[decision-model-and-notation-1-5-omg-2026-11-28|Decision Model and Notation (DMN) 1.5]] is an OMG standard for representing decisions and their dependencies, and for specifying decision logic. For example, a lending policy can model which information and rules determine whether an application is approved or referred for human review. A decision requirements diagram and decision tables can make the policy inspectable and, where fully specified, support automation. The notation describes a policy; it does not establish that the policy is fair, lawful, or desirable.

## Recording a decision

An architecture decision record (ADR) documents a significant choice and its context, status, and consequences. [[documenting-architecture-decisions-nygard-2026-11-28|Michael Nygard's proposal]] keeps records in the project repository and preserves superseded decisions. An ADR records the rationale for a choice; unlike a decision table, it is not necessarily executable logic, and it does not by itself calculate a recommendation.

## Specialized LLM classifiers

As described by [[decision-models-explained-samanvya-tripathi-2026-11-28|Samanvya Tripathi]], specialized models such as [[jev|Jev]] answer bounded questions about supplied context, returning structured judgments or scores over allowed options. A classifier's output can be an input to [[model-routing|a routing policy]], but the policy specifies what action follows; the classifier is not the entire decision process.

A valid label is not proof of a correct judgment. Evaluate accuracy, calibration, and escalation on representative data. Define how to handle missing evidence or ambiguous inputs; an explicit insufficient-information option can help, but does not guarantee correct abstention.
