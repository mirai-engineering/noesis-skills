# Connect to Noesis inference

Read the [integration contract](integration-contract.md) before making any changes.
This is a separate, optional setup; do not follow the tracing-to-optimization stages
just to use ordinary serving. Confirm the repository and selected workflow read-only.
Do not import or start the application. If several workflows are plausible, wait for my
selection before proposing labels. Check existing integration and private loader choices.

First explain: this changes the selected workflow's model access to the Noesis
endpoint and labels while preserving its workflow. It does not deploy anything.
If I already have a Noesis connection, reuse it rather than replacing labels or keys.
For an existing provider-based workflow, use baseline=None when connecting without a direct observation, and OFFER to record its current-provider baseline
first using the dashboard’s installation prompt; let me decide. If I switch
first, later traces establish a Noesis-based baseline, not a measurement of my old setup.
An empty project should start with the public agent example, not an invented workflow.

## Confirm labels and minimally change model access
Inspect every model call in the selected workflow. Explain responsibility-based labels
(not model names, call ordinals or output fields). Reuse existing labels or propose
names/purposes and WAIT for confirmation. Offer wider adoption only if I want it.
Reuse already approved assignments. If they are not yet applied, ask me to confirm labels,
explicitly assign models and Apply in the dashboard; never choose random models, apply
assignments for me or call an operator provider.
Confirm the selected models support this workflow's tools, schema, streaming and inputs.
Use the application's supported OpenAI-compatible Chat Completions client/framework.
Change only approved base URL, credential reference and model-to-label configuration:
base URL https://api.noesisapp.io/v1,
this application’s private NOESIS_TRACER_KEY (not NOESIS_RUNNER_KEY), and labels instead of concrete provider model identifiers.
Keep native SDK/framework differences explicit. A native client is not made compatible
by changing a URL: propose the smallest approved compatible client seam or stop. Native
Anthropic/Gemini protocol clients are not supplied as candidate drop-ins; use an existing
shared interface or obtain approval for an exact app adaptation. Do not add a translation
gateway or framework adapter. Preserve prompts, tools, parsing, timeouts/retries and
ordinary behavior otherwise.
Place the serving connection change at an existing application-owned client/configuration seam outside noesis_integration/.
The noesis_integration/ directory is for runner wiring/preparation, not copied application logic.
Put all diffs in the approved integration README and link to the exact source diffs for approval BEFORE editing; ordinary production deployment is not part
of this task. Any saved original-provider baseline remains historical and unchanged. Customer-direct evidence still describes the original providers, not Noesis serving.
If the app already has tracing, inspect it and propose any needed SDK or integration update for my approval, preserving the existing application endpoint and stream events.
Apply the serving change only with explicit approval. Update instrumentation and model
attribution where continuity requires it; do not replay a baseline by rewriting its old
frontier model. Do not start the app, send live requests or deploy. Verify offline with synthetic credentials that labels reach the intended Noesis endpoint unchanged,
with correct isolated auth and no frontier redirect. A serving change with stale tracing
is incomplete when tracing or continuity was requested, but serving alone does not force
tracing. The optional noesis.openai_models helper is available only for raw sync/async
OpenAI Chat Completions candidate bindings; it does not switch production or magically
update tracing.
Do not reset an existing direct baseline or re-register it as Noesis-native to force
adoption. Its customer_direct descriptor, credential_owner=customer_local, fallback=false
and actual per-label routes/settings remain authoritative. If its registration cannot transition while preserving evidence, explain
the blocker and supported revision/fresh-capture options before changing anything.

## Tracing is a separate choice
Connect does not attach tracing, enable capture or change the original-provider baseline. If chosen separately, attach normal application execution with `noesis.trace(application)`.
