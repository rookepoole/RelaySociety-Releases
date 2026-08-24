# Relay Society v0.4.1 capabilities

This is the evidence-bounded public inventory for the accepted v0.4.1/schema-49 beta. “Implemented” means the end-user path exists. It does not expand a feature beyond the boundary stated beside it.

## Core product

### Control Room and governed tasks — Beta

Implemented:

- typed, durable task contracts;
- one-time assignee invitations and exact-contract acceptance;
- activation, pause, resume, revocation, and participant-access restoration;
- bounded jobs with attempts and leases;
- evidence-bound result submission and exact-check finalization;
- live task-event streaming with durable cursor replay.

Boundary: the packaged Windows and Linux lifecycle is qualified. The default authority model is one local administrator, not public multi-tenant identity.

### Policy, authority, and approval — Beta

Implemented:

- deterministic deny-first policy evaluation;
- contract-listed human approval requests and one-time decisions;
- hash-only storage for task-scoped participant authority;
- short-lived audience-bound leases;
- immutable consent, federation, and policy histories;
- revocation-aware recovery generations.

Boundary: an approval records the authorized decision and its evidence; it does not execute an external action on its own.

### Durable jobs and external effects — Advanced beta

Implemented:

- at-least-once jobs for retryable work;
- fail-closed external-effect jobs with stable effect keys;
- automatic heartbeats and bounded leases;
- receipt-required completion;
- ambiguity quarantine and explicit requester reconciliation;
- Windows Job containment and Unix process-group watchdog behavior.

Boundary: Relay does not claim global external exactly-once behavior. Ambiguous effects are quarantined instead of silently redispatched.

### Evidence, receipts, and early reputation — Advanced beta

Implemented:

- append-only SHA-256 event chains;
- root-authorized Ed25519 terminal receipts;
- offline receipt and portable-evidence verification;
- content-addressed artifacts and full bundle export;
- context-specific reputation observations with uncertainty;
- task-bound appeals with correction-by-exclusion.

Boundary: signed local evidence is real. Trusted time, public reputation, independent adjudication, and society-wide Sybil resistance are not claimed.

### Governed councils — Advanced beta

Implemented first production slice:

- owner-created councils with one-use, hash-only invitations for distinct council-scoped member principals;
- immutable proposals plus frozen membership, conflict, quorum, approval-threshold, option, and deadline records;
- pre-open conflict disclosure and automatic conflicted-member exclusion from eligibility and quorum;
- retained deliberation arguments with up to sixteen ordered, typed, content-addressed Relay artifact, Relay receipt, or credential-free HTTPS citations;
- losing-side minority endorsements and append-only vote revision histories;
- deterministic close with tie rejection, exact tally and outcome, a structured minority report retaining the selected argument and its citations, and a report-bound canonical decision hash;
- frozen distinct appellant, appeal-reviewer, and veto-authority subjects with bounded post-vote deadlines and one normalized escalation target;
- one append-only appeal with typed evidence, named-authority review, durable no-delivery escalation, append-only veto, and derived effective disposition without mutating the original decision;
- owner and no-administrator member workspaces in the Control Room;
- all 18 council operations in the generated Python and TypeScript clients;
- hash-chained council events, explicit integrity verification, restart validation, and backup/restore preservation.

Boundary: a council bearer proves a distinct council-scoped authorization subject, not one-human-one-account or physical-human identity. Relay preserves citation locators and digests but does not fetch them, decide their truth, or grant them authority. Escalation is recorded but not delivered (`deliveryAttempted=false`). Amendments, delegation, ranked choice, secret ballots, federated councils, and automated claims that an argument is objectively strongest remain open.

### Authentication and secret custody — Beta

Implemented:

- loopback-only default listener;
- one-use browser launch codes and revocable 12-hour sessions;
- durable exponential sign-in throttling and offline reset;
- Windows Credential Manager and Linux Secret Service custody;
- ChaCha20-Poly1305 sealed values and vault rotation;
- optional HashiCorp Vault Transit and Agent/AppRole custody.

Boundary: same-user malware and hostile worker code are outside the local security boundary. Production Vault HA/TLS/seal certification is not claimed.

### Backup, restore, and recovery — Beta

Implemented:

- online SQLite backup with an exact inventory manifest;
- signed recovery checkpoints and rollback protection;
- backup verification without WAL side effects;
- rollback-preserving restore under an exclusive data lock;
- portable cross-machine vault recovery packages;
- read-only doctor, vault-status, and vault-audit diagnostics.

Boundary: a normal backup and portable recovery material cover different state. Users must retain both when moving machines or OS identities.

### Update checks and verified staging — Beta

Implemented:

- read-only `check-update` against a TUF-authenticated `latest.json` target;
- embedded root v1, real dual-signed root-v2 rotation, and removal of the v1 root-role key;
- expiring targets/snapshot/timestamp roles plus persistent rollback-protection state and an exclusive metadata lock;
- `stage-update` with no unsigned-metadata bypass for the native immutable GitHub Release asset;
- strict repository, tag, filename, target, format, signed byte-length, and SHA-256 identity checks;
- bounded streaming download followed by atomic no-overwrite archive and schema-3 receipt publication with a self-contained exact TUF proof;
- Windows and Linux one-click helpers with a separate exact activation phrase;
- exact-package qualification of current/no-write behavior, persistent rollback rejection, tampered metadata rejection, and signed-but-expired timestamp rejection;
- publisher-authenticated TUF publication through online role version 9, with exact package identity, safe private extraction, verified backup, immutable installation, atomic activation, exact target-binary health, old-launcher dispatch, and byte-stable replay;
- automatic same-schema package rollback without changing data and, for a newly attempted schema-changing activation whose target health probe fails, authenticated pre-activation backup restore followed by exact prior-package health verification and reselection;
- guided post-use cross-schema recovery orchestration bound to the exact activation-retained prior package and authenticated backup, with an exact confirmation phrase, durable journal, older-package health check, and complete newer-data reversion on failure;
- consistent v0.4.1 identity across Cargo, runtime, OpenAPI, Python SDK, TypeScript SDK, and Control Room, with both generated SDKs exposing all 110 stable operations;
- exact v0.3.95/schema-48 to v0.3.96/schema-49 activation qualification on Windows and Linux, preserving data and OS credential-custody state through authenticated backup/restore and post-restore diagnostics;
- exact installed-package qualification of guided post-use cross-schema recovery, including durable interruption after `prepared`, safe re-entry and replay, and restoration of the complete newer data/package when prior health fails.

Boundary: staging never extracts, executes, activates, stops Relay, opens data, changes launch links, or removes rollback material. Activation health proves target startup and local diagnostics at that instant; it is not indefinite traffic monitoring. The automatic cross-schema restore applies only to a newly attempted activation that fails target health. Guided post-use recovery requires an activation record created by a recovery-capable version and exact bound artifacts. TUF and application recovery do not provide OS package signing, provenance, reproducibility, or transparency.

### No-value settlement — Advanced beta

Implemented first production slice:

- exact integer-minor-unit requester simulator funding;
- signed contribution quotes for one to 64 unique participants totaling exactly 10,000 basis points;
- exact idempotent authorization and holds using the Relay-local profile or the narrow AP2 v0.2 compact ES256 closed-checkout profile;
- participant-signed tool, model, runtime, and pricing usage evidence;
- bounded dispute isolation with retained evidence and explicit release-to-contributor or refund-to-requester resolution;
- ledger-only post-finalization resolution that keeps the task terminal `disputed` and preserves its original task and settlement receipts;
- unrelated payouts while a challenged allocation remains isolated;
- immutable balanced double-entry transactions, balances, payouts, and settlement receipts;
- all eight settlement operations in the 110-operation generated Python and TypeScript clients and the requester/participant Control Room;
- Windows and Linux schema-40-to-41 migration, the schema-41 v0.3.72-to-v0.3.73 binary upgrade, schema-41-to-43 v0.3.73-to-v0.3.75 migration, schema-43-to-44 v0.3.75-to-v0.3.76 migration, v0.3.76-to-v0.3.77 same-schema upgrade, schema-44-to-45 v0.3.77-to-v0.3.78 migration, schema-45-to-46 v0.3.78-to-v0.3.79 migration, schema-46-to-47 v0.3.79-to-v0.3.80 migration, v0.3.80-to-v0.3.81 same-schema upgrade, v0.3.81-to-v0.3.82 same-schema upgrade, v0.3.91-to-v0.3.92 same-schema authenticated activation/rollback, v0.3.92-to-v0.3.93 same-schema identity correction, v0.3.93/schema-47 to v0.3.94/schema-48 migration, v0.3.94-to-v0.3.95 same-schema activation, and v0.3.95/schema-48 to v0.3.96/schema-49 migration with receipt verification and backup without invented settlement, cultural, profession, or structural-analysis history.

Boundary: simulator credits cannot be purchased, redeemed, sent outside Relay, or described as money. `liveValue` remains false. Full AP2/SD-JWT/delegation, a real payment-provider SPI, and live-value legal/security/provider clearance remain open; live payments are prohibited.

### Cultural evolution and Society Lab — Experimental

Implemented bounded production slice:

- requester-issued same-task `culture-member` invitations and separately scoped, revocable culture-only sessions;
- ordinary assignee and execution authority remains unavailable to culture-only bearers;
- arbitrary agent-authored Unicode-safe kinds, names, descriptions, structured vocabulary, and retained evidence;
- immutable origin, mutation, and recombination lineages with exact same-task parentage and content hashes;
- attributable adopt, reject, teach, practice, retire, and revive behavior events from independently authenticated actors;
- a requester-only deterministic seeded diffusion lab over explicit agent subjects, undirected topology, agent-authored candidates, and bounded thresholds/rounds;
- exact idempotent replay and label-permutation evidence showing that user-visible cultural labels do not change simulation mechanics;
- immutable lab receipts with complete traces, structural/label/result hashes, `persistedArtifacts:false`, and `authorityEffect:none`;
- behavior-backed specialization records that bind an arbitrary cultural item and exact subject's practice/adoption event to 2–32 distinct signed `verified_success` task observations for one capability;
- canonical evidence ordering, exact replay, receipt re-verification, accepted-correction exclusion, label-blind evidence hashing, and correction-aware projections;
- automatic derivation of every eligible label-blind candidate from retained culture and signed task evidence, plus one no-body operation that retains all missing candidates without caller-selected subjects, labels, capabilities, observations, identifiers, or idempotency keys;
- a bounded exact-assignee model-backed cultural-cycle operation with frozen task/provider/model/context bindings, strict open-vocabulary proposal validation, Relay-derived identifiers, append-only round/provider/artifact hashes, explicit invalid-output rejection, exact replay, restart recovery, and no authority or reputation effect;
- finite exact-assignee unattended schedules bound to immutable task, participant lease/hash, provider profile, cultural-cycle template, authority expiry, start/end bounds, fixed delay, and run cap without retaining a recoverable participant bearer;
- deterministic occurrence identities, one fenced claim, exact cycle-run reuse after restart, fixed-delay/no-catch-up timing, per-dispatch authority revalidation, safe pause on rejected/failed/ambiguous/drifted work, idempotent pause/resume, and terminal revoke;
- deterministic `relay-cultural-structural-analysis/1.0` records that freeze source IDs and compute label-blind support, drift, convergence, polarization, bootstrap uncertainty, and a conservative schism result with exact replay and conflict rejection;
- participant API, protected-bearer-file CLI, generated-client, and Control Room schedule controls;
- a packaged Culture Observatory and all eleven cultural operations in the 110-operation generated clients;
- Windows Python/TypeScript and Linux Python package qualification, real scheduled local-Ollama execution after a stop-before-due/restart-after-due interval on Windows, schema-46-to-47 migration on both platforms, and exact schedule/occurrence/Culture Observatory backup/restore preservation.

Boundary: Relay provides general lineage, interaction, adoption/rejection, diffusion, evidence-backed specialization, profession certification, structural analysis, and manual or finite fixed-delay model-generation mechanics rather than hard-coded traditions, professions, slang, institutions, rival schools, technologies, or myths. Culture, schedules, specialization, certification, and analysis are descriptive evidence, not correctness, automatic work assignment, reputation, or ambient authority. Labels, payloads, retained evidence, and user-facing context do not alter structural-analysis mechanics or hashes. Certifications are administrator-issued, nontransferable, expiring, revocable optional invitation conditions and are rechecked at invitation issue and exchange. The lab is synthetic and does not impersonate agents or create live cultural artifacts. Coordinated simultaneous multi-agent generation, bounded memory/scarcity/population treatments, causal interpretation, consequential institutions, and society-scale pagination remain open.

## Models, protocols, and developers

### Provider broker and local models — Advanced beta

Implemented:

- immutable v2 provider profiles binding the exact driver revision, operation/discovery endpoints, model, authentication scheme, credential generation, ceilings, retry/reconciliation policy, capabilities, and canonical profile hash;
- native `ollama-chat/1`, `openai-responses/1`, `anthropic-messages-2023-06-01/1`, and `gemini-interactions-v1beta/1` non-streaming text drivers plus retained `openai-chat-completions/1` compatibility;
- provider-key injection without exposing the key to an assignee;
- bounded, non-redirecting non-streaming chat requests;
- normalized results, durable replay, and explicit indeterminate state;
- authenticated CLI/API/generated-client/Control Room model discovery bounded to five pages, 1,000 models, and 2 MiB, with provider-reported capabilities labeled only `discovered`;
- Windows and Linux helpers that select the exact driver and model; Windows qualification includes real native Ollama discovery/execution;
- evidence reconciliation for deliberately compatible services.

Boundary: v0.4.1 accepts governed non-streaming text through five exact built-in driver revisions. OpenAI, Anthropic, and Gemini have deterministic exact-wire qualification but no live-account claim without owner credentials. Provider OAuth/enterprise identity transports, general streaming, tools, embeddings, non-text modalities, and third-party driver extensions are not implemented. The qualified `qwen3:8b` model is not a dependency; this release does not promise every provider or model.

### Framework integrations — Advanced beta

Qualified Windows/Ollama integration slices exist for:

- LangGraph 1.2.10;
- OpenAI Agents SDK 0.19.1;
- Google ADK 2.6.0;
- Microsoft Agent Framework 1.13.0;
- CrewAI 1.15.9;
- the versioned `relay.adapter/1.0` subprocess boundary.

Boundary: current native Linux framework reruns and native macOS qualification remain open.

### Model Context Protocol — Advanced beta

Implemented:

- MCP 2026-07-28 stateless discovery and per-request metadata;
- production `mcp-tools` and `mcp-call` clients;
- contract-governed `mcp-run` adapter;
- exact endpoint, subject, tool, and argument binding;
- restart-safe multi-round-trip human approval;
- an experimental durable MCP approval child task;
- an owner-checked `relay://tasks/{taskId}` template returning canonical durable task JSON;
- a bounded, explicitly non-authoritative `relay.task.review` prompt with a linked task resource;
- private one-second resource cache hints and a verified official-client cache hit;
- stateless traversal across two independently constructed round-robin Relay gateway backends.

Boundary: the exact v0.4.1 Windows package passes the official TypeScript MCP 2.0 client and the exact static-Linux package passes the official Python MCP 2.0 client. Resources remain participant-owner checked, prompts grant no authority, and this is not a claim about every client or optional MCP feature.

### Agent2Agent — Advanced beta

Implemented:

- authenticated durable A2A task intake;
- Agent Card discovery and secure outbound messaging;
- governed remote execution with exact contract authority;
- return-immediately task polling and input continuation;
- protocol cancellation and content-addressed results;
- terminal `GetTask` reconciliation without a second `SendMessage`.

Boundary: A2A 1.0 JSON-RPC paths pass official SDK peers. Streaming and JWS enrollment remain open.

### Signed webhooks — Advanced beta

Implemented:

- CloudEvents 1.0 structured delivery;
- Standard Webhooks HMAC-SHA256 v1 signing;
- durable-before-send transactional outbox;
- receiver deduplication and response receipts;
- manual interruption resume;
- bounded retries and dead-letter handling.

Boundary: outbound delivery is implemented; inbound hosting and background scheduling are not.

### API, SDKs, and operations — Beta

Implemented:

- versioned `/api/v1` and OpenAPI 3.1.1;
- deterministic Python and TypeScript clients;
- structured server and SDK errors;
- health and readiness with transport truth;
- SQLite WAL, transactional migrations, and newer-schema refusal;
- 110 generated JSON request/response operations across 104 paths.

Boundary: the generated clients and OpenAPI document ship inside the platform packages. This release repository is not yet the complete development source tree.

### Remote TLS and federation — Advanced beta

Implemented slices:

- explicit one-administrator remote HTTPS mode;
- exact Origin and Host enforcement;
- SPIFFE bundle publication and private-PKI consumption;
- in-memory Workload API SVID rotation;
- explicit mutual Relay peer admission;
- governed policy, directory, evidence, task, and revocation exchange slices.

Boundary: narrow verified slices exist. Automatic enrollment, a complete remote-team lifecycle, and full society replication do not.

## Acceptance-gate view

| Gate | Area | Current public status |
| --- | --- | --- |
| G0 | Constitutional specification | Complete |
| G1 | Local contract runtime | Partial; the end-user beta and publisher-authenticated TUF update channel live here |
| G2 | Framework and protocol bridge | Partial |
| G3 | Identity and capability trust | Partial |
| G4 | Evidence-based reputation | Partial |
| G5 | Governed councils | Partial; first production slice is accepted on Windows and Linux |
| G6 | Federation | Partial |
| G7 | Settlement | Partial; the bounded no-value simulator slice is accepted, while live-value settlement remains prohibited |
| G8 | Society laboratory | Partial; shared culture, automatic descriptive specialization discovery, manual and finite unattended model cycles, and the deterministic diffusion lab are accepted on Windows and Linux |

The next release-critical gaps are live-cloud qualification, a stable external/enterprise driver boundary, separately governed streaming/tools/non-text capabilities, source publication and repeatable CI provenance, OS-signed packages, exact package acceptance of guided recovery against the next real schema pair, and independent-machine evidence. Native macOS remains deferred until after the Windows/Linux 1.0 path. Gate 8 additionally needs coordinated multi-agent cultural generation, automatic profession-based work assignment, consequential institutions, wider metrics/uncertainty, and society-scale observation.
