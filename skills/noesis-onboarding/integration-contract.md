# Integration contract

## Approval and ownership
Preserve application identity, keys, active assignments and historical evidence.
Prompt I authorizes drafting the non-secret proposal in the integration README, not applying
it. Otherwise, get explicit approval before writing notes; read-only inspection alone
never authorizes creating files.
Preserve prompts, parsing, branching, tools, business rules and complete original results.
Call the ORIGINAL workflow, not a copied agent or a replacement implementation.
Before editing, propose the exact files, dependency changes, task boundary and verification.
Keep all diffs in the approved integration README, never in chat. Link to the exact
approval section before applying original-source hooks. Follow the approval checkpoints
in SKILL.md; a later scope change requires fresh approval.
Minimal original-source edits need exact-diff approval and preservation tests; keep
ordinary defaults outside explicitly approved connection changes. No monkey-patching
constructors, cached clients, globals or SDK internals. Never patch the installed SDK
or add application-specific Noesis backend behavior. If unsupported, explain the gap.
Never commit, stage, push, reset, change Git tracking, open a PR or deploy.
Never read .env contents, secret stores, credential values or private user documents.
Never put keys into chat, source, logs, fixtures, browser storage or command arguments.
Have me configure credentials privately through my existing local loader; refer only to
variable names, never values, and verify exclusion from Git without opening the file.
Ask before commands that load/use credentials, metadata registration, resource
operations, application execution or data access/copying.
Before paid baseline/candidate/judge calls, capture uploads or runner polling, obtain
separate explicit approval. Setup does not grant dashboard capture consent.
Do not automatically create applications, rotate keys, apply assignments or start jobs.
A recommendation is not activation. Never add provider fallback or operator-funded calls.
Provider credentials and baseline billing stay with the customer. Hosted BYOK is paused.

## Use the installed public SDK contract
Choose the SDK for the selected workflow's runtime, not just a language found in the repository.
For a Node.js workflow, use [the TypeScript reference](./typescript.md) to select the supported raw Chat Completions or Vercel AI SDK path at the actual dependency seam.
Do not apply Python commands or APIs to that workflow. If the runtime is ambiguous, ask before installing.

### Python
Use the official public Noesis client library: noesis_ai (Python >=3.12).
Read the PyPI README and, after approved installation, bundled docs/examples under
<application-python-prefix>/share/noesis_ai/. Verify actual installed APIs/version;
unpublished source does not establish release support. For hosted Optimize, use
`noesis_ai==0.7.7` or a newer release verified against the same hosted contract.
Upgrade older installations and verify the resolved version; do not bypass this check
just because the SDK is already installed. The copied onboarding prompt authorizes only SDK installation after a brief
read-only runtime/package check, including its ordinary dependency resolution and
manifest/lockfile updates. Use the existing package manager (`uv add "noesis_ai==0.7.7"` for uv
projects, or `python -m pip install "noesis_ai==0.7.7"` with the existing interpreter for pip).
Ask before unrelated dependency, runtime or toolchain changes. This exception does not
authorize other edits, credential use, registration or execution. Never install the unrelated
noesis package, backend, dashboard or AgentOpt into this application. Reuse existing
package/lockfile conventions; record resolved versions and artifact source.
An explicitly approved local SDK source or frozen wheel is an alternative, not a requirement.
Do not require a private Noesis checkout, invent a wheel path or create another environment.
For pip-only projects use their installed noesis CLI/interpreter, not unavailable uv commands.
Application identity comes from the dashboard-issued credential, not an invented app ID.
Use Noesis(key=..., aliases=..., declaration=..., baseline=..., configuration_revision=...).
The SDK owns its fixed control endpoint; no URL argument or extra endpoint variable is needed.
The tracer key is NOESIS_TRACER_KEY; NOESIS_RUNNER_KEY registers metadata and authorizes
approved evaluations. Never substitute one key for the other or request values in chat.
The application can keep its supported OpenAI-compatible SDK/framework; model access uses
Chat Completions, not automatically Responses, Realtime, audio/video or every native API.
A base_url override alone does not establish complete tracing or safe candidate execution. For customer-local baseline capture, explicitly declare each Chat Completions-compatible endpoint (provider: "openai_compatible", model, and base_url); endpoint metadata is disclosed for baseline identity, never probed or forwarded by Noesis, and must not include URL credentials, query, or fragment data.
Any declared client or runner limits must use positive bounded_attempts; preserve actual sync/async completion boundaries. Preserve legacy fixed_alias_counts only as historical metadata, never as a runtime assumption. Do not lower application budgets. A setup statement is not a claim that the backend enforces it. Keep observers when available, while treating their absence as incomplete evidence where required. Make no savings/quality claim without a comparable baseline.

## Preserve complete outcomes and evidence
Identify the actual async single-input completion seam and authoritative bounded JSON
input/output. Preserve nested objects, arrays, booleans, numbers and null with the
original serializer; never flatten, truncate or invent results for review.
For optimization or replay, use an installed version-3 declaration with input={type: 'json'},
responsibility labels and outcome={type: 'json', view: 'application_output'} when supported.
For standalone tracing, aliases, declarations and per-call observers are optional. The
workflow decorator must preserve one bounded JSON-native input and final output. Nested
calls under the same client join the outer invocation. Do not create another uploader or
parallel tracing process. Do not start runner polling, grant consent, or enable dashboard
capture from the attachment. Headless tracing is optional; retain only its supported
attachment launch.
Application(invoke, project=..., declaration=..., execution=...) owns the boundary when
those contracts are needed. project, if used, is synchronous and deterministic; never use
an LLM projection, reproduce business logic or substitute an HTTP acknowledgement for a
final result. Preserve the actual sync/async contract and resource lifetimes. Record
settings, available usage/pricing and provenance when observed; missing costs are unknown,
never zero. Framework callback evidence is optional enrichment, not raw provider attestation.
A complete task-only trace is valid workflow evidence, even when no model calls are
observed, but it is not optimization-ready without a compatible candidate integration.
A declared customer-direct whole-outcome capture may also have zero observed calls when
it carries the explicit outcome_only=true marker; preserve that supported evidence.
Malformed, pending, or partial observations remain invalid, and candidate checks still
require the complete call evidence their policy declares. Missing costs are unknown,
never zero.

## Verification and handoff
Use neutral synthetic fixtures and mocked model transports for focused offline tests.
Verify the actual chosen UI/API or headless call path, original-result preservation,
label propagation, lifecycle/cancellation, credential ownership and no fallback.
Source inspection, metadata registration and offline checks are not live capture proof.
Report tracing and candidate execution separately: supported / blocked / not yet verified.
A missing capability report includes selected workflow, exact source/version evidence,
why it matters, smallest proposed seam and safe stopping point; do not repair the SDK.
Record real paths, environment-loading commands, versions, before/after hashes of
approved original-source edits, checks actually run, rollback and limitations.
No repeated manual exports: each launch must use the agreed loader. For approved
uv dotenv loading, use uv run --env-file <approved path> <actual command>, or use the configured CLI loader.
Do not leave module/path placeholders in the final handoff. Specify a new terminal only
if the actual launch path needs one. For installation, give one next action with the
exact local command or noesis dashboard action as described in SKILL.md. If requested, draft redacted beta feedback
with the stage, versions, symptom and safe reproduction steps. Omit secrets, private
paths, source, customer data and raw logs; let me review it and never send it yourself.
Changed labels, baseline or execution policy require the supported revision process;
never blindly bump revisions, reset evidence or relabel historical calls.
Inspect the bundled noesis-update-integration skill at the actual installed
share/noesis_ai/skills/noesis-update-integration/SKILL.md path. With approval, copy it to
my coding agent's documented project-local skill location, or the agreed notes folder
with explicit-read instructions. Verify the copy, record source/version and give its
real path; never claim automatic activation or install globally.
