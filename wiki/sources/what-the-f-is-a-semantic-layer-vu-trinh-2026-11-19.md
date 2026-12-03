---
title: "What the f*** is a semantic layer?"
tags: [source, semantic-layer, data-engineering, data-modeling, ai-agents]
sources: ["raw/articles/what-the-f-is-a-semantic-layer-01aba6f7e964-2026-11-19.md"]
date: 2026-12-03
---

# What the f*** is a semantic layer?

- **Subtitle:** Is it just an add-on to your data platform?
- **Author:** [[vu-trinh|Vu Trinh]]
- **Source:** [Data Engineer Things (canonical)](https://blog.dataengineerthings.org/what-the-f-is-a-semantic-layer-01aba6f7e964)
- **Published:** 2026-11-19

**Capture note:** Full text was retrieved on 2026-12-03 (Asia/Bangkok) from the author's [free Substack republication](https://vutr.substack.com/p/free-what-the-f-is-a-semantic-layer). Cloudflare blocked direct Medium fetches; the full Medium HTML was not retrieved.

## Thesis

Trinh frames the [[semantic-layer|semantic layer]] as a translator between the warehouse and its consumers. Users ask for business-friendly metrics and dimensions; the layer works out which tables, joins, and calculations to use. It simplifies consumption without replacing the data model that makes those choices reliable.

## Key Takeaways

- **Declaration and consumption are separate.** During declaration, data teams register assets, specify relationships and calculations, and may add lightweight transformations. In consumption, users select exposed metrics and dimensions; the layer uses the declared logic to generate SQL and runs it on the configured database. The article uses [[cube|CubeJS]] only to illustrate declaration syntax, not to compare products.
- **Fix modeling problems upstream.** Data modeling guides what to collect, how entities relate, and which constraints and business rules apply. If metric calculations conflict, attributes are duplicated across tables, or join keys are unclear, Trinh advises resolving those issues in the data model rather than making the semantic layer compensate for them.
- **Give AI agents a shortcut and a SQL gate.** Instead of guessing which tables and joins to use or writing SQL from scratch, an agent can map a natural-language question to predefined business concepts and pass them to the layer. The layer supplies context such as the declared calculation behind “Total Sales” and handles SQL generation. Trinh argues this can make answers faster, cheaper, and more reliable, provided the underlying data model is sound.

## Related Concepts

- [[semantic-mistrust|Semantic Mistrust]] — A related failure mode: a layer built on a weak data foundation inherits its problems.
- [[generative-ai|Generative AI]] — Trinh's analytics example separates interpretation of a natural-language question from SQL generation.
