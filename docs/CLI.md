# CLI and agent skill

## Agent-friendly CLI

The CLI exposes every documented route as JSON without starting a listener. It
uses Fastify's in-process injection, so route validation, error mapping, cookies,
and response schemas behave exactly like the REST gateway.

```bash
# installed package
substack-api routes profiles
substack-api describe '/profiles/{handle}'
substack-api call '/profiles/alialfredji'
substack-api call '/profiles/search?query=ai%20engineer&page=0' --pretty
substack-api collect '/profiles/search?query=ai%20engineer' \
  --limit 100 \
  --max-pages 10

# local checkout; --silent keeps stdout as JSON for jq and other pipes
npm run --silent cli -- routes profiles
```

`call` returns one REST page. `collect` recognizes the route's page, cursor, or
offset strategy and returns a consistent bounded envelope:

```json
{
  "items": ["..."],
  "count": 100,
  "pagesFetched": 5,
  "exhausted": false,
  "continuation": {
    "parameter": "page",
    "value": 5
  }
}
```

`exhausted` means the upstream collection ended. When `limit` or `maxPages`
stops the walk first, `continuation` contains `{ parameter, value }` for the
page, cursor, or offset needed to resume. `collect` rejects routes in the
unpaginated group. Always supply a finite bound; collection does not turn
keyword-ranked search into a complete global directory.

Collection is paced by default: one upstream request at a time, with at least
250 ms between request starts. HTTP 429, transient 5xx, and network errors are
retried up to four times with exponential backoff. A `Retry-After` header pauses
the whole client queue, not only the request that received it. After the retry
ceiling, collection stops with a typed error rather than looping indefinitely.

After building or installing the package, use the `substack-api` binary directly.
Set `SUBSTACK_COOKIE` for viewer-relative fields, or pass `--anonymous` to force
one call to ignore it.

## Install the agent skill

The repository also contains a Codex-compatible skill that invokes the published
CLI and explains how to interpret its results:

```bash
npx skills add alialfredji/substack-api --skill substack-api --agent codex -g -y
```

Restart Codex, then invoke `$substack-api` or ask it to query Substack profiles,
notes, publications, comments, or discovery data.

To test from a local checkout before the npm package is published:

```bash
npx skills add . --skill substack-api --agent codex -y --copy
export SUBSTACK_API_DIR=/absolute/path/to/substack-api
```

Start or restart Codex from that shell so the installed skill can use the local
checkout.
