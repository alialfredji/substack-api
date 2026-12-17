# Examples

## Examples

Each file is runnable and prints compact output:

```bash
npx tsx examples/profiles.ts        # lookup, search, id->handle, overlap scoring
npx tsx examples/notes.ts           # feeds, likes, restacks, replies, "liked but not subscribed"
npx tsx examples/publications.ts    # archive -> post engagement -> harvest commenters
npx tsx examples/discovery.ts       # categories -> leaderboard
```

For copy/paste CLI and typed-client verification of every engagement endpoint,
see [`docs/ENGAGEMENT-ENDPOINTS.md`](ENGAGEMENT-ENDPOINTS.md).

## A worked targeting pipeline

For a known profile, the relationship endpoint exposes its subscribers,
followers, and up to 200 profiles it follows. For broader discovery beyond those
fixed lists, every public profile also carries `subscriptions[]`. Gather
candidates from public engagement surfaces, then score each by subscription
overlap with your own reading.

```ts
const substack = createSubstackClient({ cookie: process.env.SUBSTACK_COOKIE });

// 1. Search several adjacent topics. One ranked query may exhaust before 100.
const candidates = new Map<number, { id: number; handle: string }>();
for (const query of ['ai engineer', 'software architecture', 'developer tools']) {
  const matches = await substack.profiles.searchAll({
    query,
    limit: 100,
    maxPages: 10,
  });
  for (const profile of matches) {
    if (profile.handle) candidates.set(profile.id, { id: profile.id, handle: profile.handle });
  }
}

// 2. Score the deduped candidates by how much their reading overlaps yours.
const ranked = [];
for (const { handle } of candidates.values()) {
  const { overlapCount, score } = await substack.profiles.subscriptionOverlap('alialfredji', handle);
  if (overlapCount > 0) ranked.push({ handle, overlapCount, score });
}
ranked.sort((a, b) => b.score - a.score);

// 3. Separately: people who already engaged with you but never subscribed.
const warm = await substack.notes.unsubscribedReactors(YOUR_NOTE_ID);
```

Search is keyword-ranked, not a complete directory. Multiple queries and
cross-query deduplication improve coverage, but cannot guarantee 100 exact
matches. The warm list is often the highest-yield one because those people have
already shown intent.

Then act on the list **as a human**, in a browser. That split is the whole point.
