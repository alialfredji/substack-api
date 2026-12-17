# Read-only design and upstream gotchas

## Why read-only

Reads here are anonymous, IP-scoped, and carry no account attribution.

Writes are a different risk class entirely. Automating subscribe / follow / like /
comment means sending your session cookie at machine speed to paths that
Substack's own `robots.txt` disallows (`/action/`, `/subscribe`,
`/p/*/comment/*`), and it lands directly on the Terms of Use clause written for
exactly that — "any processes that run or are activated while you are not logged
into Substack" — with enforcement that is explicitly discretionary and
unappealable.

Note also that the ToS prohibits crawling outright, with no public-data
carve-out. This tool does not make that clause disappear; it just keeps the
account-linked half of the risk off the table.

So: **automate the targeting, perform the engagement yourself.** Full reasoning
and the quoted clauses are in [`docs/UPSTREAM.md §6`](UPSTREAM.md).

## Upstream gotchas worth knowing before you trust a result

Details and evidence for each in [`docs/UPSTREAM.md`](UPSTREAM.md).

- **`publication/search` degrades silently.** It returns `200` with
  `{"results": []}` under light load, then recovers in seconds. A nonsense query
  returns 8 fuzzy matches, so **empty means throttled, not "no matches"**. Retry
  rather than believing it.
- **Search and leaderboard `limit` values do not control page size.** Page sizes
  are fixed upstream: 20 (`profile/search`), ~18–19
  (`publication/search`), and 25 (leaderboards). Publication archives do honor
  `limit` and page with `offset`.
- **`publication/search` pages overlap** — dedupe by id.
- **Feed and reply pagination use opaque cursors.** Pass `nextCursor` back unchanged and
  stop if it is absent or repeats.
- **One category id is a string** (`"podcast"`), and it is a valid leaderboard id.
- **Comment threads are gated** for some publications even though counts are
  public. An empty thread is not proof of no comments.
- **Relationship lists are unpaginated.** The following list is capped at 200;
  `page`, `offset`, and `limit` all return the same first batch.
- **Aggregate reaction/restack counts can exceed the number of exposed people.**
  Keep both counts; identity lists are a lower bound.
