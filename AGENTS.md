All changes must use a topic branch and merge through a PR after required checks pass. Never commit or push directly to `main`.

README.md is the repository's brief for Tenants: what it is, features, installation, a quick start, and links to the documentation. Document feature behavior on the documentation site (`blazingagents/docs`), not in the README.

`spec/openapi.json` is a copy of the platform's API contract, which marks each API-key operation `"x-scope": "end-user"` or `"x-scope": "tenant"`. The npm package does not ship it. `src/client.contract.test.ts` calls every method of the tenant client and of `forUser()`. It fails when the user client sends a tenant operation or misses an end-user one, when the tenant client misses any API-key operation, and when either client sends a request the contract lacks. After a platform contract change, refresh it with `cp ../ba-platform/servers/api/openapi.json spec/openapi.json`, then run `npm run generate` and `npm run check`. Keep the copy byte-identical; Biome skips it.

`npm run generate` writes `src/contracts/api-error-codes.ts`, the typed list of API error codes, from the copy. Never edit that file by hand; `npm run check` fails when it differs from the copy. The platform's `just sdk-sync-contract` and `just contract-propagate` run it.

Database integration tests run through the shared platform pool: `npm --prefix ../ba-platform run test:integration:sdk:typescript`. Independent integration commands can run concurrently; a focused command fails clearly when the pool is full. See [pool configuration and concurrency rules](../ba-platform/docs/test-pool.md). Ordinary unit and protocol-fixture tests need no Supabase.

Breaking changes (a removed or renamed method, field, enum value, or endpoint, or a `!` commit) ship in one release that removes the old shape outright. The platform and this SDK keep no backward-compatibility logic: no deprecated aliases, no fallbacks, and no acceptance of the old input. The release adds a `CHANGELOG.md` entry under its version that names what changed and shows the migration from the old call to the new one.

`CONTRIBUTING.md` holds the changelog convention and the release process. Pushing a `v*` tag publishes to npm, which cannot be undone; never push one without following it.
