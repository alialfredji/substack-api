# Cookies

## The cookie model

**Every route works with no cookie.** A cookie only upgrades *viewer-relative*
fields — the ones answering "what is the relationship between the caller and this
person". Anonymously they are all `false`:

| Field | Where | Anonymous | With cookie |
|---|---|---|---|
| `is_subscribed` | note reactors | always `false` | correct |
| `is_following` | note reactors | always `false` | correct |
| `isSubscribed` / `isFollowing` / `followsViewer` | profile | always `false` | correct |

Three ways to supply one, in increasing precedence:

```bash
# 1. Whole server, via .env
SUBSTACK_COOKIE=s%3AabC123...
```

```ts
// 2. Per client
createSubstackClient({ cookie: process.env.SUBSTACK_COOKIE });
```

```bash
# 3. Per request against the gateway
curl -s http://127.0.0.1:3000/notes/314595743/reactors \
  -H 'x-substack-cookie: s%3AabC123...'

# force an anonymous upstream call even when the server has a cookie
curl -s http://127.0.0.1:3000/profiles/alialfredji -H 'x-substack-cookie: none'
```

Both a bare `substack.sid` value and a full `Cookie` header string are accepted.
Get it from DevTools → Application → Cookies → `substack.com` → `substack.sid`.
**Treat it like a password** — it is full account access, and `.env` is gitignored
for that reason.

The subscriber/follower/following endpoint is protected by a browser-fingerprint check.
The client handles it transparently: the first such call lazily bootstraps a
browser-compatible HTTP session, and later calls reuse it. Public methods,
Swagger routes, and cookie semantics are unchanged.

One deliberate hard failure: `unsubscribedReactors()` — "who liked this but has
not subscribed" — **throws `SubstackAuthRequiredError` without a cookie** rather
than returning a list. Anonymously every reactor reads `is_subscribed: false`, so
the filter would hand back everyone while looking like it worked.
