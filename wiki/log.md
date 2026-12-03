# Log

Chronological record of all operations.

## [2026-12-03] ingest | Vu Trinh on semantic layers

Ingested the captured Data Engineer Things article as [[what-the-f-is-a-semantic-layer-vu-trinh-2026-11-19|What the f*** is a semantic layer?]] and created [[vu-trinh]]. Updated [[semantic-layer]] and [[index]]. Recorded Trinh's translator framing, declaration and consumption stages, the dependency on sound data modeling, and the role of a semantic layer in generating SQL for AI agents. The capture used the author's free Substack republication because direct Medium fetches were blocked.

## [2026-11-28] ingest | Dex Horthy's software-factory talk

Ingested the AI Engineer transcript as [[12-rules-software-factory-doesnt-ship-slop-dex-horthy-2026-11-28|12 Rules for a Software Factory That Doesn't Ship Slop]], created [[dex-horthy]], and ingested the accompanying [[anti-slop-manifesto-slopmanifesto-com-2026-11-28|No AI Slop manifesto]]. Updated [[agentic-software-factory]] and [[index]]. The talk's benchmark and study claims are reported, not independently verified.

## [2026-11-28] ingest | Decision-model research

Created [[decision-models|Decision Models]] and source summaries for [[decision-theory-sep-2026-11-28|decision theory]], [[decision-model-and-notation-1-5-omg-2026-11-28|DMN 1.5]], [[decision-model-wikipedia-2026-11-28|Wikipedia's decision-model overview]], [[documenting-architecture-decisions-nygard-2026-11-28|architecture decision records]], and [[decision-models-explained-samanvya-tripathi-2026-11-28|specialized classifiers]]. Updated [[model-routing]] and [[index]]. The sources distinguish formal choice, repeatable decision logic, decision records, and classifier outputs.

## [2026-10-26] ingest | Jev model and model routing

Processed the local `hermes-jev-skills` repository and Hermes Jev model-routing documentation.
Created raw source `raw/articles/jev-model-routing-2026-10-26.md`, source page [[jev-model-routing-2026-10-26]], entity page [[jev]], and concept page [[model-routing]].
Updated [[index]].
Recorded Jev's difficulty/specialty/risk classification, ordered tier and specialty pools, shadow/on/off modes, effort routing, privacy boundary, closed-set validation, fail-open behavior, and the limits of installation, runtime, and billing evidence.

## [2026-10-09] ingest | agentgateway official research snapshot

Processed primary sources from the official agentgateway GitHub repository, release `v1.6.0`, official documentation index, Kubernetes documentation, and standalone documentation.
Created raw source `raw/articles/agentgateway-official-2026-10-09.md` and source page [[agentgateway-official-2026-10-09]].
Updated entity [[agentgateway]] and [[index]].
Documented LLM, MCP, A2A, HTTP/gRPC, inference routing, Kubernetes/standalone deployment, security, observability, cost controls, guardrails, and current documentation scope.
Explicitly distinguished open-source agentgateway from Google Cloud Agent Gateway and marked unsupported SLA, certification, compliance, and maturity claims as unknown.

## [2026-10-09] ingest | agentgateway authentication, authorization, and user-to-MCP delegation

Processed official agentgateway Kubernetes and standalone security documentation, MCP authorization specifications, MCP tool authorization, external authorization, and MCP token exchange.
Created raw research `raw/articles/agentgateway-authn-authz-2026-10-09.md` and source page [[agentgateway-authn-authz-2026-10-09]].
Updated [[agentgateway]] and [[index]].

The research separates user authentication in the agent runtime, gateway authentication, route/backend authorization, MCP tool authorization, MCP server domain authorization, and backend-scoped token exchange.
It records the evidence boundary that agentgateway does not automatically authenticate a human user inside an arbitrary agent runtime or prove domain-level authorization inside an MCP server.

## [2026-09-10] ingest | Internal AI Governance, ISO/IEC 42001, and Databricks guidance

Processed official and primary reference pages from Databricks, PECB, NIST, the European Commission, and OECD.
Created 4 raw source notes, 4 source pages, and 3 concept pages.
New concepts: [[ai-governance]], [[iso-iec-42001]], and [[nist-ai-risk-management-framework]].
New sources: [[databricks-ai-governance-best-practices]], [[iso-iec-42001-pecb-2026]], [[nist-ai-rmf-2023]], and [[eu-ai-act-oecd-ai-principles-2026]].
Updated: [[index]].

The synthesis covers organizational ownership, centralized-federated operating models, risk-tiered lifecycle gates, AI inventories, evidence artifacts, human oversight, monitoring, incident response, continual improvement, ISO/IEC 42001 AIMS, NIST AI RMF, the EU AI Act, and OECD AI Principles.
The Databricks article is treated as vendor guidance rather than a normative standard.
The PECB page is treated as a training and certification overview rather than the full ISO/IEC 42001 standard.

## [2026-08-04] ingest | Query Understanding With Large Language Models
Processed the OpenSearch YouTube session by Hajer Bouafif and Cédric Pelvet on LLM query understanding and search optimization.
Source URL: https://www.youtube.com/watch?v=oF-LYeTTjfE
Created 1 raw transcript, 1 source page, and 1 concept page.
Updated: [[agentic-search]], [[opensearch]], and [[index]].
New source: [[query-understanding-llms-opensearch-2025]].
New concept: [[query-understanding]].
Topics: query expansion, query rewriting, query classification, personas, user/domain/business context, hybrid search, caching, latency fallback, and production evaluation.
Raw source saved to `raw/articles/query-understanding-llms-opensearch-2025.md`.
Targeted lint passed and raw transcript SHA-256 was verified.

## [2026-08-04] lint | OpenSearch MCP ingest verification
Linted 260 wiki pages after the OpenSearch MCP ingest.
- New pages passed frontmatter, required fields, wikilink, orphan, index, and page-size checks.
- Raw source drift: 0 files with SHA-256 mismatches.
- Existing legacy findings remain: 4 pages missing frontmatter, 78 pages missing one or more required fields, 259 unresolved wikilinks, 3 orphan pages, 10 pages absent from the index, and 9 pages over 200 lines.
- No legacy files were modified by this lint pass.

## [2026-08-04] ingest | NextGen Search - Where AI Meets OpenSearch through MCP
Processed InfoQ's article on the evolution from keyword search to agentic search using OpenSearch and Model Context Protocol.
Created 1 source page, 2 concept pages, and 1 entity page.
New source: [[nextgen-search-ai-opensearch-mcp]].
New concepts: [[agentic-search]], [[model-context-protocol]].
New entity: [[opensearch]].
Updated: [[index]].
Raw source saved to `raw/articles/nextgen-search-ai-opensearch-mcp.md`.

## [2026-07-27] ingest | Designing data platforms to support CDPs
Processed 5 web sources on CDP-supporting data platform design.
Created 5 new source pages and 3 new concept pages.
Updated: [[customer-data-platform]], [[index]].
New sources: [[cdp-architecture-aws-2022]], [[kafka-and-cdps-twilio-2021]], [[identity-resolution-data-warehouse-vs-cdp-amplitude-2023]], [[composable-customer-data-platform-databricks-2022]], [[actionable-customer-360-snowflake-hightouch-2023]].
New concepts: [[composable-cdp]], [[identity-resolution]], [[customer-360]].

## [2026-07-27] ingest | Loop Engineering and Graph Engineering research
Processed 5 web sources on loop engineering and graph engineering.
Created 5 new source pages and 2 new concept pages.
Updated: [[harness-engineering]], [[graph-rag]], [[agentic-ai-system]], [[index]].
New sources: [[loop-engineering-addy-osmani-2026]], [[art-of-loop-engineering-langchain-2026]], [[graph-engineering-langgraph-2026]], [[graph-engineering-multi-agent-systems-truefoundry-2026]], [[what-is-graph-engineering-field-guide-2026]].
New concepts: [[loop-engineering]], [[graph-engineering]].

## [2026-07-27] update | Forward Deployed Engineer connections
Connected [[forward-deployed-engineer]] to [[harness-engineering]], [[agentic-ai-system]], and new concept [[services-led-growth]].
New concepts: [[services-led-growth]].
Updated: [[forward-deployed-engineer]], [[harness-engineering]], [[agentic-ai-system]], [[index]].

## [2026-07-27] ingest | Forward Deployed Engineer research
Processed 3 web sources on the Forward Deployed Engineer role and its AI-era expansion. Created 3 new source pages, 1 new concept page, and 1 new entity page.
New sources: [[forward-deployed-software-engineer-palantir-2020]], [[forward-deployed-engineer-a16z-services-led-growth-2025]], [[forward-deployed-engineer-illinois-tech-2026]].
New concepts: [[forward-deployed-engineer]].
New entities: [[palantir]].

## [2026-07-27] ingest | Analytics Engineer research
Processed 3 web sources on the analytics engineer role and modern data-team design. Created 3 new source pages and 1 new concept page.
New sources: [[analytics-engineering-dbt-labs-2019]], [[analytics-engineer-vs-data-analyst-vs-data-engineer-dbt-labs-2025]], [[how-to-build-a-data-team-coalesce-2025]].
New concepts: [[analytics-engineer]].

## [2026-07-26] ingest | The Agentic Software Factory (BCG Platinion, 2026)
Processed BCG Platinion's March 2026 article / PDF on the Agentic Software Factory (aka "Dark Software Factory"). Created 1 new source page and 2 new concept pages; updated 1 existing concept page.
New source: [[agentic-software-factory-bcg-platinion-2026]].
New concepts: [[agentic-software-factory]], [[intent-thinking]].
Updated: [[harness-engineering]] (added enterprise-factory framing: assembly-line-specific harnesses, auditability, compliance, and intent thinking relationship).
Raw source saved to raw/articles/agentic-software-factory-bcg-platinion-2026.md.

## [2026-06-01] ingest | Software Engineering at the Tipping Point
Processed "Software Engineering at the Tipping Point Navigating Second-Order Impacts of the AI 10x Moment.md". Created 9 new pages, updated 0 existing.
New entities: [[Adam Bender]]. New concepts: [[Software Ecology]], [[AI 10x Moment]], [[Code As Liability]], [[Agentic Chaos]], [[Statistical Integration Testing]], [[Architecture Diagram Test]], [[Robust Abstractions]].

## [2026-06-01] ingest | LLM Wiki Migration (llm-wiki → Secondbrain)
Migrated 172 pages from /Users/tk/Projects/tk/llm-wiki/wiki/ into this vault. No filename conflicts. Copied 66 concept pages, 48 entity pages, 58 source pages. Merged index.md with existing 9 pages. Topics covered: agentic AI & harness engineering, agentic commerce & protocols, semantic layers & data architecture, recommendation systems, FinOps, transformer architecture, LLM patterns, agent security, Claude skills.

## [2026-06-01] ingest | Start With Why — Panasm Thai Summary
Processed "[สรุปหนังสือ] Start With Why _ How Great Leaders Inspire Everyone to Take Action.md". Created 8 new pages, updated 6 existing.
New entities: [[Punksood]], [[Steve Jobs]], [[Walt Disney]], [[Southwest Airlines]], [[Samuel Pierpont Langley]].
New concepts: [[Celery Test]], [[Why-HOW Split]].
Updated: [[Apple]] (Jobs ouster), [[Walmart]] (employee care + metric drift), [[Simon Sinek]] (CDC, new examples), [[Golden Circle]] (CDC section), [[Purpose-Driven Leadership]] (WHY-HOW split, metric drift), [[Diffusion of Innovation]] (16% combined threshold).

## [2026-06-01] ingest | Start With Why — Thai Summary
Processed "สรุปหนังสือ START WITH WHY ทำไมต้องเริ่มด้วยทำไม.md". Created 9 new pages, updated 0 existing.
New entities: [[Simon Sinek]], [[Apiwat Tavesirivate]], [[Apple]], [[Harley-Davidson]], [[Walmart]].
New concepts: [[Golden Circle]], [[Purpose-Driven Leadership]], [[Manipulation vs Inspiration]], [[Diffusion of Innovation]].

## [2026-06-03] ingest | Building a Semantic Layer: Lessons Learned
Processed "Building a Semantic Layer_ Lessons Learned.md". Created 7 new pages, updated 1 existing.
New entities: [[Christian Edensor Arbon]], [[Airbnb]], [[SQLGlot]], [[StarRocks]].
New concepts: [[Airbnb Minerva]], [[Pre-computation Trap]], [[Metrics as Code]].
Updated: [[Semantic Layer]] (Minerva era row, simplified four-component architecture section, updated sources).

## [2026-06-01] setup | Vault scaffolded
Existing vault "Secondbrain" investigated and missing wiki/raw structure added. Vault contains 58 daily notes, 15 project notes, 100 area notes, 63 resource notes, 172 archived notes across P.A.R.A. + GTD + Zettelkasten hybrid layout.
Agent configs: CLAUDE.md updated with wiki schema and domain tags.

## [2026-06-15] ingest | The Complete Guide to Building Skills for Claude (Anthropic, 2026)
Processed Anthropic's official skill-building guide (resources.anthropic.com PDF, 32 pages). Created 1 new source page, 4 new concept pages; updated 2 existing concept pages.
New source: [[anthropic-complete-guide-building-skills-2026]].
New concepts: [[skill-planning-and-use-cases]], [[skill-testing-and-iteration]], [[skills-and-mcp]], [[skill-distribution]].
Updated: [[skill-md-specification]] (expanded frontmatter fields — license, compatibility, allowed-tools, metadata; added Security Restrictions section; reconciled contradiction with prior "only two fields" claim, citing both sources). [[skills-as-markdown]] (added note on open Agent Skills standard formalizing "harness-agnostic" property).
Raw source saved to raw/The Complete Guide to Building Skills for Claude.md.

## [2026-06-15] ingest | Radical Candor: วิธีการให้ฟีดแบคอย่างมีประสิทธิภาพ (Naluri, 2026)
Processed Thai-language article from naluri.life on Kim Scott's Radical Candor framework. Written in Thai per user request. Created 1 source page, 3 new concept pages, 1 new entity.
New source: [[radical-candor-naluri-2026]].
New concepts: [[radical-candor]] (Care Personally × Challenge Directly, 4 quadrants, 5-step application), [[sbi-feedback-model]] (Situation-Behavior-Impact), [[feedforward-technique]] (Marshall Goldsmith).
New entity: [[kim-scott]].
Raw source saved to raw/Radical Candor - Naluri.md. Filed under Leadership & Business alongside existing Start With Why summaries.

## [2026-06-15] lint | Wiki health check and cleanup
Full lint pass across 219 pages. Findings and fixes:
- Fixed 5 broken/raw-path wikilinks: [[shopify-universal-commerce-protocol-ucp-2026]], [[shopify]], [[agentic-commerce]], [[agentic-protocol-stack]], [[gcp-align-cloud-spending-business-value]].
- Filled 11 pages missing from index.md, incl. [[google-cloud-agent-gateway]], [[gaurav-chakravorty]], and 7 recommendation-systems concepts ([[matrix-factorization]], [[netflix-prize]], [[weighted-alternating-least-squares]], [[deepwalk]], [[graphsage]], [[starspace]], [[youtube-dnn]]).
- Merged duplicate concept pages [[software-ecology]] (added Scope of Analysis + Diagnostic Tool sections from orphaned "Software Ecology.md", deleted redundant file).
- Merged duplicate source pages into [[software-engineering-tipping-point-bender-gcp-2026]] (added Key Claims, Four Architectural Pillars, Diagnostic Tool, Entities & Concepts sections from the redundant English "Software Engineering at the Tipping Point.md", deleted that file, updated index.md).
- Created new concept page [[code-isolation]] (4th architectural pillar from the Tipping Point source; was referenced 4x with no page).
- Renamed 8 non-kebab-case files to kebab-case and updated all referencing wikilinks + index.md: [[adam-bender]], [[openshell]], [[architecture-diagram-test]], [[robust-abstractions]], [[agentic-chaos]], [[ai-10x-moment]], [[statistical-integration-testing]], [[code-as-liability]].
- Deferred: "embeddings" concept page (referenced 11x across recommendation-systems pages) not created — flagged for future ingest.

## [2026-10-29] ingest | Claude Code review process at Anthropic

Processed the Anthropic source article [Solving Code Review at Anthropic](https://claude.dev/blog/solving-code-review-at-anthropic/).
Created raw source `raw/articles/claude-code-review-at-anthropic-2026-10-29.md`, source page [[claude-code-review-at-anthropic-2026-10-29]], and concept page [[ai-code-review]].
Updated [[anthropic]], [[claude]], [[harness-engineering]], and [[index]].
Recorded layered verification, AI and security review, risk-based approval, merge queues, feature flags, gradual release, rollback, convergence controls, incident-driven evaluation, and the boundary between source-reported internal results and general conclusions.
