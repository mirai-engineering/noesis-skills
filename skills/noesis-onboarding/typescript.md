# TypeScript runtime reference

Use this reference with the shared installation skill and integration contract. It does not grant additional approval or replace any readiness check.

## Verify, then install

- Confirm the selected workflow runs on Node.js 22+ and has either an existing raw OpenAI-compatible JSON Chat Completions fetch seam or a supported Vercel AI SDK 7 / Language Model V4 seam. Choose the matching path from the inspected workflow. Do not change frameworks, provider clients, or runtime to force a match.
- Use the official `@mirai-engineering/noesis@0.1.4` npm release for hosted Optimize, or a newer release verified against the same hosted contract. Upgrade older installs using the existing package manager (for example, `npm install @mirai-engineering/noesis@0.1.4`), verify the resolved version, and restart any running noesis runner after the upgrade. Version `0.1.3` targets the retired candidate route and is not compatible with hosted Optimize. Check the exact installed artifact offline before registration: the SDK runner must send candidate requests to `POST https://api.noesisapp.io/v1/chat/completions`. If no compatible published artifact is verified, report the blocker before recording; do not patch the installed SDK or handcraft a replacement runner, claim transport, or adapter protocol. An explicitly approved local tarball is for preview testing only, not evidence of public availability.
- Reuse the existing package manager and lockfile. Verify the installed package's README, exports, declarations, and optional peers; install only the compatible dependencies required for this attachment. Do not install the Python SDK, backend, dashboard, or AgentOpt for a Node-only workflow.

## Native provider tracing (Trace only)

If the installed SDK exports `createNativeTrace`, see its README for the tested Anthropic Messages client hook. Keep the original client, credentials and normal app launch. Native tracing does not establish candidate replay compatibility.

For the official Gemini Developer API client, use the native hook only if the app already supplies a custom `fetch` and the traced calls do not override it. Wrap that same function. Do not add a custom `fetch` to a default Gemini client just for Noesis: it changes the client's timeout behavior even with recording off. Keep the default transport and explain that Noesis cannot observe those native model calls.

If the app already uses the supported Vercel AI SDK path, its middleware can observe model identity, latency, finish reason and reported usage, but not model prompts or responses. Do not switch frameworks or providers to gain tracing coverage.

## Prepare one optimization-ready attachment

- In the approved `noesis_integration/` folder, use a shared V3 JSON declaration with canonical labels and raw application outcome, and the same V2 bounded-attempt policy for capture and candidate replay. Agree on labels and prepare both paths before the first optimization-ready capture. Do not invent a separate label-free step.
- For the Vercel path, use the original Vercel model and customer-local provider credentials. Attach `baselineMiddleware` from `@mirai-engineering/noesis/vercel` via `wrapLanguageModel`; wrap the completed workflow invocation with `traceBaseline`, passing the tracer key and matching declaration and execution policy. Capture begins only with active dashboard consent. Preserve the original outcome, and consume relevant streams before completion. Verify that the installed helper records the agreed output artifact at the approved completion seam; stop if it can only record a different return value.
- For Vercel candidate execution, invoke the same original workflow with `candidateModel(scope, label)` for approved model dependencies. Pass the scope's abort signal, disable model retries, and never include baseline provider credentials in the evaluation environment. Do not claim support for context-bearing replay or unsupported adapters.
- For either path, match the V3 declaration, configuration revision and V2 execution policy across Trace, registration and the claimed job. Set `candidate_execution: { version: 1, protocol: 'openai_chat_completions' }` for this candidate path. Choose approved bounds that fit the inspected workflow, including retries: `coverage: { kind: 'bounded_attempts', max_attempts }`, `max_wall_seconds` and `max_output_tokens`. Check the installed capture helper's evidence limits as well; the current raw and Vercel observers cannot record more than 100 calls per invocation. Each candidate request must send an explicit positive integer `max_tokens` no higher than the policy's `max_output_tokens` (use `maxOutputTokens` at the supported Vercel call seam and verify the emitted request). Do not silently clamp settings or increase limits to pass verification. If the workflow does not fit, report the mismatch before registration or recording.
- For either path, export the attachment's `registration` and `invoke` as its ESM default export. After the combined setup confirmation and offline checks, use the exact approved launch for `noesis register <attachment.mjs>` with `NOESIS_RUNNER_KEY`. Follow the [runner reference](runner.md) for checking credential presence in that process, not another shell. Verify capture readiness and matching registration; this does not start polling. Hand off with **Start recording** and the discovered action in the user’s app. Only start `noesis run <attachment.mjs>` with separate approval in the evaluation environment. Keep serving unchanged until an explicit, independently approved action.

## Raw Chat Completions (no Vercel dependency)

Copy this registration descriptor into the ESM attachment and adapt the neutral example
label, model, API base URL and policy bounds to the approved workflow. Use the original
provider API base URL (including its path prefix, not `/chat/completions`), with no
credentials, query, fragment or `protocol` override. Define one route for every declared
label. `baseline.version: 1` is required and stays `1` even when `configuration_revision`
changes. `configuration_revision: 1` below is for a new integration.

```js
const registration = {
  "configuration_revision": 1,
  "declaration": {
    "version": 3,
    "input": { "type": "json" },
    "labels": ["summary/main"],
    "outcome": { "type": "json", "view": "application_output" }
  },
  "baseline": {
    "version": 1,
    "execution": "customer_direct",
    "credential_owner": "customer_local",
    "fallback": false,
    "routes": {
      "summary/main": {
        "provider": "openai_compatible",
        "model": "example-model",
        "base_url": "https://provider.example/v1"
      }
    }
  },
  "execution": {
    "version": 2,
    "coverage": { "kind": "bounded_attempts", "max_attempts": 2 },
    "max_wall_seconds": 30,
    "max_output_tokens": 256,
    "candidate_execution": { "version": 1, "protocol": "openai_chat_completions" }
  }
};
```

Use this as `registration` in `export default { registration, invoke }`, where `invoke`
replays the approved workflow. Pass `registration.declaration`, `registration.execution`
and `configurationRevision: registration.configuration_revision` in the Trace options.
The descriptor is metadata only; it does not contain credentials or wire up either path.

- Import `traceRawChatCompletions` and `candidateChatCompletions` from `@mirai-engineering/noesis`. In the consented Trace wrapper, pass `(input, observeFetch) => ...` and inject `observeFetch(label, originalFetch)` at the existing configured fetch seam. The observer supports a POST to the enrolled `/chat/completions` endpoint with a string JSON body and a non-streaming JSON response. It does not change the original URL, request, response, model or credentials. If the workflow result is not the agreed artifact, use the fourth argument, a read-only output selector, to capture the artifact at the approved completion seam while returning the original result unchanged.
- For Optimize, inject `candidateChatCompletions(scope, label)` in place of the original model dependency. It accepts a Chat Completions body with bounded `max_tokens` and an optional abort signal, and returns a fetch `Response`. It uses the label and the existing Noesis claim transport only. Use an isolated side-effect sink where needed and return the same artifact. Do not give this path provider credentials, provider-specific options unsupported by Noesis, or a fallback client.
- For either path, mock the SDK runner's control and inference requests with synthetic claims and credentials; do not poll the hosted runner as a test. Through the same original workflow, verify unchanged baseline requests/results, the same input and agreed output artifact, and terminal attempt evidence for candidate requests. Assert the exact candidate URL, declared label, scoped runner authorization and policy cap. Assert no candidate inference on contract mismatch or an over-cap request and no upstream credentials or fallback. After separately approved live capture, check the noesis dashboard for the capture receipt; the original application can still succeed when evidence is rejected. A different input requires a new recording, not a reference edit.
- This path is limited to bounded, non-streaming JSON exchanges through the observed fetch; internal retries below that seam, unsupported fields, and context-bearing replay are not verified. Only provider-reported usage is captured; missing usage is not estimated. Baseline cost is unknown unless the backend can validate provider-reported cost (currently the enrolled OpenRouter endpoint); no pricing is inferred from model IDs.
