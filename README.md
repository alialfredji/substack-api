# substack-api

A typed TypeScript client, CLI and local REST gateway over Substack's public, undocumented API.

- For people who want to find writers and publications on Substack: profile search, subscription graphs, note engagement, category leaderboards.
- Read-only on purpose. No write endpoints. See [why](docs/LIMITS.md#why-read-only).
- 28 routes, each checked against the live API.
- A cookie is optional. Everything works without one.

Browse every route: <https://zayl.dev/substack-api/>
That site is documentation only. There is no hosted API. The gateway runs on your machine.

Requires Node 24 or newer.

## Quick start

Run the CLI without installing:

```bash
npx --yes --package @alialf/substack-api substack-api routes profiles
```

Or run the gateway from a checkout:

```bash
git clone https://github.com/alialfredji/substack-api.git
cd substack-api
npm install
npm run dev
```

Then open <http://127.0.0.1:3000/docs>.
Every route is listed there and you can run it from the browser.

Check it against live Substack:

```bash
npm run smoke
```

## Usage

As a library:

```ts
import { createSubstackClient } from '@alialf/substack-api';

const substack = createSubstackClient();          // anonymous, this is fine

const profile = await substack.profiles.getByHandle('alialfredji');
console.log(profile.name, profile.subscriberCount, profile.subscriptions?.length);

const people = await substack.profiles.searchAll({ query: 'ai engineer', limit: 60 });
console.log(people.length, 'profiles, each with their subscriptions[]');
```

As a CLI (install with `npm install --global @alialf/substack-api`):

```bash
substack-api routes profiles
substack-api call '/profiles/alialfredji'
substack-api collect '/profiles/search?query=ai%20engineer' --limit 100 --max-pages 10
```

As an agent skill:

```bash
npx skills add alialfredji/substack-api --skill substack-api --agent codex -g -y
```

## Docs

- [Cookies](docs/COOKIES.md): what a cookie changes and how to pass one.
- [Client API](docs/CLIENT-API.md): every method and how pagination works.
- [REST routes](docs/REST-ROUTES.md): the full route table.
- [CLI and agent skill](docs/CLI.md): `call`, `collect`, pacing and retries.
- [Examples](docs/EXAMPLES.md): runnable demos and a worked targeting pipeline.
- [Read-only design and upstream gotchas](docs/LIMITS.md): read this before you trust a result.
- [Development](docs/DEVELOPMENT.md): scripts, configuration, project layout, tests, docs site.
- [Upstream research](docs/UPSTREAM.md): every verified endpoint and 22 confirmed dead ends.
- [Testing engagement endpoints](docs/ENGAGEMENT-ENDPOINTS.md)
- [Publishing](docs/PUBLISHING.md)

## License

[MIT](LICENSE). Not affiliated with Substack.
This uses undocumented endpoints that can change or disappear without notice.
