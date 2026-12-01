# Contributing

Thanks for your interest in WLS Cockpit. Issues and pull requests are welcome.

## Requirements

- Node.js 22.6 or later for development. The unit tests use `--experimental-strip-types`, which
  Node.js 20 does not have; lint, type checking and the build also work on Node.js 20.19+.
  The published CLI declares `node >=20.11`.
- A WebLogic domain (12.2.1.4 or 14.1.2) for anything that touches the UI or the REST calls.

## Setup and checks

The application lives in `app/`. `npm install` also generates the REST types from the specs in
`openapi/`.

```bash
cd app
npm install
npm run test:unit
npm run lint
npx tsc -b --force
npm run build
```

All four checks must pass before a pull request is merged; CI runs them on every push and pull
request.

## Testing against WebLogic

Changes are tested against a real domain or in read-only mode:

- Run `npm run dev` with `app/.env.local` pointing `VITE_WLS_TARGET` at your AdminServer (start
  from `app/.env.example`), or run the built CLI with `--read-only-demo`.
- Use a disposable or lab domain for anything that mutates state (lifecycle, deployments, JMS
  delete and produce, configuration edits).
- `npm run smoke:visual:readonly` runs the read-only browser smoke checks; see
  [app/README.md](app/README.md#visual-smoke) for its variables.

## Principles

Every change must respect these. Each one names the test that fails when it is broken; where
there is none, it says so.

1. **Passwords never touch disk.** Connection profiles persist without passwords; the password
   lives only in the browser tab's session storage and is never accepted as a CLI option.
   Guard: `app/tests/connection-profiles.test.ts`.
2. **The proxy only talks to a validated WebLogic origin.** Targets with credentials, paths,
   queries or fragments, and non-http(s) schemes are rejected.
   Guard: `app/tests/connection-profiles.test.ts` (proxy target tests).
3. **Mutations sent from Cockpit are recorded in the local action audit**: lifecycle,
   deployment, data source, JMS, JTA and user lockout actions, and every write to the
   configuration tree (`/edit/...`), including ones without a specific rule. Runtime POSTs are matched explicitly
   because WebLogic also uses POST for reads; a new runtime action needs its own rule.
   Guard: `app/tests/action-audit.test.ts`.
4. **Read-only demo mode removes mutation affordances** rather than hiding them with CSS, and
   masks sensitive display values. Guard: `app/tests/demo-readonly-actions.test.ts`.
5. **Both supported WebLogic versions keep working**: 12.2.1.4 and 14.1.2.
   Guard: type checking against both generated clients; behaviour against a real domain is
   checked manually with the visual smoke (`npm run smoke:visual:readonly`).
6. **No real environment data in the repository**: hostnames, IP addresses, usernames,
   passwords, domain paths or captured payloads. Use `wls-admin.example.com`, `127.0.0.1` and
   obvious placeholders. Guard: none automated; review before every commit.
7. **Cockpit does not bundle Oracle jars.** Optional JMS browse/produce over JMX uses jars and a
   JDK supplied by the user. Guard: the `files` list in `app/package.json`.

## Keep lab data out of the repository

Never commit real hostnames, IP addresses, usernames, passwords, domain paths or captured
payloads. Use `wls-admin.example.com`, `127.0.0.1` and obvious placeholders in code, fixtures and
docs. `app/.env.local` and other local environment files are gitignored; keep them that way.

## Project workflow

Keep pull requests small and focused, with tests for behavioural changes. For anything larger
than a fix, open an issue first to agree on the approach. UI work follows
[docs/ui/guidelines.md](docs/ui/guidelines.md).

By contributing, you agree that your contributions are licensed under the
[Apache License 2.0](LICENSE).
