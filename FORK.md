# Fork notes

Fork of [rr4444/actual-ai][up], itself a fork of [sakowicz/actual-ai][up2].
Kept because a 26.9.0 Actual sync server cannot be used with rr4444's pinned
`@actual-app/api`.

Nothing here is offered upstream: `rr4444` was last pushed 2026-06-20, and both
changes are either that fork's own staleness or already correct upstream.

[up]: https://github.com/rr4444/actual-ai
[up2]: https://github.com/sakowicz/actual-ai

## What changed

Two commits on `v2.4.0-fork.10`, released as **`v2.4.0-fork.10-api26.9`** (the
tag built from; `master` carries only this file).

**1. `@actual-app/api` and `@actual-app/core` bumped 26.6.0 → 26.9.0.**
`package.json` said `^26.6.0`, but the Dockerfile runs `npm ci`, so the
lockfile's 26.6.0 was authoritative. Against a 26.9.0 sync server, loading the
budget fails before any classification:

```
Database is out of sync with migrations (index past available)
Error: out-of-sync-migrations
    at checkDatabaseValidity (@actual-app/api/dist/index.js)
```

The budget had six migrations the client had never heard of
(`1780099200000` … `1787013118115`) while `available` stopped at
`1778510362740_add_cleanup_groups_and_def.sql`. Migrations are one-way, so the
client must meet the server, not the reverse. `tsc` is clean and all 129 tests
pass on 26.9.0.

Diagnostic — what a built image knows must be >= the budget's highest
`appliedId`:

```bash
docker run --rm --entrypoint sh actual-ai:<tag> -c \
  'ls /opt/node_app/node_modules/@actual-app/api/dist/migrations | sort | tail -1'
```

**2. Dockerfile: build without BuildKit.**
`npm run build` failed with dozens of:

```
error TS5033: Could not write file '/opt/node_app/app/dist/...':
EACCES: permission denied, mkdir '/opt/node_app/app/dist'
```

`WORKDIR /opt/node_app/app` is created root-owned by the classic builder, and
`COPY --chown` only affects copied files, not the directory. `dist/` is not
committed, so `tsc` must create it and cannot. BuildKit chowns `WORKDIR` to the
current `USER`, which is why this reproduces only on daemons without it —
unmodified `v2.4.0-fork.10` fails identically there.

## Found but NOT changed

**The run continues after the budget fails to load.** Following the migration
error above, it still logs `Budget downloaded` and `Bank accounts synced`, then
dies on `An error occurred: {"type":"APIError","message":"No budget file is
open"}` and an `ERR_UNHANDLED_REJECTION`. Only the *first* error is real. On a
cron schedule this means a nightly run fails silently.

**`LLM_PROVIDER=ollama` is broken in this fork.** It makes
`LlmModelFactory.isFallbackMode()` return true, routing every request down a
legacy single-transaction path in `src/llm-service.ts`:

```ts
return [{ transactionId: 'fallback', type: 'existing', categoryId: response }];
```

`src/transaction/transaction-processor.ts` then looks the answer up by real
transaction id, so `'fallback'` never matches, every transaction falls into the
`if (!response)` branch and is tagged not-guessed. The batching rewrite that
gives this fork its value never reconciled the inherited fallback path with the
new matcher. Workaround: `LLM_PROVIDER=openai` pointed at Ollama's `/v1`
endpoint, with any dummy `OPENAI_API_KEY` (Ollama ignores it, the SDK will not
build a client without one).

**`includeIncome` cannot be enabled.** It is documented but never registered in
`src/config.ts`, and `isFeatureEnabled` reads the `enabled` boolean before
`defaultValue`, so it is permanently off. It does not exist upstream at all —
it is this fork's own dead flag. The same mechanism means any unlisted flag is
off, so dropping `dryRun` from `FEATURES` really does arm the classifier.

**Version reporting hides a stale image.** `appVersion` falls back to
`package.json`'s version, so the container announces `2.4.0-fork.9` regardless
of which tag was built. Pass `VERSION` as a build arg, or a stale image is
invisible in the logs.

## Upstream is worth revisiting

`sakowicz/actual-ai` (519★, actively pushed) is at 3.0.1, already ships
`@actual-app/api ^26.9.0`, and **already has batching**
(`src/transaction/batch-transaction-processor.ts`) — which was the original
reason for using rr4444's fork.

What upstream lacks is the noter-awareness flags: `amazonNoterWorkflow` /
`paypalNoterWorkflow` / `ebayNoterWorkflow`, which stop the classifier touching
Amazon/PayPal transactions before an external annotator has split and annotated
them. That is now the *only* remaining reason to stay on this fork. Porting
those to 3.0.1 would allow dropping it entirely in favour of a maintained
project.

Note also that upstream's own Dockerfile cannot be built without BuildKit, and
fails *earlier* than this fork did — `npm ci` cannot `mkdir
/opt/node_app/node_modules`, because `USER node` precedes `WORKDIR` and
upstream lacks even the `mkdir -p && chown` that rr4444 added. A small,
reproducible, genuinely upstreamable fix if anyone wants to file it.
