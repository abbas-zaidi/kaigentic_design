# Building Dx

**A workflow platform for regulated banks · Architecture proposal**

Dx should ship as one modular application and a separate Temporal worker. Banks publish versioned workflows from a canvas. Temporal keeps each case moving across system calls, days-long waits, and human decisions. Use the same application and worker images in the cloud and at customer sites. Build on the prototype for lessons about authoring and execution, and assume production tenancy, controls, and operations need to be built.

## 1. High-level architecture

### Components and state ownership

```mermaid
flowchart LR
    People["Bank designers and case staff"] --> API["Dx app and API"]
    Systems["Bank systems and providers"] -->|Authenticated result| API
    subgraph Site["Approved deployment boundary"]
        API -->|Start and resume| T["Temporal"]
        API --> DB["PostgreSQL"]
        T <-->|Tasks and results| W["Dx worker"]
        W --> DB
        W --> Store["Evidence and audit storage"]
        W --> Model["Approved model endpoint"]
    end
    W -->|Scoped connector calls| Systems
```

*The boundary represents either Kaigentic's regional cloud deployment or a bank's own environment. At an air-gapped site, systems outside the boundary are reached through approved internal counterparts or bank-operated evidence intake.*

| Component | Responsibility |
|---|---|
| **Dx app and API** | Canvas, typed step catalog, release approval, task inbox, and callback ingress. Authorizes starts and task actions against workspace roles. The canvas uses React Flow. Kaigentic builds graph semantics, configuration forms, and validation. [React Flow](https://reactflow.dev/learn) |
| **Temporal and Dx worker** | One Temporal Workflow per case. A deterministic interpreter advances over a published graph. Temporal owns the execution position, timers, and accepted messages. Activities handle I/O, including rules evidence, connector calls, and model inference. Kaigentic builds the interpreter, step handlers, and adapters. [Temporal durable execution](https://docs.temporal.io/durable-execution) |
| **PostgreSQL and object storage** | PostgreSQL owns published release definitions, human task records, the delivery outbox, and the audit index. Object storage owns encrypted documents, versioned evidence, and retained audit objects. Workflow histories carry opaque evidence references and routing facts. |
| **Local dependencies** | Use approved identity, secrets, keys, object storage, model inference, and telemetry services. The model adapter accepts explicit evidence and returns a schema-checked draft with evidence references. The agent has no direct write access to bank systems. |

### Run lifecycle and failures

A publish creates an immutable version of the graph with its rules, prompt, model revision, and connector contract versions. At start, resolve the workspace's active release and enqueue a start command in the same transaction as case creation. Deliver it with a stable Workflow ID. Fetch the release through an Activity so replay uses the recorded graph. Permit typed branches and bounded rework so the canvas stays predictable and histories stay small.

For approvals and external checks, create a durable task or request with a correlation ID and wait on a Temporal message or timer. The API checks the actor or callback credential against the tenant, workspace, and pending task or request. It records the action and outbox entry together. A dispatcher in the Dx app retries delivery with the same event ID. The workflow accepts an event only for its current wait and applies it once. A workflow Activity publishes the disposition to the inbox. The UI distinguishes received actions from applied actions. [Temporal message passing](https://docs.temporal.io/encyclopedia/workflow-message-passing)

Give each Activity a timeout and a bounded retry policy. Use a stable operation key per logical side effect and reuse it after timeout. A worker crash can cause an Activity to run again. If the partner lacks idempotency and its result is unknown, stop and reconcile. Age a waiting task with timers and escalation. Reserve failure alerts for breached deadlines, retry exhaustion, or a blocked platform. [Temporal Activity definitions](https://docs.temporal.io/activity-definition)

### Deployment, isolation, and evidence

| | Kaigentic cloud | Bank installation |
|---|---|---|
| **Runtime** | Shared regional Kubernetes deployment, scoped credentials and a Temporal namespace per bank, shared app database with row-level security. | Dedicated installation on bank Kubernetes, with self-hosted Temporal and bank-approved equivalents for storage, identity, secrets, inference, and monitoring. |
| **Workspace** | Bank SSO groups map to workspace roles. The server derives scope from authenticated membership. Runtime DB roles own no tables and cannot bypass tenant and workspace row policies. Scope storage grants similarly and rate-limit by tenant. Apply the same checks to inboxes, APIs, and audit exports. [PostgreSQL row security](https://www.postgresql.org/docs/current/ddl-rowsecurity.html) | The same workspace controls separate branches, teams, or products inside the bank. For an air gap, install from a local registry and use local inference and connectors, with egress denied by default. Cloud support and telemetry are optional external processes. |

**Decision evidence.** Before a decision can unlock the next step, idempotently write a record to retention-locked object storage and update its searchable index. Capture case and step, decision and reason, actor, timestamp, release and policy versions, model and prompt versions where used, and references and digests for the actual inputs and outputs. Record the draft the reviewer saw. A retry verifies the existing record by ID and repairs a missing index entry. Keep the audit writer separate from retention administration. Allow scoped export and legal holds. Use seven years as a sizing assumption and configure retention with each bank. Temporal history serves execution recovery. [Object Lock reference](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html)

**Sizing and trade-offs.** Assume 10 cloud banks, 10,000 starts per day in total, and up to 100,000 open cases. Validate peak starts and wake-ups, evidence volume, and model throughput in a pilot. Scale API and worker replicas independently and cap connector and model concurrency. Scope connector credentials to tenant and environment. A dedicated deployment costs more to operate and is available when a bank requires a separate failure or trust boundary. Temporal saves the team from building durable timers and replay. A typed graph and one agent limit authoring flexibility and keep release validation and support tractable. Add retrieval if explicit evidence selection becomes insufficient. Defer a message broker, MCP, and a fleet control plane until a concrete integration or operating need emerges.

## 2. The home loan on Dx

Assume Indian retail home lending. The bank owns the lending policy, acceptable evidence, approval thresholds, and final decision. Bank designers assemble steps from the catalog, configure field mappings and roles, and ask their integration team to implement site-specific adapters. Kaigentic maintains the editor, runtime, generic connector contract, human task patterns, and reusable integrations.

| Stage | Dx provides | Bank configures or integrates |
|---|---|---|
| 1. Application and documents | Form or API intake, evidence upload, and a wait for corrections | Required documents, case fields, and intake channel |
| 2. Identity checks | Typed connector and exception task | Approved identity system and pass or review rules |
| 3. Income and employment | Verification connector and a manual evidence task | Employer or income feeds and evidence criteria |
| 4. Credit bureau | Connector template and scoped result reference | Bureau agreement, credentials, and response mapping |
| 5. Property valuation | Request, durable wait, reminder, and result intake | Valuer adapter, turnaround deadline, and valuation policy |
| 6. Underwriting | Rules step, one assessment agent, and role-based approvals | Lending rules, draft rubric, underwriter queue, and senior approval threshold |
| 7. Offer and acceptance | Document template step and an acceptance wait | Approved offer text, acceptance channel, and expiry |
| 8. Legal checks | Evidence checklist and sign-off | Legal team, required checks, and exception policy |
| 9. Disbursement | Connector execution, idempotency, reconciliation task | Core banking adapter, payment authority, and settlement confirmation |

```mermaid
sequenceDiagram
    participant D as Dx API
    participant T as Temporal workflow
    participant V as Valuer
    participant H as Underwriters
    participant C as Core banking
    D->>T: Start with approved release
    T->>V: Request valuation via Activity
    Note over T,V: Durable wait with reminder timer
    V->>D: Return authenticated result
    D->>T: Deliver result event
    T->>H: Present rules, evidence, and AI draft
    H->>D: Approve with recorded reason
    D->>T: Deliver decision
    Note over T,H: Senior approval if required
    T->>C: Disburse after acceptance and legal checks
```

Missing documents open a resubmission task with a deadline. A low valuation branches into a revised offer or a recorded decline under bank policy. A new policy applies to new cases by default. If it applies to open cases, an authorized owner pauses affected cases and sends them for reassessment before an offer or payment. The previous policy and decisions stay available in the audit record. For a payment timeout, keep the case pending until a status lookup or authorized reconciliation confirms the outcome.

## 3. Deep dives

### No-code SDLC

1. **Build.** A bank maker edits a draft in a development workspace. Dx checks step types, input mappings, every branch's destination, bounded rework, and role assignments. Show a graph and configuration diff against the live release.
2. **Test.** Run the same interpreter in a sandbox with synthetic applications, fake providers, and test-only credentials. Require branch scenarios for missing documents, a low valuation, senior approval, duplicated callbacks, and a payment timeout. Require the assessment to cite supplied evidence and flag missing facts. Production writes are unavailable from the sandbox.
3. **Approve and promote.** A different user in the approver role signs off on the exact tested release and policy digests. Promote that immutable artifact and bind environment-specific credentials separately. Audit the author, approver, evidence of tests, and activation. A rollback changes the active release for future starts.
4. **Handle active cases.** Each case keeps the release it started with. For a mandatory policy change, record the effective rule and affected scope, pause affected cases, and invalidate stale approvals. Check the policy gate again when reserving a disbursement and serialize that reservation against policy activation in PostgreSQL. Reconcile any already reserved or submitted operation with an uncertain outcome. Resume after the required reassessment under an explicitly authorized policy version.

### Running many installations

Use one versioned Helm chart and the same image digests across deployment types. Keep installation differences in a validated values schema and document the supported Kubernetes and dependency matrix. Kaigentic publishes a manifest with digests, dependency images, compatibility notes, and migration instructions. Sign the manifest with a release key. For offline sites, import the bundle by the bank's approved process, verify the manifest signature with a locally trusted key, verify all file and image digests, then load images into the local registry. Ship a tested preflight that checks storage retention, identity, local model access, and connector reachability without Internet access. [Helm OCI registries](https://helm.sh/docs/v3/topics/registries/) · [Cosign verification](https://docs.sigstore.dev/cosign/verifying/verify/)

Stage releases through internal testing, a cloud canary, and bank staging before production. Replay representative histories and exercise a loan waiting on a valuer during the upgrade. Route existing executions to compatible workers until they drain or pass an explicit compatibility check. Use additive database migrations across the supported rollback window. A failed smoke test pauses the rollout. Roll back images when the schema and histories are compatible, and use a tested recovery plan for incompatible data changes. Reconcile pending external writes before reopening them after a restore. One release train and a recorded version inventory support cloud and offline sites without a fleet controller. [Temporal worker deployment](https://docs.temporal.io/best-practices/worker)

## 4. How we run it

### Team and support

Use six engineers. A staff platform lead owns runtime and security. A senior reliability engineer owns releases and recovery. A senior product engineer and a mid-level full-stack engineer own the canvas, approvals, and case experience. A senior integrations engineer and a mid-level backend engineer own connector and model contracts, fixtures, and deployment support. Pair across areas for backup coverage.

Rotate a weekly primary and secondary. Pair newer responders with a senior. During an incident, assign one engineer to coordination and customer updates and the other to mitigation. Page on sustained platform degradation, evidence integrity failures, suspected isolation breaches, or unsafe payment states. Route individual loan exceptions to the bank. Review recurring incidents weekly and update runbooks.

| Owner | Day-to-day responsibility |
|---|---|
| **Bank workflow and operations teams** | First line for loan exceptions, workflow settings, role mappings, approvals, and policy. Bank site operators handle local identity, cluster, infrastructure, data access, and connector credentials. They run local upgrades in their approved windows. |
| **Kaigentic** | Operates the cloud and owns Dx defects, urgent cloud incidents, fixes, diagnostic tools, and runbooks. Set customer-hosted response windows in the support agreement. |
| **Air-gapped escalation** | Bank operators run local health checks and collect a redacted bundle containing versions, correlation IDs, error codes, and aggregate metrics. Inspect the bundle before approved transfer. Kaigentic reproduces issues on the matching version and sends signed fixes or steps for bank operators to apply. |

### Health and recovery

Use OpenTelemetry for metrics, logs, and traces in the local backend. Propagate opaque correlation IDs through the API, workflow, Activities, and provider callbacks. Keep applicant data and model inputs out of operational telemetry. Track signals per deployment and per tenant where permitted. [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/)

| Signal | How we use it |
|---|---|
| Start-to-first-step latency and Temporal schedule-to-start latency | Track p95 and page on sustained queue growth with a breach of the pilot target. Break down by worker queue to distinguish insufficient capacity from a provider failure. |
| Aged human tasks, late callback rate, and connector retry exhaustion | Compare task age to bank-configured deadlines. Escalate loan exceptions to the bank. Page the platform team when a shared dependency drives a sustained increase across cases. |
| Decision audit failures and oldest undelivered event | Page on a persistent failure to persist a decision or forward queued actions. Run a synthetic start, wait, approval, and audit read in each deployment. |
| Restore and payment reconciliation | Drill before onboarding and quarterly. Kaigentic runs cloud drills and supports bank-led drills. Restore Temporal, application data, and evidence, then check references and reconcile external writes before reopening intake. Agree recovery objectives and alert thresholds in the pilot. |

**AI use.** I used Codex to organize requirements, explore trade-offs, draft the proposal, and verify source references and diagrams.
