# REST routes

## REST routes

All `GET`. Browse and execute them at `/docs`.

| Route | Purpose |
|---|---|
| `/health`, `/config`, `/openapi.json` | Meta. `/config` shows whether a cookie was detected |
| `/profiles/{handle}` | Profile with subscriptions |
| `/profiles/{handle}/subscriptions` | Subscription list only |
| `/profiles/{handle}/subscribers` | Public subscriber list |
| `/profiles/{handle}/followers` | Public follower list |
| `/profiles/{handle}/following` | Public list of followed profiles; capped at 200 upstream |
| `/profiles/by-id/{userId}` | Profile by numeric id |
| `/profiles/by-id/{userId}/handle` | Just the id → handle mapping (one request) |
| `/profiles/search?query=&page=` | People search |
| `/profiles/{handle}/overlap/{other}` | Subscription overlap + score |
| `/notes/{noteId}/reactors?unsubscribedOnly=` | Who liked a note |
| `/notes/{noteId}/restackers` | Who restacked a note |
| `/notes/{noteId}/replies?publicationId=&cursor=` | Cursor-paginated note replies |
| `/notes/{noteId}` | A single note |
| `/notes/profile/{userId}` | A person's notes |
| `/notes/profile/{userId}/context-users` | Connective users |
| `/notes/suggested` | Suggested feed |
| `/publications/search?query=&page=` | Newsletter search |
| `/publications/{subdomain}/archive` | Post list |
| `/publications/{subdomain}/posts/{slug}` | One post |
| `/publications/{subdomain}/posts/{postId}/facepile` | Small engagement preview |
| `/publications/{subdomain}/posts/{postId}/reactors` | Who liked a post |
| `/publications/{subdomain}/posts/{postId}/restackers` | Who restacked a post |
| `/publications/{subdomain}/posts/{postId}/replies?publicationId=&cursor=` | Cursor-paginated post replies |
| `/publications/{subdomain}/posts/{postId}/comments` | Comment thread |
| `/publications/{subdomain}/posts/{postId}/commenters` | Deduped commenters |
| `/publications/{subdomain}/recommendations?publicationId=` | Recommended publications |
| `/publications/{subdomain}/related?publicationId=` | Recommendation-graph walk |
| `/posts/search?query=` | Post search (non-functional upstream) |
| `/discovery/categories`, `/discovery/categories/tree` | Taxonomy |
| `/discovery/categories/{category}` | Resolved category |
| `/discovery/categories/{category}/leaderboard?page=&type=` | Top publications in a category |
