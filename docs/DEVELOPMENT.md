# Development

## Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Server with watch reload |
| `npm run serve` | Server, one-shot |
| `npm run --silent cli -- ...` | Discover, describe, invoke, and collect routes as pipe-safe JSON |
| `npm run smoke` | Exercise every route against live Substack |
| `npm test` | Unit tests (transport, config) — no network |
| `npm run typecheck` | `tsc --noEmit` |
| `npm run build` / `npm start` | Compile to `dist/`, then run |
| `npm run spec` | Write `openapi.json` |

See [`docs/PUBLISHING.md`](PUBLISHING.md) for the manual npm release and
skill-testing workflow.

## Configuration

All optional — see [`.env.example`](../.env.example) for the annotated list.

| Variable | Default | Purpose |
|---|---|---|
| `SUBSTACK_COOKIE` | – | Session cookie. Upgrades viewer-relative fields |
| `PORT` / `HOST` | `3000` / `127.0.0.1` | Server binding |
| `SUBSTACK_CONCURRENCY` | `1` | Max simultaneous upstream requests |
| `SUBSTACK_MIN_DELAY_MS` | `250` | Minimum gap between request starts |
| `SUBSTACK_TIMEOUT_MS` | `15000` | Per-request timeout |
| `SUBSTACK_RETRIES` | `4` | Retries after the first attempt on 429/5xx/network |
| `SUBSTACK_RETRY_BASE_DELAY_MS` | `1000` | Initial exponential-backoff delay |
| `SUBSTACK_RETRY_MAX_DELAY_MS` | `60000` | Maximum wait for one retry |
| `SUBSTACK_VALIDATE` | `lenient` | `lenient` \| `strict` \| `off` |
| `SUBSTACK_DEBUG` | `0` | Log every upstream request |

### On `SUBSTACK_VALIDATE`

Default is **`lenient`**: responses are validated against Zod schemas, mismatches
are logged once to stderr, and the data is returned regardless. This is
deliberate. The upstream is undocumented and changes without notice — breaking a
running script because Substack added a field would be the wrong trade.

Use `strict` in CI to catch drift early. Every upstream schema is a
`z.looseObject`, so undocumented fields survive rather than being stripped.

## Project layout

```
src/
  client/
    http.ts            transport: concurrency, retries, HTML-404 detection, cookies
    config.ts          config resolution, cookie normalisation
    errors.ts          typed error hierarchy
    client.ts          composed client
    resources/         profiles, notes, publications, discovery
  schemas/             Zod schemas -> types + OpenAPI
  server/
    app.ts             Fastify + Swagger UI + error mapping
    openapi.ts         Zod -> OpenAPI, example rendering
    routes/            one module per resource
docs/UPSTREAM.md       verified endpoint reference + dead ends
examples/              runnable per-resource demos
scripts/smoke.ts       live route sweep
tests/                 transport + config unit tests
```

## Testing

```bash
npm test          # fast, offline, injected fetch
npm run smoke     # live, hits real Substack
```

Unit tests cover the parts most likely to break something quietly: cookie
precedence (including `null` meaning force-anonymous), HTML-404 translation,
retry ceilings, `Retry-After`, shared 429 cooldowns, timeout classification, all
three validation modes, and the concurrency gate.

`npm run smoke` is the one that catches upstream drift, since schema mismatches
and removed endpoints only show up against real data. It reports `WARN` for
suspicious-but-successful responses so silent degradation cannot pass as green.

## Docs site

[`site/`](../site/) is a two-file static reference — a landing page and a
[Scalar](https://scalar.com) rendering of the OpenAPI document. On every push to
`main`, [`.github/workflows/pages.yml`](../.github/workflows/pages.yml) typechecks,
tests, regenerates `openapi.json`, and deploys to GitHub Pages. Nothing generated
is committed.
