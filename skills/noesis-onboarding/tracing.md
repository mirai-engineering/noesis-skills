# Baseline tracing

Baseline tracing preserves original model choices, URLs, local provider keys and billing.
It does not migrate inference or start the noesis runner.

## Attach capture before recording

For optimization, use the same installed `Application` contract as the candidate path:
complete JSON input and outcome, stable labels, declaration and execution policy. Attach
at the task the normal UI/API actually calls. Use
`noesis.trace(application)` with the existing async completion seam (or the verified
attachment launch), not the bare standalone decorator, which does not preserve the Application execution policy. Construct the capture client with the tracer key, matching declaration,
baseline and configuration revision; register the same metadata and execution policy with
the runner key first. Do not alter whether ordinary calls use their original providers.

If the installed path cannot produce a compatible baseline, a separately chosen
standalone trace can still preserve the complete outcome. Use `@noesis.trace` at the
normal async seam; do not require labels, provider changes, registration or an evaluation
runner for a task-only smoke check. Do not mix standalone and declared examples in one
recording. Missing or inactive capture must not change the result of the original application.

Use the approved integration README for launch, verification, rollback and all diffs.
For a live workflow, prefer an existing dev/staging path and owned test resources; a
test user alone does not isolate writes or notifications. For replay, bind the case to
the state actually used, not merely an ID. Verify the exact complete bounded JSON-native
input and final output, including structured tool/action results. Do not invent evidence.

## Optional model-call observers
When the contract requires observations or call enrichment is approved, confirm stable local labels for model
responsibilities; do not send those labels to the original provider or change the model
names it receives. Existing labels and captured provider identity must retain their meaning. Preserve the
customer_direct descriptor, credential_owner=customer_local, fallback=false and actual
per-label routes/settings for declared capture.
Inspect the actual provider, API path, transport, and installed SDK version before choosing
a documented observer. A dependency name or an OpenAI-shaped response is not enough.
For dedicated compatible HTTPX clients use instrument_http_client(client, baseline=baseline).
This adapter expects a declared label locally and substitutes the pinned original model
before sending the request. Do not add it blindly to a client that receives concrete
model names. If no compatible observer preserves defaults, use verified whole-outcome
capture where supported, or explain the evidence gap before recording.
For OpenRouter Chat Completions, declare `provider: openai_compatible` and the actual
`base_url: https://openrouter.ai/api/v1`. Verify the installed SDK and backend accept
any existing `provider` routing object and `usage: {"include": true}` option on that exact
route. Do not add options, change routing, or make extra requests to obtain usage or cost.
Verify offline whether the existing path (including streamed responses) exposes token
usage and OpenRouter's `usage.cost`. If evidence is missing or cannot be verified, tell
the user before any paid recording: without a reported charge or usable tokens, baseline
cost may remain unknown. Do not ask for rates during setup; Results can show a labeled
proxy estimate from recorded tokens or accept display-only fallback rates.
For supported native HTTPX paths, verify instrument_native_http_client(client,
baseline=baseline, alias=<declared label>) in the INSTALLED SDK. Anthropic Messages,
Google Gemini generateContent and xAI Responses support is transport/version-specific;
HTTPX support does not cover gRPC, Vertex AI, requests/aiohttp or every native wrapper.
Never silently switch transports or route original-provider calls through Noesis.
For existing LangChain applications verify installed langchain-core >=1.0,<2 support
and the bundled callback API; reuse current dependencies, don't silently add/upgrade them.
Append noesis.langchain_callback(label=<declared label>) to existing callbacks, or use
explicit noesis:label tags / metadata_key and labels_by_metadata. Verify propagation offline
through the original workflow, not just the dependency list. Use protocol=langchain_callback
only when the registered baseline route supports it. For an openai_compatible ChatOpenAI
route, use the dedicated HTTPX instrumentation above rather than registering the callback protocol.
Do not mix callback and HTTPX recording in one invocation. Missing terminal callbacks
or ambiguous labels invalidate evidence. The callback observes; it does not route candidates.
The complete Application outcome boundary is required even when callbacks are present.
Historical examples can be reused only when their execution-policy bindings remain compatible; never promise automatic reuse. Noesis receives consented evidence, not provider keys. Keep framework/provider settings
and baseline pricing limitations explicit; no extra inference to repair tracing.
## Check the evidence before recording

Verify the installed attachment uses the registered declaration and revision, customer-direct
baseline and matching execution policy at enrollment. Receipt readiness does not check the
actual task attachment, observers, capture consent or equivalent state. Verify offline that
any required observations are complete and correctly labeled. If supported by the actual
SDK/backend and allowed by the declared whole-outcome contract, `outcome_only=true` is
valid with zero observed calls, not proof of call coverage, measured cost or safe replay.
Do not suppress malformed observations or use outcome-only to bypass required evidence.

If only declared capture is supported, registration is solely for registration: this is
NOT a ready evaluation runner; future evaluation execution blocked is an incomplete state.
Require accepted=true, ready_for_capture=true and matching metadata before declared capture.
If blocked, report incomplete installation. Do not poll as a readiness test. This is NOT
completed optimization integration.

## Capture through the noesis dashboard

Hand off with one **Start recording** action in the noesis dashboard and the exact
discovered action in the user's app. Include the actual normal launch command with the
agreed private loader only if needed, and material test restrictions. Capture requires
explicit consent. Once recording is approved and active, use the app through one complete
representative execution on the agreed path; let it finish, stop and confirm the saved trace. Check its revision, policy,
labels, complete result and preserved input state before asking to reuse it. Review and
confirm or correct the selected references, save the baseline, and save Evaluation settings
for that dataset version. Continue in the same conversation. Do not require test auth,
storage or other replay resources for standalone tracing unless its own execution needs them.
