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
| **PostgreSQL and object storage** | PostgreSQL owns releases, case intake, tasks and event receipts, the delivery outbox, payment attempts, and the audit index. Object storage owns encrypted documents and retained evidence and decision records. Workflow histories carry opaque references and minimal routing facts. |
| **Local dependencies** | Use approved identity, secrets, keys, object storage, model inference, and telemetry services. The model adapter accepts explicit evidence and returns a schema-checked draft with evidence references. The agent has no direct write access to bank systems. |

**Sizing assumptions.** Assume 10 cloud banks, each starting 1,000 cases per day (10,000 in total). If cases remain open for 10 days on average, roughly 100,000 are open in steady state. Most are expected to be waiting. Size API replicas for peak starts and callbacks, and worker replicas for runnable steps and timer wake-ups. Load-test these peaks, enforce tenant quotas, and cap connector and model concurrency.

### Run lifecycle and failures

#### Start a case

Publishing fixes the graph, rules, prompt, model revision, and connector contracts in an immutable release.

```mermaid
flowchart LR
    API["Dx API<br/>Receive intake"] --> DB["PostgreSQL<br/>Create case, pin release,<br/>enqueue start<br/>(one transaction)"]
    DB --> Dispatch["Dispatcher<br/>Start with stable<br/>Workflow ID"]
    Dispatch --> T["Temporal Workflow<br/>First Activity records<br/>start and loads graph"]
    T --> Run["Interpreter<br/>Execute steps, wait,<br/>advance to completion"]
```

Retain the unique workspace-scoped intake key and start status in PostgreSQL beyond Temporal retention. Temporal uses the recorded graph on replay. Set Use Existing for open runs and Reject Duplicate for retained closed runs. [Temporal Workflow IDs](https://docs.temporal.io/workflow-execution/workflowid-runid)

#### Wait for an approval or external result

Register the wait ID before exposing the approval task or calling a provider. A valuation callback follows the same path as an approval.

```mermaid
sequenceDiagram
    participant T as Temporal and worker
    participant P as PostgreSQL
    participant D as Dx API and dispatcher
    participant H as Underwriter or provider
    T->>P: Register task or request via Activity (wait ID)
    Note over T,H: Durable wait with reminder and deadline timers
    alt First valid event wins
        H->>D: Submit approval or result
        D->>P: Authorize and commit receipt + outbox
        D-->>H: Received (event ID)
        D->>T: Signal with wait ID and event ID
        T->>P: Record applied receipt and close wait via Activity
    else Deadline wins or no response
        T->>P: Expire wait and escalate via Activity
    end
```

The inbox shows **received** until the workflow records **applied**, **superseded**, or **expired**. Receipt insertion and wait closure lock the same PostgreSQL row. [Temporal message passing](https://docs.temporal.io/encyclopedia/workflow-message-passing)

#### Recover from failures

| Failure | Recovery |
|---|---|
| Start or Signal delivery interrupted | The outbox retries with the same Workflow or event ID. Reconcile unresolved starts before Temporal retention expires. |
| Duplicate or late callback | Return the original receipt for duplicate event IDs. Use the stored winning event or expiry to resolve pending and late receipts, even after the workflow closes. |
| Activity failure or worker crash | Set timeouts and bounded retries per operation. Retry safe reads and idempotent writes with the same operation key. |
| Disbursement timeout or crash after authorization | Persist the operation reference before the call and allow one submit per authorization. Retry status lookups separately and reconcile before a fresh authorization. |

[Temporal Activity definitions](https://docs.temporal.io/activity-definition)

### Deployment, isolation, and evidence

| | Kaigentic cloud | Bank installation |
|---|---|---|
| **Runtime** | Shared regional Kubernetes and application PostgreSQL. Use Temporal Cloud with a namespace and scoped service credentials per bank. Confirm the approved data region during onboarding. [Temporal Cloud regions](https://docs.temporal.io/evaluate/cloud/regions) | Dedicated installation on bank Kubernetes, with self-hosted Temporal and bank-approved storage, identity, secrets, inference, and monitoring. |
| **Workspace** | SSO groups map to workspace roles. Enforce tenant and workspace scope on reads and writes with application authorization and PostgreSQL row-level security. Runtime roles own no tables and have no bypass privilege. [PostgreSQL row security](https://www.postgresql.org/docs/current/ddl-rowsecurity.html) | Apply the same workspace controls to branches, teams, or products. Air-gapped sites use a local registry, model, connectors, and telemetry, with egress denied by default. |

**Scope across background work.** The dispatcher loads scope from the committed outbox row. Workers verify the namespace and case binding against the stored case. Both set tenant and workspace scope per database transaction and use scoped evidence access and connector credentials. Limit raw Temporal histories to authorized platform operators. Bank auditors use workspace-scoped Dx exports with logged access.

**Decision evidence.** Before a decision advances the case, conditionally create its retention-locked record under a stable decision ID and update the searchable index. Capture the case, step, actor, time, outcome, reason, and applicable release, policy, model, and prompt versions. Record exact object version IDs and digests for the evidence used, including the valuation, rules result, draft the reviewer saw, and final decision. Apply the decision's retention and legal holds to the referenced versions. A retry verifies the record and repairs its index entry. Rebuild the index from locked decision records and verify their references. Separate audit writing from retention administration. Size for seven years and configure retention with each bank. [S3 Object Lock](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html)

### Architecture trade-offs

- **Isolation.** Shared cloud lowers per-bank cost. Dedicated sites isolate failures and data at higher cost.
- **Orchestration.** Temporal avoids custom timers and replay code. Bank sites must operate and upgrade it.
- **Authoring flexibility.** Typed steps, bounded rework, and one underwriting agent simplify validation and audit, limiting what bank teams can configure.
- **Infrastructure.** Outbox, explicit evidence, adapters, and version inventory reduce dependencies. Add a broker for fan-out, retrieval for evidence search, MCP for tool reuse, or fleet control for rollout coordination.

## 2. The home loan on Dx

Assume Indian retail home lending. The bank owns the lending policy, evidence criteria, approval thresholds, and final decision. A loan designer maps valuation fields and sets a deadline and exception queue on the canvas. A bank integration engineer implements an adapter when the valuer uses a new API. Kaigentic owns the connector contract and reusable wait, reminder, and result intake, so the bank can change loan routing without rebuilding the adapter.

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
    participant H as Underwriter
    participant D as Dx API and inbox
    participant T as Temporal
    participant W as Dx worker
    participant V as Valuer
    participant C as Core banking
    T->>W: Run valuation Activity
    W->>V: Request valuation
    Note over T,V: Wait with reminder timer
    V->>D: Return authenticated result
    D->>T: Signal valuation result
    T->>W: Evaluate rules, draft, and create review task
    H->>D: Open review task
    D-->>H: Show rules, evidence, and draft
    H->>D: Approve with reason
    D->>T: Signal decision
    Note over D,T: Record approval and obtain senior sign-off if required
    T->>W: Run payment Activity after acceptance and legal sign-off
    W->>W: Authorize attempt against current policy in PostgreSQL
    W->>C: Submit disbursement
```

Missing documents open a resubmission task with a deadline. A valuation below the purchase price can lead to a smaller offer or a recorded decline. The SDLC below shows what happens when policy changes after the borrower accepts.

## 3. Deep dives

### No-code SDLC

1. **Build.** A bank maker edits a draft in a development workspace. Dx checks step types, input mappings, every branch's destination, bounded rework, and role assignments. Show a graph and configuration diff against the live release.
2. **Test.** Run the production interpreter with synthetic applications, fake providers, and test-only credentials. Cover missing documents, low valuation, senior approval, duplicate and late callbacks, and a worker crash around payment submission. Test both orderings of policy activation and payment authorization. Try approving a valid case from the wrong workspace. Check that the assessment cites supplied evidence and flags missing facts.
3. **Approve and promote.** A different user in the approver role signs off on the exact tested release and policy digests. Promote that immutable artifact and bind environment-specific credentials separately. Audit the author, approver, evidence of tests, and activation. A rollback changes the active release for future starts.
4. **Handle active cases.** Cases keep their workflow release. A new policy applies to new cases by default. For a mandatory change, a bank policy owner records the effective version and affected scope. Gate offer issuance and payment on the applicable policy and matching approvals. Suppose a borrower accepted under v1 and v2 takes effect before payment. In PostgreSQL, policy activation and the worker's transition from reserved to sending lock the same policy scope row. If v2 wins, cancel the reservation, rerun the rules and required approvals under v2, and get fresh acceptance if the offer changes. Keep both sets of evidence and decisions. If sending wins, that authorization covers one attempt, which can reach core banking after activation. Bank payment operations reconcile any unknown outcome by operation reference. A fresh policy check and confirmation that the prior attempt cannot settle are required before another submission.

### Running many installations

Use one versioned Helm chart and the same image digests across deployment types, with validated site configuration. Publish a signed manifest with dependencies, digests, supported versions, and migration steps. At offline sites, verify signatures with a locally trusted key and verify digests before importing images. Run an offline preflight for retention, identity, inference, and connector reachability. [Helm OCI registries](https://helm.sh/docs/v3/topics/registries/) · [Cosign verification](https://docs.sigstore.dev/cosign/verifying/verify/)

Use Temporal Worker Versioning to pin cases to a worker build. Assume the TypeScript SDK. Worker Versioning requires SDK 1.12 or newer and self-hosted Server 1.29.1 or newer. List the exact tested versions and image digests per release. Replay histories and exercise a loan waiting on a valuer before a cloud canary or bank rollout. Keep prior workers until their cases drain. Use additive database migrations across the rollback window. Pause on smoke-test failure and roll back new starts to the prior build while keeping compatible workers available for existing cases. Use the tested recovery plan for incompatible data changes. [Temporal Worker Versioning](https://docs.temporal.io/production-deployment/worker-deployments/worker-versioning)

## 4. How we run it

### Team and support

Use six engineers. A staff platform lead owns runtime and security. A senior reliability engineer owns releases and recovery. A senior product engineer and a mid-level full-stack engineer own the canvas, approvals, and case experience. A senior integrations engineer and a mid-level backend engineer own connector and model contracts, fixtures, and deployment support. Pair across areas for backup coverage.

Rotate a weekly primary and secondary. Pair newer responders with a senior. During an incident, assign one engineer to coordination and customer updates and the other to mitigation. Page on sustained platform degradation, evidence integrity failures, suspected isolation breaches, or unsafe payment states. Route individual loan exceptions to the bank. Review recurring incidents weekly and update runbooks.

| Owner | Day-to-day responsibility |
|---|---|
| **Bank workflow and operations teams** | Own loan exceptions, policy, approvals, and payment reconciliation. Bank site operators own local identity, infrastructure, connector credentials, Temporal persistence, backups, restores, and upgrades. |
| **Kaigentic** | Owns cloud Dx operations and application-data recovery. Temporal Cloud operates the orchestration service. Kaigentic coordinates service incidents and owns Dx fixes, deployment tooling, and local recovery runbooks. Set bank-hosted support response windows by contract. |
| **Air-gapped escalation** | Bank operators run local health checks and collect a redacted bundle containing versions, correlation IDs, error codes, and aggregate metrics. Inspect the bundle before approved transfer. Kaigentic reproduces issues on the matching version and sends signed fixes or steps for bank operators to apply. |

### Health and recovery

Use OpenTelemetry for metrics, logs, and traces in the local backend. Propagate opaque correlation IDs through the API, workflow, Activities, and provider callbacks. Keep applicant data and model inputs out of operational telemetry. Track signals per deployment and per tenant where permitted. [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/)

| Signal | How we use it |
|---|---|
| Start-to-first-step and Temporal schedule-to-start latency | Pilot target of p95 under 30 seconds from case intake to the first Dx step. Page if the target is breached for 15 minutes with growing queues. Compare worker queue delay with connector latency to locate the bottleneck. |
| Aged human tasks, late callback rate, and connector retry exhaustion | Compare task age to bank-configured deadlines. Escalate loan exceptions to the bank. Page the platform team when a shared dependency drives a sustained increase across cases. |
| Decision audit failures and oldest undelivered event | Page on a persistent failure to persist a decision or forward queued actions. Run a synthetic start, wait, approval, and audit read in each deployment. |
| Restore and payment reconciliation | Drill before onboarding and quarterly. Kaigentic restores cloud application data and evidence and coordinates Temporal recovery with the service provider. Bank operators restore the on-site stack. Verify audit references and reconcile external payments before reopening intake. Set recovery objectives in the pilot. |

**AI use.** I used Codex to organize requirements, explore trade-offs, draft and revise the proposal, and verify sources and diagrams.
