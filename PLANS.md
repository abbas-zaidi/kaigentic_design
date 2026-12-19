# Building Dx · Phased execution plan

The baseline is one modular Dx application, a separate Temporal worker process, and the same deployable stack for cloud and customer environments. The two selected deep dives are **No-code SDLC** and **Running many installations**. Sources are [the assignment](requirements/Building_Dx_Exercise_Abbas.pdf) and [the repository instructions](AGENTS.md).

## Requirements and evaluation

| ID | Requirement |
|---|---|
| F1 | Kaigentic supplies LLM-based agents and ready-made steps. Bank teams compose and change workflows on a no-code canvas. |
| F2 | A workflow combines deterministic steps, AI agents, and human approvals. Runs can wait hours or days and resume when people or external systems respond. |
| F3 | Use a typical home loan throughout and state the market. Cover application and documents, identity checks, income and employment verification, credit bureau check, third-party valuation, underwriting, offer and acceptance, legal checks, and core banking disbursement. Underwriting combines rules, an AI-drafted assessment, a human underwriter, and senior approval above a limit. Show missing documents, a low valuation, and a lending policy change during an active case. |
| F4 | Explain what Dx supplies out of the box, what the bank configures, what either party builds, and why those ownership boundaries make sense. Treat the current prototype as capable of simple workflows and most of Dx as greenfield. |
| N1 | Support multi-tenant Kaigentic cloud and customer-hosted installations, including air-gapped banks. Isolate customers in the cloud and teams and use cases within a bank. Keep restricted data within the approved environment. |
| N2 | Make every decision auditable for years. Cover execution boundaries, long-running work, deployment differences, observability, and scale assumptions. |
| N3 | Show how six people build and run Dx. Cover day-to-day operations, on-call, bank and Kaigentic support responsibilities including offline support, skills and seniority, and platform health. |
| D1 | Deliver one 4–8 page design document in an expected 3–5 hours. Allocate about two pages to architecture, one to the home loan, half a page to each of two selected deep dives, and one to operations. Fit each deep dive into the architecture and use the loan example where it helps. |

The assignment explicitly evaluates **clear trade-offs, concrete mechanisms, and examples from the candidate’s experience**. State assumptions, exclude confidential employer material, and briefly disclose AI use. Diagrams are welcome. Prepare for one or more follow-up discussions on all three deep-dive topics. The repository adds Temporal, requirements traceability, official-source verification, and validated Mermaid diagrams.

## Assumptions and architecture

| Ambiguity | Proposed assumption or default |
|---|---|
| Market, lending authority, and policy changes | Use Indian retail home lending as an illustrative market. The lender owns policy and final decisions. The agent drafts the assessment. Pin approved workflow and policy versions per case. For a policy change with mandatory applicability to open cases, pause affected cases and record an authorized reassessment before proceeding. |
| Scale, reliability, and retention | Assume 10 cloud banks with 1,000 new cases per bank per day. An average case duration of 10 days implies about 100,000 open cases in steady state. Use seven years as an illustrative audit retention setting. Confirm peak load, hold and retention rules, availability targets, and recovery objectives with each bank. |
| Isolation and deployment | Treat each bank as a tenant and each team or use case as a workspace. Start with application authorization and PostgreSQL row-level security under non-owner runtime roles, scoped storage access, and a Temporal namespace per bank. Use bank-managed identity, keys, and approved infrastructure on-prem. Assume Kubernetes and local dependency equivalents are available at supported sites. |
| Air-gapped integrations and inference | Use a bank-approved local model endpoint. Handle checks that require outside institutions through approved internal feeds or human tasks that record evidence. Keep runtime dependencies and telemetry local, and use a bank-approved transfer process for support bundles. |
| No-code scope and integration ownership | Start with typed steps, explicit branches, and bounded rework paths. Bank teams own process configuration, policies, approval roles, and provider choices. Kaigentic owns the runtime and connector contracts. Bank integration teams supply site-specific adapters where there is no reusable connector. |

**Execution and data.** Use a single repository and two Dx processes. The API serves the canvas, release management, and task inbox. The worker interprets an immutable, validated workflow version and runs connector and model calls as Temporal Activities. Temporal owns execution state and durable waits. PostgreSQL owns definitions, tasks, and indexed decision records. Approved object storage holds documents and protected evidence, with references in Temporal history. Define how decision records and evidence are retained and protected against alteration independently of workflow history. Use bounded retries, authenticated and deduplicated callbacks, and idempotency keys for side effects. If the core banking system cannot confirm a disbursement or deduplicate a retry, route the case to reconciliation before issuing another payment. [Temporal durable execution](https://docs.temporal.io/durable-execution) · [Temporal Activity definitions](https://docs.temporal.io/activity-definition) · [PostgreSQL row security](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)

**Reuse and ownership.** Reuse Temporal Server and SDKs for execution, PostgreSQL for relational state, React Flow for the canvas, OpenTelemetry for instrumentation and collection, and Helm for packaging. Use bank-provided identity, secrets, storage, and inference services where available. Kaigentic builds the workflow schema and interpreter, step catalog and configuration UI, release approvals, human task and escalation logic, connector contracts and reusable steps, audit and evidence export, test fixtures, and installation and upgrade tooling. Keep one underwriting agent with structured output and explicit inputs. Add retrieval only if required evidence cannot be supplied by reference. Defer MCP, additional agents, a separate event bus, and a fleet control plane until a concrete integration, scaling, or operational need warrants them. [React Flow](https://reactflow.dev/learn) · [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/) · [Helm OCI packaging](https://helm.sh/docs/v3/topics/registries/)

## Deep dives and phased execution

| Phase | Work and exit check |
|---|---|
| 1 · Review scope | Save this inventory and assumptions in `PLANS.md`. Get review on the architecture baseline and deep-dive choices before beginning detailed design. |
| 2 · Architecture and loan · 90 min | Draft the deployment and component boundaries, state ownership, isolation, and audit path. Trace all nine loan stages with a responsibility table. Walk through missing documents, low valuation, policy change, a late or duplicate callback, and uncertain disbursement. Prepare a deployment diagram and a loan execution diagram in Mermaid. |
| 3 · Two deep dives · 60 min | **No-code SDLC.** Cover draft, validation, sandbox replay, maker-checker approval, immutable promotion, rollback for new runs, and explicit handling of in-flight cases. **Running many installations.** Cover signed versioned bundles, offline verification and import, preflight checks, staged upgrades, compatibility with active runs, and recovery after a failed upgrade. Prepare follow-up notes on **Evals and simulation** covering step fixtures, synthetic end-to-end cases, agent output and evidence checks, and production sampling for drift and overrides. |
| 4 · Operations · 45 min | Define a six-person mix across platform, product, and integrations, with senior coverage for platform operations and incident response. Set out the primary and secondary rotation, bank first-line support, Kaigentic escalation, offline diagnostics, and ownership of restore drills. Measure start-to-first-step latency, background task backlog, aged human tasks, connector failures, and audit-write health. |
| 5 · Review and submission check · 45 min | Map every requirement to the document, validate Mermaid rendering, and verify component claims against official docs. Check that the document fits 4–8 pages and includes trade-offs, assumptions, and brief AI-use disclosure. Use only candidate-supplied experience examples. Prepare to explain the deferred deep dive and why the initial architecture is sufficient. |

## Follow-up notes · Evals and simulation

- **Step tests.** Verify deterministic rules at policy boundaries, adapter contracts on recorded or synthetic inputs, and execution invariants such as accepting one approval per active task. For the assessment agent, pin prompt and model versions and score supported claims, evidence citations, missing-data flags, and adherence to the output schema. Use cases labeled by bank underwriters. A validated draft still requires human review.
- **Workflow tests.** Run synthetic loans through the production interpreter with fake providers and accelerated timers. Cover late or repeated valuation callbacks, a policy change before payment, and an ambiguous disbursement. Assert approval ordering, no duplicate payment instruction, outcome routing, and complete audit records. Compare the candidate release with the current one using the same scenarios.
- **Production review.** Have the bank sample drafts and reviewer edits inside its environment. Track unsupported claims, rejected or heavily corrected drafts, and changes after a prompt or model release. Route to manual drafting or roll back for new cases if an agreed gate fails. Keep applicant evidence local. Revisit evaluation thresholds once the bank has a labeled baseline.

## Submission review

| Requirement | Where to verify it |
|---|---|
| F1–F2 | Proposal §1, component responsibilities and run lifecycle, pp. 1–2. |
| F3–F4 | Proposal §2, loan stages and division of responsibilities, p. 4. |
| N1–N2 | Proposal §1, lifecycle, failures, deployment, isolation, and evidence, pp. 2–3. Offline releases in §3, p. 5. |
| N3 | Proposal §4, six-person team, support, health, and recovery, p. 6. |
| D1 | One six-page submission PDF. Architecture on pp. 1–3, loan on p. 4, both deep dives on p. 5, and operations and AI disclosure on p. 6. |

The [editable proposal](DESIGN.md) contains Mermaid diagrams for the architecture, case start, durable wait, and loan execution. The [submission PDF](output/pdf/Building%20Dx.pdf) contains their print layouts. Candidate experience examples are optional in the assignment. This draft uses the loan case and leaves personal examples to the candidate.
