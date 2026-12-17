# Client API

## Client API

Every method takes an optional trailing `opts?: CallOptions`
(`{ cookie?: string | null; signal?: AbortSignal }`). Methods that walk pages take
`PaginateOptions` (`{ limit?, maxPages? }`) and are bounded by default.

Pagination is route-specific because the upstream API has no common convention:

| Strategy | Collections | Continuation |
|---|---|---|
| Page | Profile search, publication search, category leaderboards | Increment `page`; stop when `more` is false |
| Cursor | Profile Notes, suggested Notes, note replies, post replies | Pass the returned `nextCursor` |
| Offset | Publication archives | Increase `offset` by the number of posts returned |
| Unpaginated | Note/post reactors and restackers, legacy comments, recommendations, categories | No working upstream continuation mechanism is known |

Use the `*All` / `collect*` helpers below for bounded multi-page work. A `limit`
caps collected items; `maxPages` caps upstream requests. Neither changes
Substack's fixed or variable upstream page size.

### `substack.profiles`

| Method | Notes |
|---|---|
| `getByHandle(handle)` | Full profile, including public `subscriptions[]` |
| `getByUserId(userId)` | Two requests: resolves the handle first, then fetches. Cached |
| `resolveHandle(userId)` | Numeric id → handle, via a `301`. The bridge from a note reactor to a profile |
| `search({ query, page })` | Returns full profile objects, `subscriptions[]` included |
| `searchAll({ query, limit, maxPages })` | Bounded page walk, deduped by profile id. Page size is fixed at 20 upstream |
| `getSubscriptions(handle)` | Just the subscription list |
| `getSubscriberLists(handleOrId, lists)` | Grouped subscribers/followers/following; numeric id is one request, handle is two |
| `getSubscribers(handleOrId)` | Flat, deduped public subscriber list |
| `getFollowers(handleOrId)` | Flat, deduped public follower list |
| `getFollowing(handleOrId)` | Flat, deduped list of followed profiles; capped at 200 upstream |
| `subscriptionOverlap(a, b)` | Shared publications + count + Jaccard score |

### `substack.notes`

| Method | Notes |
|---|---|
| `reactors(noteId)` | Who liked a note. Carries `is_subscribed` / `is_following` |
| `restackers(noteId)` | Who restacked a note |
| `replies(noteId, { publicationId, cursor })` | One cursor-paginated page of reply branches |
| `collectReplies(noteId, { publicationId, limit, maxPages })` | Bounded reply cursor walk, deduped by top-level comment id |
| `unsubscribedReactors(noteId)` | Liked but not subscribed. **Requires a cookie** |
| `listByProfile(userId, { cursor, types })` | One person's notes |
| `listSuggested({ cursor, types })` | The suggested feed |
| `get(noteId)` | A single note |
| `collectProfileNotes(userId, { limit, maxPages, types })` | Bounded cursor walk over a profile's notes |
| `collectSuggestedNotes({ limit, maxPages, types })` | Bounded cursor walk over suggested Notes |
| `contextUsers(page)` | Deduped "why am I seeing this" users. Only populated on the suggested feed |

### `substack.publications`

| Method | Notes |
|---|---|
| `search({ query, limit, page })` | `limit` is ignored upstream; use `page`. **Dedupe by id** — pages overlap slightly |
| `searchAll({ query, limit, maxPages })` | Bounded page walk, deduped by publication id. Empty results may mean throttling |
| `archive(subdomain, { limit, offset, sort })` | Post list. `offset` genuinely pages |
| `archiveAll(subdomain, { limit, maxPages, pageSize, sort })` | Bounded offset walk; `pageSize` controls each archive request |
| `getPost(subdomain, slug)` | Slug only; there is no numeric post lookup |
| `facepile(subdomain, postId)` | Small reactors/restackers preview; not complete enumeration |
| `reactors(subdomain, postId)` | Who liked a post |
| `restackers(subdomain, postId)` | Who restacked a post |
| `replies(subdomain, postId, { publicationId, cursor })` | One cursor-paginated page of modern reply branches |
| `collectReplies(subdomain, postId, { publicationId, limit, maxPages })` | Bounded reply cursor walk |
| `comments(subdomain, postId, { sort, allComments })` | Nested thread |
| `commenters(subdomain, postId)` | Flattened, deduped people from a comment tree |
| `recommendations(subdomain, publicationId)` | Publications this one recommends |
| `relatedPublications(subdomain, publicationId, { limit, maxPages })` | Bounded BFS over the recommendation graph |
| `searchPosts({ query, limit })` | Wrapped for completeness — **appears non-functional upstream** |

### `substack.discovery`

| Method | Notes |
|---|---|
| `categories()` | 32 top-level, subcategories pre-nested |
| `findCategory(idOrSlugOrName)` | Client-side resolution — upstream rejects slugs |
| `leaderboard(category, { page, type })` | Accepts id, slug or name. Page size fixed at 25. `type` has no effect |
| `leaderboardAll(category, { limit, maxPages })` | Bounded walk — this paginates very deep |
| `categoryTree()` | Grouped by `parent_tag_id` |
