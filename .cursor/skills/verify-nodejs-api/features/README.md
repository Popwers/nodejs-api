# nodejs-api verification map

This directory is the maintained source for verifying what the planning client can do with nodejs-api. Read this index before you drive anything. Then use the matching file as the recipe.

| Feature | File | Entry points | Status on master |
| --- | --- | --- | --- |
| Login | [auth-login.md](auth-login.md) | `POST /auth/login` | Works. The rate limit is 5 per 60 min, and over the Unix socket every client shares that one budget |
| Signup | [auth-signup.md](auth-signup.md) | `POST /auth/signup` | Works. Only a token of an `ADMIN_ROLE` account (default `admin`) can create accounts, anyone else gets 403 |
| Resources CRUD | [api-resources.md](api-resources.md) | `GET`/`POST /api/{animations,animateurs,clients,lieux}`, `GET`/`PUT`/`DELETE /api/<resource>/:id` | Works. A failed SQL query answers 500, an unparsable body 400. A list takes `?limit` and `?offset` |
| JWT guard | [auth-guard.md](auth-guard.md) | every `/api` route and `/auth/signup`, token in `x-access-token` or `?token=` | Works. The body and cookie locations are dead |
| Realtime events | [realtime-socket.md](realtime-socket.md) | socket.io `authenticate`, `subscribe*` | Works. An `authenticate` with no payload disconnects the socket |

## Baseline preconditions

- `$V launch` ends with `doctor: ready` (`$V` = `.cursor/skills/verify-nodejs-api/bin/verify-nodejs-api`).
- The DB holds only the seed user `verify-admin@example.test`. The resource tables are empty.
- Unknown paths return 404 (`$V http GET /nope`). Doctor relies on that.
- The instance answers only on `/tmp/verify-nodejs-api/run/passenger`. Never target planning.jourdefete.re.

## Driving conventions

- Start each recipe from a fresh `launch` unless it says otherwise. The login rate limit (5 per 60 min, failed logins included) changes the state.
- Run HTTP calls through `$V http`, reads of side effects through `$V sql`, and socket checks through `$V socket watch`. Every call writes evidence.
- Send bodies as form fields (`-F name=value`) to match the client (`middleware/formidable.js` also parses urlencoded and JSON). The token goes in `x-access-token` (`--auth`).
- Run `$V doctor` after every request that returned 500 and after any hand-made socket.io packet.

## Proof and skip reporting

- Pair each write with a `$V sql` read before and after it. A 200 proves the query ran, not that it changed a row (`affectedRows` can be 0).
- Name the feature file, the entry point and the evidence path for every claim.
- When a journey fails on master, report it as failing with the evidence file. Do not reroute it through `$V sql` or `token --mint` and call it verified.
- A route you seeded or authenticated with a workaround is verified only for what ran after the workaround. Say which workaround you used.
