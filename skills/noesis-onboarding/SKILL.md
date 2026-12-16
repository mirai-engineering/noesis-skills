---
name: noesis-onboarding
version: 1
description: Prepare one existing workflow for a model comparison before recording its baseline.
---

# Noesis onboarding v1

Set up one existing workflow to compare model combinations without changing its original
providers. Aim for one reviewed capture when both capture and candidate execution are
supported. Ordinary serving is separate: use [serving guidance](serving.md) only when
explicitly requested.

Read the [integration contract](integration-contract.md) first. Read only the relevant
references below, relative to this versioned skill. If required Markdown is unavailable
or returns HTML, ask for the exact file; do not guess. Fetching docs does not authorize
writing or installing a skill locally.

## 1. Inspect the project and confirm one workflow (blocking message 1)

Start by locating the user's app and inspecting non-secret source, tests, manifests and
lockfiles. Do not import or start the app or scaffold one in an empty checkout. Discover
the actual runtime, package manager, launch method, available tools, provider settings,
loader and test resources. Do not assume a particular tool, database, provider or `.env`
file. If the copied prompt authorizes it, reuse a compatible installed SDK or install
only the supported Noesis SDK through that package manager. Verify the actual installed
version and APIs. Ask before unrelated dependency, runtime or toolchain changes. Do not
load credentials or start the app to check the package.

Find the real entrypoint, input, completion and dependency seams, and side effects. Read
[early replay discovery](replay-discovery.md) before tracing edits; read only references
that fit the app and use examples only when they help. For Node.js, select the supported
raw Chat Completions or Vercel AI SDK path at the actual dependency interface and read the
[TypeScript reference](typescript.md). For raw Chat Completions, use its complete,
copyable JavaScript registration descriptor example. If an integration exists, recommend
reuse, repair, or stopping; never silently duplicate or replace it.

Give short, genuine workflow choices named as tasks the user recognizes, each with the
output they would compare. Recommend one; if only one fits, ask to confirm that workflow
and output. Do not invent options or substitute a receipt for the desired artifact. Wait
for confirmation of both before proposing labels or edits, unless already confirmed.
Resolve what the repository can answer instead of asking the user to classify the app.

## 2. Confirm the changes and connect the app (blocking message 2)

Read [tracing](tracing.md) and the relevant [runner preparation](runner.md) before
proposing edits. Use stable `workflow/role` labels, not bare names or model IDs. Validate
the declaration offline against the installed SDK. For customer-direct baseline registration,
explicitly set `baseline.version: 1`. This is the descriptor schema version, independent
of `configuration_revision: 1` for a new integration; it stays `1` when the configuration
revision changes. Draft only the non-secret proposal in
`noesis_integration/README.md` or the existing integration README, as authorized by
Prompt I. Keep proposed diffs there, not in chat.

Name the exact changes and link to the README approval section, including the exact
original-source diff if any. In one direct confirmation, ask to apply those named
capture and eval-only runner changes, run the specified offline checks, and use the
runner key with the named local launch method for metadata registration only. Give the
actual command, working directory and configuration/loader without exposing secrets.
The single confirmation must name each authorization; it does not cover recording,
Optimize execution, polling, or serving. Wait for it before applying changes, running
the proposed checks or loading credentials. If a diff or scope changes, get fresh
approval for the change. Do not pitch the approval process or repeat safeguards that
do not affect the user's decision.

After confirmation, implement the agreed changes and run the approved offline checks
with synthetic inputs and mocked inference. Verify ordinary behavior and the same
workflow with scoped candidate models, complete outcomes, equivalent inputs, fresh
state and no fallback. Then use the approved register-only path and follow the credential
presence and receipt checks in the runner reference. Proceed without asking again when
the approved configuration works. Do not poll, start recording, execute Optimize, or
change serving during setup.

## 3. Hand off recording (blocking message 3 only if needed)

Confirm the approved app path preserves original clients and customer-owned credentials,
uses the matching registered revision, labels and execution policy, and yields its
required evidence. Verify any needed state is pinned or reproducible. Require an accepted
capture-readiness receipt. `accepted=true` and `ready_for_capture=true` confirm metadata,
not live capture or replay. Call the first capture optimization-ready only if offline
checks verified the candidate path for the same workflow, policy and equivalent inputs.
If blocked, give one next action. If only capture is supported, say why before offering
recording; never present it as a completed optimization integration or retrofit evidence.

In user-facing replies, say “your app.” End every installation reply with what is done →
what is next → one direct question or action. On success, name the workflow and agreed
output, then give one **Start recording**
call to action in the noesis dashboard, paired with the exact discovered action in the
user's app (including any actual directory, loader and launch command if needed). Do not
add an optional smoke check or a second approval request. Mention only material caveats,
including any evidence gap that affects the baseline or cost comparison. Keep redacted
checks and rollback details in the README.

Recording remains a separate user action with dashboard consent. Do not act on the user's
behalf without separate approval for credential use, execution, paid inference and upload
of consented evidence. Confirm the saved trace arrived before review. If the user chose
tracing only, stop after the agreed capture and review handoff; do not install or start a
runner by implication.

## 4. Review and compare in this conversation

No second dashboard prompt. In **Traces**, select the saved trace and choose
**Create baseline**. Review selected executions, explicitly confirm or correct reference
outputs, select **Save baseline**, then **Save evaluation settings** for that baseline.

In the hosted noesis dashboard, connect the noesis runner before **Preview optimization**.
Get explicit permission to start it with the agreed private loader: polling may claim
previously approved work. Wait until the noesis dashboard shows the runner connected,
then select **Preview optimization**. Preview starts no inference and does not approve a
new experiment. Review the exact scope and budget, then require explicit approval for
the new experiment before **Approve and run**.
Use scoped candidate clients; never fall back to the original provider. Review the outcome
in **Results**. Offer serving separately; neither setup nor optimization opts me into
production traffic.

Batch blocking questions into at most the three setup messages above on the normal
path when permissions are available. Keep chat concise, with enough context to understand
readiness, decisions and next actions. Do not fold separate authorizations into
a blanket approval or trade them for the message budget. Extra approval is required for
new blockers, changed diffs, resource provisioning, private data access/copying and live
operations that were not approved. Keep exact commands, evidence and rollback in the README.

## Redacted preflight and final handoff

Keep this report in the integration README, not in chat. Show status for each item; mark unknown, blocked, unverified or not applicable with a
reason instead of filling gaps with assumptions. Refresh the report after offline checks.

- Selected checkout and workflow; actual UI/API or headless entrypoint, completion seam,
  bounded input and final outcome shapes; existing integration/revision and SDK artifact/version.
- Exact proposed files/dependencies, linked approval section with diffs, preserved default
  behavior, verification and rollback.
- Original provider/model configuration and baseline evidence status; optional labels and
  observers; candidate compatibility at the actual framework/workflow seam, policy/limits,
  claims and no fallback. Distinguish existing evidence from what needs a fresh capture.
- Replay input completeness, mutable references, snapshot/version plan and consent needs;
  equivalent data and fresh state, auth/ownership, storage, tools, writes, notifications,
  external calls, accounting and cleanup. Identify test resources, missing isolation,
  approval needs and residual risks; no resource operation is implied. For each affected
  external service, give the redacted test/production classification, access scope, what
  it reads or changes, and how it will be verified without production access.
- Credential owners, environment variable names only, private loader, billing owners,
  expected calls and costs (unknown is not zero), and where inference/data would go.
  State what would be captured, kept locally, or uploaded only with explicit consent;
  separate recording, approved candidate execution and ordinary serving.
- Separate statuses for tracing, offline tests, resource checks, metadata registration,
  live capture and candidate replay; include checks actually run, blockers, and what remains.
- Ordered next actions with the actual local launch commands (a new terminal only if needed) and
  noesis dashboard actions; list each outstanding authorization. Separate normal launch
  from runner polling, which may consume previously approved jobs.

Omit secrets, credential values, customer data, raw traces/logs, private endpoints and
absolute private paths from the redacted report. Use safe repo-relative identifiers and
non-sensitive configuration facts; keep actual local paths/commands in the approved
private handoff and never include secret values. Do not send feedback or upload the report.
