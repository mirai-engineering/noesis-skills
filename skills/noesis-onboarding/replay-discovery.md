# Early replay discovery

## Decide replay state BEFORE collecting examples
Does captured JSON contain all model-facing inputs, or only IDs pointing to mutable
profiles, documents, threads, files or external responses? Explain that distinction.
Offer minimal private source snapshots or stable version references when necessary,
with separate approval for data access/copying and documented consent/retention.
Tie preserved state to the exact captured input; verify it matches the state actually
used by the completed workflow. Never silently overwrite it or fetch newer data as
if it were the original baseline. Do not snapshot sessions, JWTs or provider secrets.
For existing conversations, attachments and URL-dependent inputs, prove what can be
reconstructed; otherwise narrow the scope or mark the example non-replayable.
For an optimization baseline, verify comparable state before recording. If preservation
is deferred, clearly warn that fresh captures may be needed; a decorator does not snapshot a database.

Inspect read-only before proposing tracing edits or collecting examples. Find the actual
workflow and completion seam, model access and injection points, runtime dependencies,
state and side effects. Look for existing test auth/identities, owned test storage,
fixtures, and isolation seams. Do not create or use them. Distinguish self-contained
inputs from mutable references, and disclose anything likely to prevent equivalent,
fresh, side-effect-safe replay. Include the result in the integration README. If replay is unsafe or unclear, mark it
blocked or unverified before recording and explain what a tracer smoke check would and
would not prove.
