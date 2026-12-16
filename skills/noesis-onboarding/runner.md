# Optimization runner

Inspect the actual selected workflow's client configuration and label references
without reading secrets. Metadata registration or a captured trace alone is not
proof of candidate compatibility. If candidate wiring is missing, propose the smallest
approved eval-only wiring here. If safe wiring is not possible, stop and report the
missing prerequisite. Do not migrate clients implicitly during runner installation. Preserve the separate baseline and candidate responsibilities, and
require declared scoped evaluation labels, fresh state and isolation checks before
execution. Do not require a production deployment: work in the checkout where I pasted this.

## Plan the smallest replay adapter

Read this before preparing the combined setup proposal. Do not implement the runner
before explicit confirmation of its scope and the exact edits.
Agree on <repository>/noesis_integration/ or reuse an existing approved integration
folder. Generate only necessary files: README, thin original-workflow adapter,
create_runner factory, noesis.toml and focused tests. Add evaluation_setup.py, fixture
files, Docker configuration or an optional .sh/Make target ONLY when needed.
Prioritize complete usable files and one clear launch command, not manual orchestration.
Scripts are conveniences, never a replacement runner or a mandatory scaffold.
The dashboard supplies approved case inputs. A queued-job acknowledgement is not a completed application outcome; preserve the actual sync/async contract and wait for the authoritative completion. Generate NEW candidate results by invoking
the same original callable; stored baseline outputs/reviewed references are evaluation
comparators, never responses to replay. Preserve complete nested returned results.
Reuse one shared declaration, adapter and completion boundary from tracing.

## Prepare an isolated evaluation environment when state or side effects require it
A stateless workflow needs no database/container setup. For a stateful workflow,
inventory identity/authentication, database/checkpoint/cache/file state, application
credits, external tools, emails, submissions, payments and observability destinations.
Discover existing test auth/identities, storage configuration, fixtures and dependency
injection seams in non-secret source and tests; confirm which are approved for this workflow.
Reuse suitable existing test/staging resources first. For each real third-party call,
inspect its destination, credential scope, writes, notifications, payments, quotas and
costs. Prefer an approved third-party test endpoint. If unavailable, offer a small local
mock or test harness inside noesis_integration/ using existing injection seams, only
with explicit approval. State exactly what it replaces and verify that it preserves the
behavior under test. Never skip or substitute a call silently; stop if no safe, comparable
path exists. Where an approved seam is missing,
propose and, after file-edit approval, GENERATE the minimal configuration/preparation files
only inside noesis_integration/, using existing app APIs. If a generic hook in the original application is
unavoidable, obtain exact-diff approval before editing and preserve ordinary defaults.
Do not introduce a generic sandbox service, database adapter or replacement workflow.
Explain exactly which resources/data/costs are involved, then OFFER to provision them
and run isolation checks with explicit approval. Ask before provisioning resources or
loading/using credentials; have me supply any needed test credentials privately and locally.
Creating files does not authorize Docker/cloud operations, credentials, accounts,
database writes, seeding, data copies or cleanup. Never do those on import, factory construction or metadata registration.
Use approved private environment loading and test-scoped credentials. Verify resource
identity and non-secret destinations BEFORE importing settings or cached clients.
Inherited production variables/dotenv defaults must not restore live destinations.
Fake usernames, localhost, Docker or a different database name do not prove isolation.
Check credential scope as appropriate; an isolated database does not isolate external APIs.
For auth, identify the actual HTTP/service boundary and ownership context. Use test
identities or approved service-level entrypoints, never copied sessions, fabricated
JWTs or auth bypasses. Disclose omitted layers; don't claim end-to-end coverage.
Preserve normal service ownership, credit reservation/settlement and refunds; no
billing exemptions or production-credit grants as an installation shortcut.
For each trial, validate the exact saved input's frozen source/version, prepare fresh
owned identities/threads/request IDs/checkpoints and approved test allowances where
needed. Every candidate must receive equivalent model-facing source data and state.
Map identifiers locally without altering Noesis's authoritative captured input.
Keep real-user data copies separately consented; synthetic fixtures are not fabricated
benchmark outcomes. Restrict resets to integration-owned test records, never broad deletes.
Refuse missing snapshots, unknown resource identities, already-cached production settings
or unresolved side effects BEFORE model inference. No fallback to production resources.
These workflow-specific checks are NOT an enforced universal sandbox. Stop if safe
execution is unverified or requires an unapproved change. Document residual risks.

## Scoped candidate execution, not ordinary serving clients
Verify installed candidate_execution={version: 1, protocol: 'openai_chat_completions'}
in the version-2 execution policy and approved bounded attempts/time/output allowance.
Inside the active Application invocation use the framework-independent
noesis.bind_models(original_models, candidate_factory=...), supported
noesis.langchain_models(original_models, settings=<explicit per-role settings>), or the
optional noesis.openai_models({label: OpenAIModel(client, model)}) helper for raw
OpenAI Chat Completions. The LangChain helper is conditional on a compatible LangChain model
interface and verified tools, structured output and stream behavior; this is not blanket ChatAnthropic-to-ChatOpenAI compatibility.
Verify compatible langchain-openai 1.x and
request approval before dependency changes or other optional dependency updates. Inject models BEFORE
original tool/structured-output binding; don't substitute pre-bound parser Runnables.
The factory builds dependencies, never performs inference or selects concrete models.
Use scoped candidate_http_client transports with runner authorization AND the active
claim, not ordinary tracer-key clients or original provider credentials. The backend
alone selects concrete candidates. Preserve explicit model settings and protocol limits;
no hidden modes, global/cached mutations, frontier fallback or silently dropped features.
Noesis adoption for ordinary application use does not replace this claim-bound path.
Historical original-provider baselines remain pinned; client/protocol changes can
influence results and must not all be attributed to model substitution.
Check stored examples' revision, policy and preserved state for actual compatibility.
If adding candidate routing requires a supported next revision/fresh capture, explain
that before edits; don't silently upgrade historical snapshots or promise their reuse.

## Verify, register, then hand off; do not start jobs
Offline-test the SAME original workflow, final parsing, actual tools/streaming, fresh
state per candidate, scoped claims/credentials, denied production access where testable,
terminal evidence, cleanup and no fallback. Verify ordinary app defaults are unchanged
by runner wiring and that missing or unsafe test settings fail preflight before polling
or inference, never falling through to production auth, storage or external services.
Only claim what was tested. Mocked models plus real test storage are not live model
compatibility or security certification; resource tests need separate approval.
create_runner is an async context manager yielding (Noesis, Application), owning
resource lifetimes. Keep declaration/baseline/revision/execution policy consistent
with registered tracing; preserve existing configuration revisions and evidence.
Use one noesis.toml: [noesis], entrypoint='<actual.module>:create_runner', project_dir='..'
for an immediate child folder. Only set env_file if the approved loader uses it; record
the actual relative path. Multiple configs are an error; deeper folders use --config PATH.
Do not invent a new CLI or sys.path hacks. Confirm the exact register-only launch in
the combined setup confirmation (uv run noesis register for uv projects, or the installed
CLI or --register-only path where appropriate). After offline checks and before recording,
use that approved launch method, working directory and configuration. Check only whether
NOESIS_RUNNER_KEY is present in the exact authorized registration process after its loader
has run, not in an unrelated shell. Never read secret files or expose key values. If the
key is visible there, proceed without asking again. If not, name which process and loader
were actually checked (or say if presence could not be verified there), and give one
concrete next step to make the key available through that configuration. Do not infer that
the key is missing everywhere or switch loaders without approval. Require accepted=true,
ready_for_capture=true and matching revision/policy. The installed register-only CLI checks receipt readiness;
verify the local declaration and baseline used by both the tracer and the runner factory,
and compare any available non-secret dashboard readback. Registration sends configuration metadata, not source or
provider keys; it does not verify live replay. Never use polling to test connectivity.
Hand off for capture only after verifying the registered configuration, local capture
wiring and comparable inputs. Review the saved trace, confirm or correct references,
and save dataset and evaluation settings separately in the same conversation.
Before optimization ask what acceptable/rejected outcomes and non-negotiable failures
mean. Reviewed references are not perfect ground truth; don't invent evaluators,
arbitrary hard gates or claim JSON review establishes PDF visual quality.
For hosted optimization, connect the noesis runner before preview. With explicit
permission to poll, OPEN A NEW TERMINAL at the actual application root, load the approved
private configuration and use uv run noesis runner (or the existing-interpreter equivalent).
Do not execute it during installation: polling can consume already-approved jobs.
Wait for the noesis dashboard to show the runner connected, then choose **Preview optimization**.
Review the exact dataset, execution policy and budget, and explicitly approve the new
experiment before **Approve and run**. Preview does not approve or start a new experiment.
Counts are not dollar caps. Partial/refused/truncated/incomplete evidence cannot be
passing quality results; don't retry failures into apparent success.
An optional launcher may preflight and confirm before delegating to that same command.
Runner startup does not generate baseline traffic, grant consent, activate a candidate,
edit production configuration or deploy. Serving Apply remains explicit and revision-checked.
Report files prepared, offline verified, resources verified, metadata registered and
live tracing/replay NOT yet verified separately. Capture-only is a partial milestone,
not a completed optimization integration. Preserve all data/credential/billing boundaries.
