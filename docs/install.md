# Installing Lachesis

Lachesis ships as one container image (`ghcr.io/root-chain-ventures-llc/lachesis`, public: pulled without
logging in) plus PostgreSQL, wired together by `compose.yaml`. This page lists what has to exist before
`docker compose up` works, and how to start, upgrade and roll back. Everything here is generic: substitute
your own names and addresses.

## 1. Requirements

- Docker with the compose plugin, and access to `ghcr.io` to pull the image.
- A host that can reach your DHCP servers (the egress guard still limits which addresses adapters
  may dial; see `LACHESIS_EGRESS_ALLOW`).
- For anything beyond local trials, a reverse proxy that terminates TLS (section 5).

Get the files of a release: `git clone https://github.com/Root-Chain-Ventures-LLC/RCV-Lachesis.git`, or
unpack `install-bundle.tar.gz` from the latest release (check it against `SHA256SUMS` and `cosign.pub`, see
the README). They are `compose.yaml`, `.env.example` and these docs.

## 2. `.env`

```
cp .env.example .env
```

Edit `.env`. Compose refuses to start without `POSTGRES_PASSWORD` and `LACHESIS_DB_APP_PASSWORD`
(letters and digits, the second at least 16 characters: `openssl rand -hex 16` for each; see "Database
roles" below). Every other value is documented in `.env.example`; the ones you will
usually change:

| Variable | Meaning |
|---|---|
| `LACHESIS_BASE_URL` | The address people type into the browser, for example `https://lachesis.example.com`. State-changing requests must carry exactly this origin. An `https://` address turns on Secure cookies and HSTS and requires `TRUST_PROXY`. |
| `LACHESIS_PUBLISH_ADDR` | Host address the container port 8080 is published on (section 4). |
| `TRUST_PROXY` | Your reverse proxy (section 5). |
| `LACHESIS_SETUP_TOKEN` | At least 16 characters; the only way to create the first administrator without single sign-on (section 7). |
| `LACHESIS_OIDC_*` | Optional single sign-on (section 7). |
| `LACHESIS_LOCAL_ADMINS_ONLY` | Restrict password sign-in to administrators. Defaults to `true` when single sign-on is configured, `false` otherwise. |
| `LACHESIS_MCP_ENABLED`, `LACHESIS_MCP_RATE_TOKEN` | MCP for AI agents, off by default. `true` serves it at `/mcp` for API tokens with the `read` scope (cookies are not accepted there, and a request that carries an `Origin` must carry this Lachesis's own, so web pages cannot reach it); the rate is messages per minute per token. A token with the `plan` or `apply` scope whose owner is an operator or administrator can also plan and apply changes through the MCP write tools (`plan_reservation`, `plan_pool_change`, `plan_option_change`, `get_plan`, `apply_plan`); they go through the same plan engine, approval rules and limits as the REST API, a token can never approve a plan, and (as over REST) any apply-scoped operator can apply any ready plan on servers in the token's allow-list. A request is capped at 64 KiB and JSON-RPC batches are refused. The 403 (not allowed) and 429 (rate limited) answers of MCP travel inside JSON-RPC errors (`-32030`, `-32029` and, for a busy server, `-32031`, with the HTTP status in the error data) over HTTP 200, so a proxy or monitor sees them as successful requests; only authentication failures (401, 403 `missing_scope`, `bad_origin`) and oversized or batched bodies use HTTP status codes. A local agent that speaks stdio runs `lachesis mcp --stdio --token-file PATH --url https://lachesis.example.com` (the token file must be mode 0600). |
| `LACHESIS_MCP_OAUTH_DCR`, `LACHESIS_MCP_OAUTH_ACCESS_MINUTES`, `LACHESIS_MCP_OAUTH_REFRESH_DAYS` | OAuth 2.1 for MCP clients (served only with MCP on). A client such as an AI assistant registers itself at `/oauth/register` and sends a person to a consent screen in Lachesis; by default (`approve`) a new client waits on the Tokens page for an administrator, `open` approves it at once and `off` refuses registration. Access tokens last 60 minutes by default and refresh tokens 30 days (each refresh replaces the refresh token; one used twice revokes the grant). The discovery documents are `/.well-known/oauth-protected-resource` and `/.well-known/oauth-authorization-server`: a reverse proxy must pass them, `/oauth/*` and `/mcp` through to Lachesis. Redirect URIs are https, or http to `localhost`, `127.0.0.1` or `[::1]` only (the three are different hosts; any port). A refresh token used twice revokes the grant, so a client must not send two refreshes at once. API tokens keep working next to it. |
| `LACHESIS_MCP_OAUTH_CIMD` | Client ID Metadata Documents, **off by default**: let an application identify itself with the https address of a small JSON document it publishes (the way the current MCP specification prefers) instead of registering. `approve` fetches the document through the egress guard (https on port 443, no redirect, 8 KiB, five seconds; private, loopback and every other special-purpose address are always refused, whatever `LACHESIS_EGRESS_ALLOW` says) and the application then waits on the Tokens page for an administrator, which shows where it comes from; `open` approves it as soon as the document is valid. The consent screen always shows the address the application comes from, apart from the name it gives itself, and never loads its logo. Turning it off stops new sign-ins of such applications; existing grants keep working until revoked. |
| `LACHESIS_RELAY_MAX_SESSIONS` | How many connections Lachesis holds through a Seshat edge relay at once, per relay client and per edge (1 to 64, default 2, the relay's own default). Match the relay's own limit (section 7.4d). Also a setting on the Settings page (Network egress); a change applies at once, to connections already held too. |
| `LACHESIS_PROBE_INTERVAL_MINUTES`, `LACHESIS_DRIFT_CHECK_INTERVAL_MINUTES`, `LACHESIS_METRICS_ENABLED`, `LACHESIS_METRICS_TOKEN_FILE` | Background checks and Prometheus metrics (section 7.4b). All four can also be set on the Settings page, group Monitoring; setting the variable locks the setting there. |
| `LACHESIS_SECRET_REF_DIRS`, `LACHESIS_SECRET_REF_ENV_PREFIX` | Which `file://` and `env://` secret references may resolve (section 8). Unset, file references are off and env references need the `LACHESIS_REF_` prefix. |

**Settings you can change in the browser.** Fourteen of these variables are also editable by administrators on
the Settings page: the plan lifetime, the rate limits, MCP on/off and its rate, the approval
webhook address and signing secret, extra egress networks, audit retention, the log level and password sign-in
for administrators only. A variable that is **set** (non-empty) in `.env` **locks** that setting on the page,
which shows "set by `LACHESIS_X`"; leave it out (or empty) to manage it on the page, where a change applies
without a restart. The signing secret typed on the page is stored encrypted under the master key and is never
shown again. Single sign-on is a settings group of its own (section 7.2): the `LACHESIS_OIDC_*` variables lock it as a
whole. Everything else in `.env` (addresses, database, keys, proxies) stays here.

`.env` is never baked into the image. The `compose.yaml` of a release runs the image of that release;
`LACHESIS_VERSION` in `.env` selects another release (or `latest`), and `LACHESIS_IMAGE` replaces the image
reference altogether.

## 3. `secrets/master.key`

The master key (KEK) wraps the data keys that protect stored credentials. It never lives in the
database. It is a file containing 32 random bytes, base64-encoded:

```
mkdir -p secrets
( umask 077; openssl rand -base64 32 > secrets/master.key )
sudo chown 65532 secrets/master.key
chmod 600 secrets/master.key
```

- Compose, without swarm, **bind-mounts** a file secret exactly as it is on the host. The `uid`,
  `gid` and `mode` fields of the long secret syntax are ignored, so the file itself must be owned
  by uid 65532 (the container user) and not readable by group or others.
- `docker compose up` fails with a missing-file error if the file does not exist: it is a
  prerequisite, not something compose creates. A different path can be set with
  `LACHESIS_MASTER_KEY_SECRET_FILE`.
- Back the key up separately from the database backups. Without it, stored credentials cannot be
  decrypted; with both together, backups are as sensitive as the credentials.
- `secrets/` is git-ignored.
- **Startup fails closed.** `lachesis serve` refuses to start, with the reason on stderr, when no key
  is configured, the file is missing or unreadable, is not a regular file, is readable by group or
  others, or does not hold exactly 32 base64-encoded bytes. It also refuses to start when stored
  credentials were wrapped by a different key than the one loaded (the wrong key file, or a rotation
  that was not finished). Nothing is migrated or listened on before the key is accepted.
- `LACHESIS_MASTER_KEY` (the key itself in the environment) is accepted for setups that cannot mount
  a file, and logs a warning at start. Environment variables leak through process listings and
  crash dumps; prefer the file.
- **Back up the key separately** from the database backups, in a place that is itself access
  controlled. Anyone holding both can read every stored credential. Lose the key and the stored
  credentials are unrecoverable: delete them (`DELETE FROM secrets`, with Lachesis stopped) and enter
  them again.

### Rotating the master key

Rotation re-wraps each credential's data key under a new master key. The encrypted credentials
themselves are not touched. Do it on a schedule you choose, and at once if the key may have been
exposed (a backup of the key leaked; someone with access to it left).

```
# 1. a new key, same rules as the old one
( umask 077; openssl rand -base64 32 > secrets/master.key.new )
sudo chown 65532 secrets/master.key.new && chmod 600 secrets/master.key.new

# 2. stop the app, then rotate. Both keys are named explicitly:
docker compose stop app
docker compose run --rm --no-deps \
  -v "$PWD/secrets/master.key.new:/run/secrets/new_master_key:ro" \
  app keys rotate --old-key-file /run/secrets/lachesis_master_key --new-key-file /run/secrets/new_master_key

# 3. swap the key file, start, and confirm
mv secrets/master.key secrets/master.key.old && mv secrets/master.key.new secrets/master.key
docker compose up -d app
docker compose exec app /lachesis keys check

# 4. only now destroy master.key.old and every backup of it
```

`keys rotate` runs in one transaction: it decrypts every credential under the old key, re-wraps its
data key under the new one, decrypts it again under the new key and compares, and commits only if
all of them match; any failure leaves everything as it was. Re-running it after an interruption is
safe, and `--old-key-file` lets you repair a rotation whichever key file is currently configured.

A running server holds the master key in memory and would go on writing under the old one, so the
server keeps a shared database lock for as long as it runs and `keys rotate` takes it exclusively:
**it refuses to run while any server is up**, and a server refuses to start while a rotation is
running. `lachesis keys check` loads the configured key and verifies that every stored credential
decrypts; it prints counts and opaque ids, never values. Keep **both** keys until `keys check`
passes with the new one.

If the rotation's database session ends while it runs (the database restarted, the connection dropped),
its lock is gone. `keys rotate` checks the lock before each credential and before it commits; when it is
lost, it rolls back, changes nothing, prints that the lock was lost and exits non-zero. Check that the
database is healthy and run the same `keys rotate` command again. Until it succeeds, every credential is
still wrapped by the old key, so keep the old key file in place: a server started with it works, and a
server started with the new key refuses to start. The rotation keeps the credentials table locked against
reads as well as writes until it ends, so a server that starts after the rotation lost its lock waits
at startup for the rotation to finish: it then starts normally if the rotation rolled back, and refuses to
start (wrong key) if it committed. If the rotation's own database connection fails, it prints "commit
result unknown": run `keys check` once with the old key and once with the new one, then run `keys rotate`
again. The unlock at the end of `keys rotate` and of `serve` gives up after 5 seconds if the database does
not answer.

## 4. Where the port is published

`compose.yaml` publishes `${LACHESIS_PUBLISH_ADDR:-127.0.0.1}:8080:8080`: **loopback only** by
default, so a fresh install is not reachable from the network. Choose one:

- Keep loopback and run a reverse proxy on the same host (recommended).
- Set `LACHESIS_PUBLISH_ADDR` to one private address of the host so that a proxy or a health
  check on another machine can reach it. Do not publish plain HTTP on a public address.

Anything that probes the app from outside the host (a load balancer, an automated deploy that
health-checks `http://<host>:8080/api/health`) needs `LACHESIS_PUBLISH_ADDR` set to an address it
can reach.

## 5. Reverse proxy and `TRUST_PROXY`

Lachesis speaks plain HTTP. Terminate TLS in a reverse proxy that forwards to the published port
and passes the original `Host` and `X-Forwarded-For`. Then:

- set `LACHESIS_BASE_URL` to the public `https://` address, and
- set `TRUST_PROXY` to the proxy's address or a comma-separated list of addresses or CIDR prefixes
  (for example `192.0.2.10` or `198.51.100.0/24`; `1` means one proxy on a private address).

Lachesis then takes each visitor's address from `X-Forwarded-For` for rate limits and the audit
log. **The process refuses to start** if `LACHESIS_BASE_URL` is `https://` and `TRUST_PROXY` is
empty. Without a proxy, leave `TRUST_PROXY` empty: nothing is trusted.

Do not let the proxy add its own `Authorization` header (for example HTTP basic auth in front of
Lachesis): a request that carries one is treated as an API-token request, so every session route
would answer `401 invalid_token`. Authenticate at the proxy by other means (client certificates,
an IP allow-list) or not at all.

## 6. Start, check, upgrade

```
docker compose pull
docker compose up -d
curl -fsS http://127.0.0.1:8080/api/health      # {"status":"ok",...}  (process is up)
curl -fsS http://127.0.0.1:8080/api/ready       # {"status":"ready",...} (database + migrations)
```

Migrations are applied at start. A database newer than the binary (a downgrade) is refused, and
a failed migration stops the process immediately with the error; neither is retried.

To upgrade, take the backup below, get the files of the new release (`git pull` in your clone, or unpack the
new `install-bundle.tar.gz` over it and keep `.env` and `secrets/`; the `compose.yaml` names the new version),
then:

```
docker compose pull && docker compose up -d
curl -fsS http://127.0.0.1:8080/api/ready
```

`migrate` runs the new version's migrations first; `app` is recreated when it has finished. To move to a
version without changing `compose.yaml`, set `LACHESIS_VERSION=<version>` in `.env` before `docker compose pull`.

**On Kubernetes or any other orchestrator, keep that order yourself.** Run the one-shot `lachesis migrate` (the
owner connection) to completion with the new image first, and only then roll the application to the new image.
The application role cannot apply migrations, so an application of the new version that starts before the
migration has finished stops at once with "the database schema is older than this version of Lachesis; run
`lachesis migrate` with the owner role" and serves nothing: changing the Deployment first is an outage for as
long as the migration step is missing. A release that has a migration says so under "On upgrade" in
the changelog.

### Before you upgrade

1. **Back up the database.** Take the dump through the `db` service, so the client is the same PostgreSQL
   version as the server, and keep the file off the host, next to the separate backup of `secrets/master.key`
   (stored credentials cannot be decrypted without it) and your `.env`:

   ```
   docker compose exec -T db pg_dump -U lachesis -d lachesis --format=custom > lachesis-pre-upgrade.dump
   ```

2. **Know what rollback means: restoring that backup.** There are no down migrations, and the binary is
   in lock-step with the schema: it refuses to start on a database that is newer than itself
   (`ErrSchemaAhead`: "the database schema is newer than this version of Lachesis; run the newer release, or
   restore a matching database"), so the previous release cannot simply be started again on an upgraded
   database. To go back, restore the backup and start the previous release:

   ```
   docker compose stop app
   docker compose exec -T db pg_restore -U lachesis -d lachesis --clean --if-exists --single-transaction --no-owner < lachesis-pre-upgrade.dump
   # set LACHESIS_VERSION=<the version you upgraded from> in .env (or restore that release's files), then:
   docker compose pull && docker compose up -d   # migrate re-applies the grants; app starts at the old schema
   ```

   Everything written after the backup is lost with it: audit rows, plans, tokens, sessions, server changes.
   `.env` and `secrets/master.key` are not touched by an upgrade or a restore; keep them as they were.

3. **Migrations expand first and contract a release later.** For the few seconds between `migrate`
   finishing and `app` being recreated, the old binary runs on the new schema. So a migration only
   *expands* in release N: it creates tables, columns (nullable or with a default), indexes and
   functions, and never drops, renames, retypes or tightens anything the previous release still uses. The
   *contract* step (drop the column, add `NOT NULL`, ...) ships in release N+1 or later, once nothing
   reads the old shape.
   The guarantee covers one release at a time: if you skip releases,
   the old binary can meet a contracted schema in that window, which is one more reason to take the backup
   and to upgrade one release at a time when you can.

## 7. Sign-in, roles and API tokens

### 7.1 First administrator

Without single sign-on, set `LACHESIS_SETUP_TOKEN` (`openssl rand -hex 16`), restart, open
`LACHESIS_BASE_URL` and fill in the setup form: the token, a username and a password of at least
12 characters. Setup works only while **no account of any kind exists** (disabled or not, local or
single sign-on, whatever its role) and then never again, even if every administrator is later
demoted or disabled; with no token configured it is unavailable (nothing is generated or logged).
If you configure single sign-on, the first person who signs in creates an account and closes setup
for good, so the token is then useless. Keep the token out of your shell history anyway, and rotate
it by editing `.env` if it was exposed. If you ever lose every administrator, recover from the
database (set `role = 'admin'` on an account you control), not by reopening setup.

### 7.2 Single sign-on (OIDC)

Single sign-on is set up **either** in `.env` (below) **or** by an administrator on the Settings page
(Settings, Single sign-on) - never both. If any `LACHESIS_OIDC_*` variable is set, the page shows the whole
group locked and names the variables. Without them, enter the issuer, client id, client secret (write-only:
stored encrypted, never shown again), groups claim and group-to-role map on the page, copy the redirect address
it shows into the provider, press **Test** (it fetches the provider's discovery document and keys through
the egress guard and checks the issuer matches exactly) and save. Saving needs a successful test in that
request, an enabled local administrator (the way back in if the provider fails) and the usual confirmation.
It applies at once, with no restart; changing the issuer or client id, or turning it off, signs out everyone
who signed in through the provider (local sessions stay). A provider on loopback or a link-local/metadata
address is refused by the egress guard.

Any OpenID Connect provider works. Register Lachesis as a **confidential client** that uses the
**authorization code flow with PKCE** and give it:

| Setting | Value |
|---|---|
| Redirect URI | `LACHESIS_BASE_URL` + `/auth/oidc/callback`, for example `https://lachesis.example.com/auth/oidc/callback` |
| Scopes | `openid profile email`, plus `groups` when the provider offers it; see the Scopes setting |
| ID token signature | RS256, RS384, RS512, ES256/384/512 or PS256/384/512 (never HMAC) |
| Groups | the user's groups in the **ID token**, as an array of strings (or one string), under the claim named by `LACHESIS_OIDC_GROUPS_CLAIM` (default `groups`) |

**Scopes.** By default Lachesis asks for `openid profile email` and adds `groups` only when the provider's discovery
document lists it in `scopes_supported` (or has no `scopes_supported` at all). Set `LACHESIS_OIDC_SCOPES` (or the
Scopes field on the Settings page) to replace that list, separated by spaces or commas; `openid` is always included.
The **Test** button shows the scopes that will be requested. If the provider refuses a scope, the sign-in page names
the provider's error code and reference code, and the server log has the provider's own wording.

Then set, in `.env`:

```
LACHESIS_OIDC_ISSUER=https://idp.example.com/application/o/lachesis/   # must be https
LACHESIS_OIDC_CLIENT_ID=lachesis
LACHESIS_OIDC_CLIENT_SECRET_FILE=/run/secrets/lachesis_oidc_client_secret
LACHESIS_OIDC_ROLE_MAP=admins=admin,netops=operator,readers=viewer
```

- The client secret is read from a **file** that only its owner can read (`chmod 600`; Lachesis
  refuses a group- or world-readable file and an empty one). Mount it into the container, for
  example with a `compose.override.yaml` bind mount of the file at that path for uid 65532.
- `LACHESIS_OIDC_ROLE_MAP` is `group=role` pairs (group names are case-sensitive). A person in
  several mapped groups gets the highest role. **A person in no mapped group is refused** with a
  "No access" page; there is no default role. The role is recomputed at every sign-in, so removing
  someone from a group takes effect at their next sign-in (and ends their current sessions the next
  time they try). Because of that, the role of a single-sign-on account cannot be edited in
  Lachesis (change the group or the map); administrators can still disable the account.
- Accounts are identified by the provider's issuer and `sub` claim, not by email.
- The identity provider being down does not stop Lachesis starting; the local administrator
  accounts below keep working.

**Who may change it, and what ends.** Changing the provider needs the **break-glass (local) administrator**
signed in within the last 10 minutes: the issuer, client id, client secret, groups claim, scopes, switching it on, or a
role map that maps any group to administrator. Role-map entries for operator or viewer need no step-up. An administrator who signed in through single sign-on gets
`403 step_up_required` (the page tells them to use the break-glass account), so a compromised provider cannot
make itself permanent. Switching it off, and role maps without an administrator entry, are open to any
administrator. A new issuer or client id needs the client secret entered again in the same request: the stored
secret belongs to the previous provider and is deleted, never sent to another. A single sign-on account counts
only under the issuer in force: sessions and API tokens of accounts from any other issuer are refused (and all of
them while single sign-on is off); the Users page shows each account's issuer and offers "Disable all accounts of
other issuers". A change of the scopes alone signs nobody out. A change of the role map or groups claim signs everyone out of single sign-on and their API tokens
wait until their owners sign in again.

**Recovery: `lachesis sso reset --yes`.** If a wrong issuer, client secret or role map locks people out and no
administrator can reach the Settings page, sign in with the break-glass account (local administrators keep working
while single sign-on is on) and switch it off or fix it on the Settings page. If even that is impossible, run on the
host, with the owner connection (`MIGRATE_DATABASE_URL`, else `DATABASE_URL`):

```
docker compose run --rm sso-reset --yes     # or, outside compose: lachesis sso reset --yes
```

It refuses to run as the application role (the connection must own the schema) and warns when no enabled local
administrator remains. It removes every `oidc_*` setting and the stored client secret, ends all single sign-on sessions and sign-ins in
progress, and writes a `settings.sso_reset` audit row. Local accounts and sessions are not touched. If
`LACHESIS_OIDC_*` variables are set in `.env`, they keep managing single sign-on: remove them and restart. Then sign in
with a local administrator and set single sign-on up again.

#### Microsoft Entra ID

Entra needs a few settings that differ from the table above. This section is limited to what Microsoft's
documentation (Microsoft Learn, read 2026-12) says.

- Register a web application at Entra with Lachesis's redirect address (`LACHESIS_BASE_URL` + `/auth/oidc/callback`).
  The issuer is the v2.0 one, for example `https://login.microsoftonline.com/00000000-0000-0000-0000-000000000000/v2.0`
  (that GUID is the documentation placeholder; use your own tenant id).
- **There is no `groups` scope.** Microsoft documents `openid`, `email`, `profile` and `offline_access` as its OpenID
  Connect scopes. Lachesis leaves `groups` out when the provider's discovery document lists scopes without it, so
  leave the Scopes setting empty. (Asking for a scope the provider does not know fails the whole sign-in; the page
  then names the provider's error code and reference code, for example `AADSTS650053`.)
- **Preferred: app roles.** Define app roles on the app registration with allowed member types Users/Groups, assign
  users or groups to them, and Entra puts the assigned roles in a `roles` claim of the token. Set the groups claim to
  `roles` (`LACHESIS_OIDC_GROUPS_CLAIM=roles`) and key the role map by the app role **value**. Microsoft's guidance
  is that app roles are not subject to the groups limit below. Define a baseline role with no elevated rights, as
  Microsoft advises, and expect a user with no assignment to be refused ("No access").
- **Alternative: group object IDs.** Add a groups claim under the app registration's Token configuration
  (optional claims). By default it carries group **object IDs**, so key the role map by object ID
  (`00000000-0000-0000-0000-000000000000=admin`) and leave the groups claim at `groups`.
- **Groups overage.** For a JWT, Entra emits at most 200 group IDs. A user who is in more groups gets no `groups`
  claim at all, and the token carries a pointer (`_claim_names`) instead. Lachesis does not follow the pointer: it
  sees no groups and refuses the sign-in as "No access". Avoid this by using app roles, or by choosing "Groups
  assigned to the application" in the groups claim (it needs groups assigned to the enterprise application, which
  Microsoft says requires at least a P1 license; only direct members of an assigned group are included).

### 7.3 Local accounts (break-glass)

Local accounts sign in with a username and password hashed with **argon2id** (RFC 9106, `t=3`,
`m=64 MiB`, `p=2`, 16-byte salt, 32-byte key, about 100 to 250 ms and 64 MiB per sign-in; at most
four hashes run at once). The parameters are stored in each hash, so they can be raised later and
existing hashes are upgraded at the next successful sign-in.

- With single sign-on configured, password sign-in is limited to local **administrators** by
  default (`LACHESIS_LOCAL_ADMINS_ONLY=true`), so ordinary users cannot bypass the provider.
  Administrators create further local accounts under Users (`POST /api/users`).
- Sign-in attempts are limited per client address and username: five attempts in 15 minutes, then
  that address and username are locked out for 15 minutes (429), doubling on repeated lockouts up to
  four hours. A second limit applies per client address alone (a burst of 10, then one attempt per
  6 seconds). Both are keyed on the address, so a stranger cannot lock the real user out: the real
  user signing in from another address is never refused. Across all addresses an account that is
  being guessed is only **slowed** (each attempt waits up to 2 seconds once more than 100 attempts
  have been made recently); it is never refused on that account, because that would let a
  distributed attacker lock the break-glass account out. argon2id and the 12-character password
  minimum bound what such an attacker can do. The counters live in memory (capped in size, stale
  entries swept every minute) and reset when Lachesis restarts. Behind a proxy the client address
  comes from `X-Forwarded-For`, which is why `TRUST_PROXY` must name your proxy.
- Local accounts can create API tokens only while single sign-on is **not** configured
  (`LACHESIS_OIDC_ISSUER` empty). With single sign-on configured they are break-glass
  accounts: they get an administrator back in, not standing machine credentials. The decision
  follows the configuration, never whether the provider answers, and it is applied when a token is
  **used** too: a token minted by a local account stops working as soon as single sign-on is
  configured (and works again if it is removed).

### 7.4 Roles

| Role | May |
|---|---|
| `viewer` | read |
| `operator` | read, plan, apply |
| `admin` | everything operators can, plus servers, credentials, users, tokens (everyone's), settings and approvals |

Anything a role may not do answers **403**, never an empty list; no session answers **401**.

### 7.4c Leases, VLANs and groups

**Leases** in the top navigation reads the leases of every scope on every server in one place. Choose **Group by**: VLAN, Group, Server or
Scope (the choice is in the address, so a view can be linked). Each section shows its scope and server counts, the active leases and the
pool use where the servers report them. Sections start closed; opening one lists its leases in one table with the same text and state
filters as a scope page, and **Show more** goes on until the last page. A scope in two groups is listed under both. "No VLAN" and
"Ungrouped" hold the rest. Servers that Lachesis has not read yet are named at the top with the reason; servers that were skipped or slow
while leases were read are listed above the table, with **Include it anyway** for one that did not answer its last check.

A scope shows its VLAN either as "reported by the server" (read-only; today the UniFi adapter reports it) or as "assigned", a note an
operator keeps in Lachesis. **Organise scopes** (`/leases/scopes`) lists scopes across servers with filters, row checkboxes and "select all
matching" (at most 1,000 at once); for the selection it sets or clears the assigned VLAN and adds or removes a group, after one
confirmation that states the count. **Groups** (`/leases/groups`) creates, renames, describes and deletes groups and shows each group's
members, including any whose subnet its server no longer has ("not present"). The scope page shows the VLAN and groups and lets an
operator change them. None of this is written to a DHCP server. Changing VLANs and groups needs the capability `groups.write` (operators and
administrators); a viewer sees everything and has no change controls.

### 7.4d Servers behind a Seshat edge relay

A server whose transport is "Seshat edge" is reached through a relay: every connection Lachesis makes to it is one relay session,
and Seshat limits how many sessions one integration client may hold at once (2 by default) and how many streams one edge may carry.
Lachesis keeps within that itself. One gate for the whole process gives each relayed connection a slot of its relay client (the
Seshat address and the token) and a slot of its edge before it asks the relay, so a page that reads many servers at once, the
background checks and a plan apply share the same allowance and wait their turn instead of being refused. A connection that
declared a write (a plan apply) goes ahead of reads that are waiting. Servers reached directly never wait for it.

Set **Connections through a Seshat edge relay** (`relay_max_sessions`, or `LACHESIS_RELAY_MAX_SESSIONS`) to the limit the relay
really has. The default is 2. If you raised `limits.edge.relay.tcp.concurrent` for the integration client in Seshat, set the same
number here; with more than the relay allows, the relay refuses some sessions anyway. Lachesis then asks again up to three times
(after the relay's `Retry-After`, or 1, 2 and 4 seconds) and a read that is still refused is shown as **busy**, not as an error:
the Leases and search pages list such servers on their own line ("N servers were busy and were not read"), with **Read again**,
and read them once more by themselves after a few seconds. With the default, reads through a relay are slower but complete.
The limit of time for a read does not run while it only waits for a slot, up to a cap (a page's read gives up and is reported busy after
about 30 seconds of waiting beyond its limit, and a server still waiting when the page's first wait ends is shown as slow while its read
goes on), so ordinary queueing is not reported as a failed server.

**Changes across several servers.** A plan or an apply that touches several servers behind the same relay (a primary and its failover
partners) keeps one connection open per server, so it needs at least that many: with `relay_max_sessions` 1 a failover pair behind one
relay cannot be planned or applied, and Lachesis says so at once, before anything is written ("This change involves 2 servers behind the
same relay, but Lachesis may hold only 1 relay connections at once. Raise ... to at least 2."). Such changes also run one at a time.
Writes go ahead of waiting reads; a read that has waited 10 seconds is served in arrival order.
Two gauges show whether the limit is what holds reads back: `lachesis_relay_slots_in_use{key_kind}` and
`lachesis_relay_waiting{key_kind}` (`key_kind` is `client` or `edge`; no address, edge id or token is ever a label).

### 7.4a Approvals queue and the approval webhook

Servers that require approval put their plans in the **Approvals** queue (administrators see a count in the
navigation). An administrator other than the author approves; any administrator may reject with a reason, and the
author may reject (withdraw) their own plan. To be told when a plan starts waiting, or is rejected, set:

```
LACHESIS_APPROVAL_WEBHOOK_URL=https://hooks.example.com/lachesis
LACHESIS_APPROVAL_WEBHOOK_SECRET_FILE=/run/secrets/lachesis_approval_webhook_secret   # chmod 600, mounted like the OIDC secret
```

- The message is JSON: `event` (`plan.pending_approval` or `plan.rejected`), `plan_id`, `kind`, `servers` (names),
  `author` (display name), `expires_at` and `link`. It has no reason text and nothing secret.
- Verify it. `X-Lachesis-Signature` is `sha256=` plus the hex HMAC-SHA256, keyed with the secret, of this string
  (the values of three headers, then the raw body, joined by dots):

  ```
  <X-Lachesis-Timestamp>.<X-Lachesis-Delivery>.<X-Lachesis-Event>.<raw body>
  ```

  Recompute it, compare in constant time, reject a timestamp older than a few minutes and remember delivery ids for
  that long, so a replayed delivery is dropped. The delivery and event headers are signed, so a receiver can trust
  them.
- The URL may carry a token: it is never logged. Deliveries go through the egress guard. A receiver on a private
  network (for example `10.x`, `192.168.x`, `172.16-31.x`, a unique-local IPv6 address) works as it is: you chose the
  URL, so private ranges are allowed. Loopback, link-local (cloud metadata included) and the unspecified address are
  refused unless their network is in `LACHESIS_EGRESS_ALLOW`. Failed deliveries are retried three times and then
  audited (`plan.webhook`), repeated failures as one summary row per five minutes.

### 7.4b Monitoring: background probe, drift check and metrics

Three settings (Settings page, group Monitoring; each has an environment variable that locks it):

| Setting | Default | Meaning |
|---|---|---|
| Background probe interval (`LACHESIS_PROBE_INTERVAL_MINUTES`) | 5 minutes | Lachesis probes every server on this interval (read only, spread over the interval, four at a time at most, never while a change is being applied to that server). `0` turns it off; otherwise 5 minutes or more. A probe older than three intervals (a day when this is off) is shown as **Stale** ("Stale, last check failed" when the last result was a failure) instead of "Reachable". **A probe is a sign-in.** A server that refuses the sign-in (a rotated or disabled service account) is left alone from then on: it shows "Background checks paused: sign-in failed" until you change its credentials or a person probes it successfully, so a bad password is not retried every interval. A server that is down or failing otherwise is tried less often (the interval times 2, 4, 8, up to an hour) until it answers. Even so, many servers that share one directory account (the Windows adapter signs in with a domain account), probed on a short interval, can add up to a lockout: keep the interval long, or give each server its own account. |
| Scheduled drift check interval (`LACHESIS_DRIFT_CHECK_INTERVAL_MINUTES`) | `0` (off) | Compare failover pairs on this interval (5 minutes or more). Off by default so that upgrading does not start reading every pair and sending messages. A cycle compares at most 50 pairs, starting where the last one stopped (with more pairs, each is compared every ceil(pairs / 50) intervals), and ends after four fifths of the interval. A pair that goes out of sync, comes back, or cannot be compared is announced when the new state has held for two checks in a row and the pair was not announced in the last hour (a pair that flips every check sends nothing until it settles, and the message then says how many `flips` it went through). An announcement writes one audit row (`drift.state_changed`) and, if the approval webhook is set up (section 7.4a), sends one signed `drift.changed` message: `event`, `servers` (the two names), `state`, `previous`, `differences`, `flips` (when not 0) and a `link`. **It has no `plan_id`: a receiver must branch on `event`** (`plan.pending_approval`, `plan.rejected` or `drift.changed`). The first check of a pair only records its state, so a pair that is already drifted when you turn this on does not notify; and turning the webhook on later does not replay earlier changes. |
| Prometheus metrics (`LACHESIS_METRICS_ENABLED`, `LACHESIS_METRICS_TOKEN_FILE`) | off | `GET /metrics`. It answers 404 until enabled, and then needs the metrics token as a bearer token: set it on the Settings page (write-only), or point `LACHESIS_METRICS_TOKEN_FILE` at a chmod 600 file. **At least 32 characters either way** (`openssl rand -hex 32`); a shorter token in the file counts as no token and is logged once. Lachesis refuses to enable the endpoint on the page without a token; enabled from the environment without one it logs a warning at start and refuses every request. A rotated token file is picked up within about 10 seconds, no restart. An API token does not work there and the metrics token works nowhere else. |

With several instances of the app behind one database, only one of them runs the probe loop and the drift
check at a time (a PostgreSQL advisory lock), so the load on your servers does not grow with the number of
instances. A running cycle checks every few seconds, and before each probe, that its instance still leads; when the
lock moves, the old leader stops within seconds and another takes over within about 30 seconds. Requirements:

- Connect to PostgreSQL directly or through a proxy in **session** pooling mode. A transaction-pooling proxy
  (PgBouncer's `pool_mode = transaction`) breaks session advisory locks, the master-key lock that already protects
  key rotation included.
- Two Lachesis deployments must not share one database: the lock is database-wide, so only one of them would run
  its background checks.
- The leader keeps one database connection for as long as it runs, as the master-key lock does. The default
  pool (the larger of 4 and the number of CPUs) has room; if you set `pool_max_conns` in `DATABASE_URL`, keep it at
  6 or more.

Every instance serves `/metrics` and reports the same server and drift values (they come from the database); the
request counters are per instance, so scrape every instance, or sum over them.

Scrape it from Prometheus (the token is a placeholder; keep it in a file):

```yaml
scrape_configs:
  - job_name: lachesis
    scheme: https
    metrics_path: /metrics
    authorization:
      type: Bearer
      credentials_file: /etc/prometheus/lachesis-metrics-token   # chmod 600, the token you set in Lachesis
    scrape_interval: 60s
    static_configs:
      - targets: ["lachesis.example.com"]
```

Series (labels are only those shown; no addresses, user names or token ids): `lachesis_build_info{version,commit}`,
`lachesis_server_reachable{server}`, `lachesis_server_last_probe_age_seconds{server}`, `lachesis_server_probe_stale{server}`, `lachesis_server_background_paused{server}`,
`lachesis_plans{status}`, `lachesis_drift_pair_state{pair,state}`, `lachesis_drift_pair_differences{pair}`,
`lachesis_background_last_run_timestamp_seconds{loop}`, `lachesis_relay_slots_in_use{key_kind}`, `lachesis_relay_waiting{key_kind}`, `lachesis_relay_slot_limit`, `lachesis_http_requests_total{route,class}` and
`lachesis_http_request_duration_seconds{route,class}`. Server and pair labels are the server names you chose. A
useful alert: `lachesis_server_probe_stale == 1`, or `time() - lachesis_background_last_run_timestamp_seconds{loop="probe"} > 900`.
Only failed requests count against the per-address limit (20, then one every 3 seconds), so a client sharing the scraper's address cannot lock the scraper out; at most four scrapes run at once. Keep the scrape interval at 15 s or more.

### 7.5 Sessions

A session is a random 256-bit value in the cookie `__Host-lachesis_session` (`Secure`, `HttpOnly`,
`SameSite=Lax`, `Path=/`); only its SHA-256 is stored. It ends after 8 hours without a request or
24 hours after sign-in, whichever comes first, is replaced at every sign-in, and is deleted at
sign-out or when the account is disabled. Browsers only accept the `__Host-` prefix on `Secure`
cookies, so with a plain `http://` base URL (local trials) the cookie is named `lachesis_session`
without `Secure`; use `https://` for anything else.

State-changing requests made with a session must come from `LACHESIS_BASE_URL` (the `Origin`
header, or `Referer` when there is none) **and** carry the header `X-CSRF-Token` with the value
`GET /api/auth/me` returns. The check uses `LACHESIS_BASE_URL`, never the `Host` header, so the
proxy does not have to preserve `Host`.

### 7.6 API tokens

Create tokens under your account (single-sign-on users; local accounts only when single sign-on is
not configured, see 7.3): a required name, an expiry of 1 to
365 days, scopes `read`, `plan` and/or `apply` (limited by your role: viewers can only hold `read`),
and optionally a list of server ids the token is limited to. The token `lch_<id>_<secret>` is shown
**once**; Lachesis stores only a SHA-256 of the secret. Send it as `Authorization: Bearer <token>`;
requests made with a token are not subject to CSRF checks and ignore cookies. Name your client with
the `X-Client-Name` header (the `User-Agent` is used otherwise) to see it in the token's
"last used" line. A token stops working when it is revoked, expires, its owner is disabled, and
loses scopes the owner's role no longer allows.

## 9. Automated deploys

If a pipeline copies the compose files to the host before running compose, make sure it does **not**
overwrite or delete `.env` and `secrets/`: provision them on the host once, in advance, and
exclude them from the copy. A first deploy on a host without them fails at `docker compose up`.

## 8. Database roles

The server must not be able to rewrite its own audit log, so it does not own the database objects.
Two roles are used:

- the **owner** (`POSTGRES_USER`, `lachesis`) applies the migrations. Only the one-shot `migrate`
  container in `compose.yaml` holds its password;
- the **application role** (`lachesis_app`) is what the server connects as (`DATABASE_URL`). It can
  read and write every table and use the sequences, except that `audit_log` is `SELECT, INSERT` only
  and `schema_migrations` is `SELECT` only. It owns nothing, so it cannot update, delete or truncate
  audit records, drop or disable their trigger, replace the trigger function, or change the schema.

`lachesis migrate` applies pending migrations and then, when `LACHESIS_DB_APP_ROLE` is set, creates the
application role if it does not exist (from `LACHESIS_DB_APP_PASSWORD`, at least 16 characters; an
existing role keeps its password) and (re)applies its grants. The grants are idempotent and cover tables
that later migrations add, so it runs on every start. `docker compose up` does all of this: the `app`
service starts after `migrate` has completed. To upgrade an installation that ran as a single role, set
`LACHESIS_DB_APP_PASSWORD` in `.env` and run `docker compose pull && docker compose up -d`; no manual SQL is needed.

**Recommended: run `lachesis migrate` as its own step** (a one-shot container, as `compose.yaml` does, or
an init step of your service manager) with the owner's connection string in `DATABASE_URL`, and start the
server with only the application role's `DATABASE_URL`. The owner's credential then never exists in the
server's environment.

`lachesis serve` also accepts `MIGRATE_DATABASE_URL` (the owner) alongside `DATABASE_URL` (the application
role): it migrates with the first, connects with the second, and, with `LACHESIS_DB_APP_ROLE` set, grants
the role too. That works, but it leaves `MIGRATE_DATABASE_URL` in the server's environment, where a
compromised server could read it and rewrite the audit log, so `serve` logs a **warning** at every start
when it is set. Use it for convenience on a trial, not in production. With only `DATABASE_URL` set, one
role does everything and the audit log is only as tamper-resistant as that role: acceptable for trials, not
for production.

Superusers and table owners can always disable triggers. Keep the owner's password out of the server's
reach, and ship audit records off the host (a SIEM) if you need protection against the database
administrator.

### Audit retention

The application role can append to `audit_log` but never delete from it, so pruning is the owner's job.
`LACHESIS_AUDIT_RETENTION_DAYS` (default **365**; `0` keeps every row forever; otherwise 7 or more) says how
long to keep rows. What happens, and what to do:

1. **Automatically at every deploy.** The one-shot `migrate` container (the owner) prunes rows older than the
   retention after applying migrations and the grants. A prune failure is logged as a warning and does not stop
   the server from starting. Set `LACHESIS_AUDIT_RETENTION_DAYS` in `.env` (which locks it on the Settings page; unset, the value saved there is used; the compose file passes it to
   `migrate` and `audit-prune`).
2. **On a schedule.** A server that is rarely redeployed needs the same run on a timer. Add to cron or a systemd
   timer (daily is plenty):

       docker compose --profile maintenance run --rm audit-prune

   Add `--days 400` to override the setting once, or `--dry-run` to count what would go. Outside compose:
   `lachesis audit prune`, with the owner's connection string in `MIGRATE_DATABASE_URL` (or in `DATABASE_URL`);
   it is refused for the application role.
3. **What it leaves behind.** Every batch (5000 rows) writes an `audit.prune` row (actor `system / retention`)
   with the number of rows pruned, the cutoff, the first and last row id and the oldest and newest time removed,
   in the same transaction as the delete. These rows are never pruned. The append-only triggers stay enabled; the
   prune is the `audit_log_prune` database function, executable only by the owner. It refuses a cutoff
   younger than 7 days.
4. **Keeping older rows.** Pruning deletes. If you need the history, copy it out first as the owner, for example
   `pg_dump -t audit_log` or `COPY (SELECT * FROM audit_log WHERE at < now() - interval '365 days') TO ...`, or ship
   the rows to a SIEM, or set retention to `0` and size the disk for it.
5. **Check it.** `SELECT at, "after" FROM audit_log WHERE action = 'audit.prune' ORDER BY id DESC LIMIT 5;`
   shows the last runs. Large first runs can take a while. Each batch takes a table lock on `audit_log` for a moment. If a
   long transaction that wrote audit rows is open, the prune gives up after one second and tries again (up to six
   times), so an audit insert waits about a second at most, not for the whole prune; a run that still cannot get
   the lock fails with an error and is simply run again later.

Rejected API tokens appear as one `token.rejected` row per token (or `lch` prefix for unknown ones) and reason per
5-minute window, with `count`, `first_at` and `last_at`, about six minutes after the window ends. The per-address
limit on requests with an `Authorization` header is `LACHESIS_BEARER_RATE_IP` (default 600 a minute; an IPv6 client
counts by its /64). **Behind a reverse proxy, set `TRUST_PROXY`**: without it every client arrives from the proxy's
address, shares one budget, and a single stream of junk requests can answer everyone 429. The first rejection of a
token (or of the unknown-token prefix) per reason and window is also written to the server log as a `Warn` line.

If the database session that holds the master-key lock ends (database restart, killed connection), the server
logs `the master-key lock was lost`, drains and exits with status 1, and `restart: unless-stopped` starts it again.

### Secret references

A credential can be stored as a reference instead of a value: `env://NAME` or `file:///path`, resolved
each time an adapter session opens and never stored. References are **default-deny**, because otherwise
an administrator could point one at `/etc/passwd` or `$PATH` and have it sent to a server they control:

- `file://` resolves only under the directories in `LACHESIS_SECRET_REF_DIRS` (colon separated, absolute).
  Unset, file references are disabled. Use a **dedicated directory** that holds only the files meant to
  be referenced (for example `/run/secrets/lachesis-refs`), not a general one such as `/run/secrets`,
  `/etc` or a home directory: every readable file under a listed directory can be turned into a credential. The path is checked when the reference is saved and again, on the
  real path of the opened file, each time it is resolved. The master key file, the OIDC client secret file
  and anything under `/proc`, `/sys` and `/dev` can never be referenced.
- `env://` resolves only for names starting with `LACHESIS_SECRET_REF_ENV_PREFIX` (default
  `LACHESIS_REF_`). Lachesis's own settings (`DATABASE_URL`, `LACHESIS_MASTER_KEY`, ...) can never be
  referenced.

