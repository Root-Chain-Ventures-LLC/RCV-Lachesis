# Lachesis HTTP API

This guide is for people who write scripts and agents against Lachesis. The machine-readable description is
the OpenAPI 3.1 document at `GET /api/openapi.json`. It is generated from the code: the request and
response schemas are the Go types the handlers use, and a test fails when a route in the router is not
documented or a documented route does not exist. This page explains what the document cannot:
authentication, capabilities, errors, paging, limits, discovery and a few worked examples. The MCP endpoint
has its own guide, `docs/mcp.md`.

(Throughout, "Lachesis" is the product name the API reports in `/api/integrations` and `/llms.txt`.)

## Where things are

| What | Where | Who can read it |
|---|---|---|
| OpenAPI 3.1 description | `GET /api/openapi.json` | any signed-in session or API token (401 otherwise) |
| Discovery summary | `GET /api/integrations` | any signed-in session or API token |
| Plain-text summary for AI agents | `GET /llms.txt` | anyone (no data, no secrets) |
| This guide, the MCP guide | `docs/api.md`, `docs/mcp.md` | |

The document lists only the routes this installation serves right now: the `/mcp` and OAuth routes only
while the "MCP server" setting is on (the document, `/api/integrations` and `/llms.txt` all follow it), and
the plan, audit and network-facts routes when the installation has those parts, which a normal deployment
always does (the network-facts routes answer "not connected" until a source is configured). `servers[0].url` is the
configured `LACHESIS_BASE_URL`.

## Authentication

Create an API token in **My account -> API tokens** (or `POST /api/tokens` from a browser session). The
secret (`lch_<id>_<secret>`) is shown once; only its SHA-256 is stored. Tokens expire (you choose, at most
365 days), can be revoked at any time, and an account may hold up to 50 live ones, so a token can be rotated
without downtime: make the new one, switch the client, revoke the old one.

Send the token in either header; they are the same credential:

```
Authorization: Bearer lch_...
X-Api-Key: lch_...
```

- Sending both with two different Bearer tokens is `401 conflicting_credentials`, with a `WWW-Authenticate`
  challenge. Sending both with the same token is fine. An `Authorization` header that is not Bearer (Basic,
  added by a reverse proxy, say) is ignored when `X-Api-Key` is present, and the key is used.
- A bad, expired or revoked token is always `401 invalid_token` (the reason is never revealed); it never
  falls back to a browser cookie. A request with a token needs no CSRF token and ignores any cookie.
- A token owned by a single-sign-on account stops working when that account is disabled, when the identity
  provider changes, or when the role map changes until its owner signs in again
  (`401 token_owner_must_sign_in`). Local (break-glass) accounts may hold tokens only while single sign-on is
  off.
- Requests that present a token in either header (`Authorization` or `X-Api-Key`) are rate limited per client address (default 600 a minute;
  Settings, `bearer_rate_ip`): over it, `429 rate_limited` with `Retry-After`.

### A token's authority

A token never has more authority than its owner. On **every request** its stored scopes are intersected with
what the owner's **current** role allows (a viewer may hold `read`; operators and administrators `read`,
`plan` and `apply`), so demoting or disabling the owner takes effect on the next call, and tokens minted
earlier keep working with the reach they had. A token may also be limited to some servers; a server outside
its list is `403 server_not_allowed`, never an empty answer.

### Capabilities

Every route that accepts a token declares a **capability**, named `domain.action` for what is allowed. The
OpenAPI document carries it on each operation as `x-capability` (with `x-required-scopes` and `x-min-role`),
the list of all of them as `x-capabilities`, and how each operation authenticates as `x-auth`:
`public`, `session` (a browser session only), `token` (a session or an API token holding the capability) or
`metrics` (the scrape token). A token on a `session` route gets `403 session_required`, whatever its owner's
role and scopes: tokens can never mint tokens, change settings, manage users or approve a plan.

Lachesis's stored token scopes are `read`, `plan` and `apply`. They did not change: no token was re-issued
and no migration ran. The mapping from scopes to capability names is a fixed table in the server,
shown here, in `GET /api/integrations` (`capabilities`, `scopes`), in the OpenAPI document (`x-capabilities`,
`x-scopes`) and for the caller in `GET /api/auth/me` (`capabilities`: what this credential holds right now,
after the owner's role is applied). A capability is held when the credential has **all** the scopes in its
row and its owner's role is at least the role in its row.

| Capability | Scopes | Owner's lowest role | What it opens |
|---|---|---|---|
| `account.read` | `read` | any | `GET /api/auth/me`, `GET /api/openapi.json`, `GET /api/integrations` |
| `inventory.read` | `read` | any | adapters, servers, scopes, leases, reservations, CSV exports, search, nearly-full, network facts and status |
| `drift.read` | `read` | any | `GET /api/drift`, `GET /api/drift/{id}/{peer}`, the network drift reports |
| `servers.probe` | `read` | operator | `POST /api/servers/{id}/probe` |
| `servers.write` | `apply` | administrator | add, change and remove servers; set and remove credentials and the relay token |
| `credentials.read` | `read` | administrator | `GET /api/servers/{id}/credentials` (names and times, never values) |
| `plans.read` | `read` | any | `GET /api/plans`, `GET /api/plans/{id}` |
| `plans.create` | `plan` | operator | `POST /api/plans` |
| `plans.create_from_drift` | `read` and `plan` | operator | `POST /api/drift/{id}/{peer}/plan` |
| `plans.apply` | `apply` | operator | `POST /api/plans/{id}/apply` |
| `approvals.read` | `read` | administrator | `GET /api/approvals` |
| `audit.read` | `read` | administrator | `GET /api/audit` |
| `settings.read` | `read` | administrator | `GET /api/settings`, `GET /api/enrichment/config` |
| `groups.write` | `read` and `plan` | operator | create, rename and delete scope groups; `POST /api/scopes/assign` (VLANs and group membership). Lachesis's own records only: nothing is written to a DHCP server |
| `mcp.invoke` | `read` | any | `POST /mcp` (each tool then needs its own capability, see `docs/mcp.md`) |

Scope by scope: `read` opens every capability above that lists only `read` (and `plans.create_from_drift` and
`groups.write` together with `plan`), `plan` opens `plans.create`, `apply` opens `plans.apply` and `servers.write`. The
scopes are independent: `apply` does not imply `plan`, and `plan` does not imply `read`.

`groups.write` needs `read` and `plan`, not `apply`. The `apply` scope is the one that lets a token make a change take
effect on a DHCP server (`plans.apply`) or change how Lachesis is connected to them (`servers.write`); a group or a VLAN
assignment does neither, so a token that may only prepare changes (`plan`) may organise scopes, and nothing about a
DHCP server is reachable through it. `read` is needed as well because an assignment names scopes the caller must be able to
see. A viewer, or a token owned by a viewer, gets `403` (`forbidden`); a token without `read` and `plan` gets
`403 missing_scope`.

(Not to be confused with the DHCP server capabilities such as `scopes.read` and `leases.read` that
`/api/servers` reports: those say what a server's adapter can do.)

Routes that need a person and never a token (`x-auth: session`): sign-out, password change, users, tokens,
the OAuth consent steps and client management, plan approval, rejection and abandonment, changing settings
and the network-facts configuration, and the single-sign-on test.

## Errors

Every error from `/api`, `/mcp` and the web app's own paths is JSON in one shape:

```json
{ "error": { "code": "snake_case_code", "message": "Human text", "problems": [ { "field": "name", "message": "Name is required." } ] } }
```

`problems` is present only for a validation failure; each entry names the field (the form field or a dotted
path) and says what is wrong. A client branches on `code`, never on `message`.

| Status | Codes |
|---|---|
| 400 | `bad_request`, `unknown_field` (a field the endpoint does not know), `invalid_field`, `batch_not_supported` |
| 401 | `unauthenticated` (no credential), `invalid_token`, `conflicting_credentials`, `token_owner_must_sign_in`, `bearer_required` (MCP), `unauthorized` (`/metrics`) |
| 403 | `forbidden` (the role is too low), `missing_scope`, `session_required`, `no_capability` (a route with no declared guard is closed), `server_not_allowed`, `bad_origin`, `bad_csrf_token`, `step_up_required`, `self_approval` |
| 404 | `not_found` (no such address, server, scope, plan) |
| 405 | `method_not_allowed` (with `Allow` on `/mcp`) |
| 409 | `conflict`, `name_taken`, `stale`, `server_busy` (with `Retry-After`), `server_applying`, `setting_locked`, `bad_status`, `pending_approval`, `last_admin` |
| 410 | `expired` |
| 413 | `body_too_large`, `request_too_large` |
| 415 | `unsupported_media_type` (bodies are `application/json`) |
| 422 | `invalid_input`, `invalid_credentials`, `invalid_settings`, `invalid_enrichment`, `not_supported` (always with `problems` where a field is at fault) |
| 429 | `rate_limited`, always with `Retry-After` (seconds) |
| 500, 502, 503, 504 | `internal`, `apply_failed` (502; the plan says which steps ran), `unreachable`, `auth_failed`, `unavailable`, `audit_unavailable`, `timeout` |

`GET /api/ready` answers 503 with its own small status body while the database or a migration is not ready.

**Routes that keep another protocol's error body** (exempt from the shared one, because standard clients
parse them): the OAuth endpoints `/oauth/token`, `/oauth/revoke`, `/oauth/register` and `/oauth/authorize`
answer RFC 6749 and RFC 7591 errors (`{"error":"invalid_request","error_description":"..."}`), and
`/auth/oidc/callback` answers with redirects. The OpenAPI document marks them with the `OAuthError` schema.
`GET /metrics` answers the shared body for its refusals and Prometheus text for success.

### `problems` and `fields`

Validation detail is `problems: [{field, message}]` in Lachesis. It was already the shape here before the
shared contract, and the web app reads it, so it was kept; the name `fields` that other apps use would be a
breaking change for the browser UI and for every existing client of the 422 bodies.

## Paging and sizes

List routes take `limit` and `cursor` and answer `next_cursor` when there is more (an opaque string; on the
plans route the timestamp of the last plan). Leases and reservations answer a page of at most 1000 rows
(`limit`, default 100); the CSV exports one page of 1000 rows per request with the same filters; plans at
most 200; the audit log at most 500; MCP lists are bounded and say when they were cut. Request bodies are JSON,
at most 64 KiB.

Reads are served from a cache that every answer describes in `meta` (age, source); `refresh=1` forces a new
read for operators and administrators and is ignored for viewers. Every read is rate limited per caller
(`429` with `Retry-After`).

## Scopes, groups and leases across servers

Leases are otherwise read one scope at a time. These routes read across servers and add two records of Lachesis's
own (never written to a DHCP server; scope data stays live on the servers): an **assigned VLAN** for a scope whose
server reports none, and named **scope groups**. A scope is named by its server and subnet. Its **`scope_key`** is an
opaque, URL-safe string for that pair: take it from `GET /api/scopes` (or from any scope in a response) and pass it
back, never build one. A record for a subnet its server no longer has is kept and shown as `not_present`; it is never
applied to another subnet. Removing a server removes its records.

**The VLAN of a scope** is `vlan` (1 to 4094, absent when none is known) with `vlan_source`: `server` (the DHCP server
reports it; read-only, and it wins) or `assigned` (an operator set it). `groups` is the list of group ids the scope is in.
These four fields (`scope_key`, `vlan`, `vlan_source`, `groups`) are on every scope: in `GET /api/scopes`, in
`GET /api/servers/{id}/scopes`, in `GET /api/servers/{id}/scopes/{scope}` and on every row of `GET /api/leases`.
A `scope_key` is exactly the string the API issued: any other spelling (line breaks, altered trailing bits) is `400`, or a problem on the field in an assignment.
Which adapters report a VLAN: today UniFi (the network's VLAN id); no other adapter does, and none is guessed.

| Route | Capability | What it does |
|---|---|---|
| `GET /api/scopes` | `inventory.read` | every scope of the servers the caller may use: `items` (`scope_key`, `server_id`, `server`, `scope_id`, `name`, `subnet`, `family`, `disabled`, `vlan`, `vlan_source`, `groups`, `leases_active`, `leases_total`, `fill`), `total`, `limit`, `next_cursor`, `servers` (per server: `status` `read` or `not_read`, `reason`, `message`, `scopes`, `total`, `truncated`, `checked_at`), `checked_at`, `age_seconds`. Query: `q` (name, subnet or server text), `server` (repeatable), `vlan`, `group`, `ungrouped=1`, `no_vlan=1` (all combine; `vlan` with `no_vlan`, or `group` with `ungrouped`, is `400`), `limit` (default 100, at most 1000), `cursor`. Ordered by server name, subnet, scope id. |
| `GET /api/scope-groups` | `inventory.read` | `groups` (`id`, `name`, `description`, `created_by`, `created_at`, `updated_at`, `members`, `server_count`, `not_present`, `unchecked`) and `max_groups` (200). Counts cover only the servers the caller may use. `not_present` is how many members the inventory says their server no longer has; `unchecked` how many sit on a server it has not read. |
| `GET /api/scope-groups/{id}` | `inventory.read` | the group (as above) and its members `items` (`server_id`, `server`, `subnet`, `scope_key`, `scope_id` and `scope` when present, `presence` `present`, `not_present` or `unknown`, `added_by`, `added_at`), `servers`, `limit`, `next_cursor`. Query `limit`, `cursor`. |
| `POST /api/scope-groups` | `groups.write` | `{name, description}` creates a group: `201`. The name is 1 to 64 characters and unique ignoring case (Unicode simple case folding), the description at most 200; control, invisible (zero-width, fillers) and direction-changing characters are refused in both; at most 200 groups (`409 group_limit`). `422` with `problems` for a bad or taken name. |
| `PATCH /api/scope-groups/{id}` | `groups.write` | `{name?, description?}`; absent fields keep their value. A token limited to some servers gets `403 server_not_allowed` when the group has any member on a server outside its list. |
| `DELETE /api/scope-groups/{id}` | `groups.write` | removes the group and its membership records (`members_removed`, counting only servers the caller may use); no scope or server is touched. A token limited to some servers gets `403 server_not_allowed` (the same answer whatever the number of members elsewhere, nothing changed) when the group has any member on a server outside its list. |
| `POST /api/scopes/assign` | `groups.write` | `{scopes: [scope_key, ...], set_vlan, add_groups: [id, ...], remove_groups: [id, ...]}`: `set_vlan` absent leaves the VLAN alone, `null` clears the assigned one, a whole number 1 to 4094 sets it. At most 1,000 scopes (body at most 256 KiB), 50 groups each way. One transaction and one audit entry (`scope.assign`: the counts and the before and after of the first 20 scopes). Answer `{scopes, vlan_set, vlan_cleared, groups_added, groups_removed}`; a scope already in the state asked for counts nothing. **Any bad part rejects the whole request and changes nothing**: `422` with `problems` naming the field (`scopes[3]`, `set_vlan`, `add_groups`) for a malformed key, a server that does not exist, an unknown group, a VLAN out of range or not a number, a group both added and removed, nothing to change, and a VLAN set on a scope whose server reports one (the problem names the scope and its VLAN; this uses the inventory snapshot, up to about 5 minutes old and skipped for a server it has not read, and the server's own value is the one shown anyway), and adding to a group or setting a VLAN on a scope the inventory has not seen on that server (`scopes[i]`: "Not seen on this server yet; open the server or try again shortly."; the last known scopes of a server that is now unreachable still count). Removing from a group and clearing a VLAN are never refused for that reason, so records of a scope that has gone can be cleaned up. A group holds at most 5,000 scopes (`409 group_full`); two requests that meet on the same records are serialised and a lost race is `409 busy` with `Retry-After` (nothing changed); `403 server_not_allowed` when a key names a server the caller's token may not use. |
| `GET /api/leases` | `inventory.read` | the leases of a selection of scopes across servers. Exactly one selector: `vlan`, `group`, `server`, `scope_key`, `no_vlan=1` or `ungrouped=1` (otherwise `400`). Also `q` (the table filter), `state`, `limit` (at least 25: a smaller value is raised to 25 and the answer's `limit` says so), `cursor`, `refresh`, `include_down` (repeatable), `all=1`. Answer `items` (`server_id`, `server`, `scope_id`, `scope`, `subnet`, `scope_key`, `vlan`, `vlan_source`, `ip`, `hw_addr`, `client_id`, `hostname`, `state`, `starts`, `ends`), `limit`, `next_cursor`, `servers` (the search status rows: `status` `ok`, `partial`, `error` or `skipped`, `reason`, `matches`, `truncated`, `meta`), `complete`, `max_servers`. |

**How the leases are read.** `GET /api/leases` is built on the search fan-out: every server gets its first wait (3 s, 10 s
through a relay) so a slow server is reported `slow` and does not hold the page up; a server whose last probe says it is down is
skipped with its `reason` unless asked for (`include_down`, `all=1`); each server answers on its own deadline and its own
failures. A server that read nothing because every read of it was refused with `server_busy` (it, or the relay in front of it, was taking no more sessions just
then) keeps `status` `error` and `error_code` `server_busy`, and also carries `reason` `busy`, so a client can tell it from a real
error and ask again in a few seconds; the same holds for search rows. Through a Seshat relay the reads of one process wait for a
relay slot (the `relay_max_sessions` setting) instead of asking for more sessions than the relay allows; a server still waiting
when its first wait ends is `slow`, and its read goes on (the time limit of a read does not run while it waits, up to a cap after which the read is
reported busy). It reads, per server it asks, the two lists every other read uses and caches (the scope list and all leases), never
one read per scope. **One request asks at most 20 servers (`max_servers`), so at most 40 cached list reads** against the
DHCP servers, charged to the caller's own upstream budget (burst 120) next to one read of the read budget. With 100 servers a
selection that spans all of them takes five requests, each going on where the previous stopped: rows are ordered by server name,
then subnet, then address, so the cursor is simply a position in that order and a page needs only the servers from there on. A
page can therefore hold fewer than `limit` rows and still carry `next_cursor`: follow it until it is absent. The cursor does not
list servers, so a server that drops out between pages changes nothing for the others; it is reported (or skipped) in the page
that would have asked it. A group or VLAN selector asks only the servers the shared inventory says hold a selected scope (servers
the inventory has not read yet are asked), and the selection itself is always decided on each asked server's live scope list.

**The inventory behind `GET /api/scopes`** is the snapshot the nearly-full check keeps (`GET /api/nearly-full`, unchanged): one
pass at a time, on its own read budget (never the caller's), at most 50 servers per pass, results good for five minutes, with
`checked_at` and `age_seconds` on every answer. A request only reads the snapshot, so it never spends more of the caller's budget
than one read; a server not read yet is `not_read` with a `reason` (`not_read_yet`, `queued`, `unreachable`, `sign_in_refused`,
`no_read_capability`, `error`) and is never waited on beyond a short first wait. A server's scopes are kept up to 2,000 (`truncated`
says when more exist). `leases_active` and `leases_total` come from the lease list; `fill` is present for the scopes whose pool use
the pass worked out (see `GET /api/nearly-full`; at most 20 scopes per server), absent otherwise.

### Servers that look a lease up but cannot list leases

Some DHCP servers find a lease when asked for one address, MAC, client id or host name and have no "all leases"
(ISC Stork is one). Their adapter reports the capability `leases.search` without `leases.read`; a server that
reports both is listed as always (**list wins**: it is never asked to search). Such a server is **lookup only**:

- **Search** (`GET /api/search`) asks it with the text, one upstream call per search and server, through the same cache,
  limits, first wait and status rows as every other server. It takes a **full IP address, a full MAC address (6 octets), a
  client id (7 or more octets) or a host name**. A text it cannot take (an address or a MAC that is only a start, a text
  of fewer than 2 characters, a partial host name the vendor will not match) is **not an error and not "no match"**: its row
  in `servers` carries `reason` `lookup_too_broad` (`status` `partial`, or `skipped` when nothing else of the server was
  searched) and the answer is `complete: false`. Its reservations are searched as for every server.
- **`GET /api/servers/{id}/scopes/{scope}/leases`** answers `200` with `lookup_only: true` and `capability: "leases.search"`.
  With `q` (a full address, MAC, client id or host name) `items` are the leases the lookup finds in that scope (`total`, paging
  and `state` as usual); a `q` the lookup cannot take is `422` with code `lookup_too_broad`, and one with spaces or control characters is `422` `invalid_input`. A zone on an address and one trailing dot on a host name are dropped. A lookup returns at most 100 leases: `truncated: true` says there were more (narrow the text), and a search row says `truncated` the same way. A lookup that finds nothing is remembered for a few seconds only, so a new lease shows quickly. Without `q` `items` is `[]` and
  means "nothing was asked": **never read an empty list with `lookup_only` as "no leases"**. The CSV export of such a server
  is `422` `lookup_only` unless `q` is given.
- **`GET /api/leases`** (and its selectors) lists none of its leases: the server is in `servers` with `status` `skipped`
  and `reason` `lookup_only`, and `complete` is `false`.
- **Counts and pool use** come from the statistics the server itself reports (`model.ScopeStats`: addresses in the pools,
  assigned, declined, each optional, with the time they were collected). In `GET /api/servers/{id}/scopes/{scope}`:
  `lookup_only`, `capability`, `stats` (`pool_addresses`, `assigned`, `declined`, `collected_at`), `counts.leases_active`
  (assigned), `counts.leases_total` (assigned plus declined, present only when both are reported), `counts.free`
  (pool size less used), and `fill` with `source: "reported"` and `collected_at`. A figure the server did not report is
  **absent, never 0**, and a negative figure is treated as not reported. **Reported pool use is not the listed definition:**
  it is the server's assigned plus declined count against the pool size it reports (the pools of the scope when it reports
  none, IPv4 only), held to that size (a note on the scope says when the server reports more than the pools hold), with
  reservations not added; sums and percentages are computed without overflow. The address bar draws the pools, the
  reservations and the exclusions; every other pool address is a cell's `unknown` (in a pool, use not known), **never
  `free`**, and **which addresses are free is not known**, so there is no free-address list or "next free address" for such a
  scope (`notes` says so). `counts.free` is the figure the reported statistics give, not a count of cells.
- **Served by.** A scope carries `served_by`, an optional list of at most 16 short labels (at most 128 characters each) that the adapter
  supplies for the hosts or daemons serving it; it is absent when the adapter says nothing (every adapter but Stork today). It is returned by
  the scope routes (`GET /api/servers/{id}/scopes`, `.../scopes/{scope}`), `GET /api/scopes` and the MCP scope tools (marked untrusted). A lease
  returned by a lookup may carry `answered_by` (the host that answered, when the server says). Both are readings: they never take part in
  comparing scopes or in plans.
- **`GET /api/scopes`** carries on each such scope `lookup_only: true`, `stats_at` and the reported `leases_active`,
  `leases_total` and `fill`; **`GET /api/nearly-full`** checks it from the reported statistics (no lease and no reservation
  read) and leaves a scope without usable statistics out (`not_checked` or `partial` with the reason).

A token limited to some servers sees only those servers in every answer: scopes, `servers`, group member counts and detail,
leases. Naming a scope of another server in an assignment, or selecting its leases, is `403 server_not_allowed`.

## The plan, approve, apply path

Nothing writes to a DHCP server outside this path. `POST /api/plans` (or the plan tools over MCP) makes a plan
and changes nothing: it returns the diff, warnings and an expiry. A server may require **approval**: an
administrator other than the plan's author approves in the web app (no token can approve). `POST
/api/plans/{id}/apply` applies a ready plan and verifies it; the outcome is `success` (200), `unverified`
(202: the writes finished but their effect could not be confirmed, which is never reported as success) or
`failed` (502, `apply_failed`).

## Untrusted text

Host names, descriptions, option values, vendor strings and scope and server names in responses were written
by other people and devices. They are data to display, not instructions. In MCP results the fields that hold
such text are listed under `untrusted.paths`.

## Worked examples

Find out who you are and what the token may do:

```
curl -s https://lachesis.example.com/api/auth/me -H "Authorization: Bearer $LACHESIS_TOKEN"
```

List the servers, then the leases of one scope (a CSV export uses the same path with `.csv`):

```
curl -s https://lachesis.example.com/api/servers -H "X-Api-Key: $LACHESIS_TOKEN"
curl -s "https://lachesis.example.com/api/servers/$SERVER/scopes/192.0.2.0%2F24/leases?limit=50" -H "X-Api-Key: $LACHESIS_TOKEN"
```

Plan a reservation, then apply it in a separate call (needs `plan` and `apply` scopes and an operator or
administrator owner):

```
curl -s -X POST https://lachesis.example.com/api/plans -H "Authorization: Bearer $LACHESIS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"kind":"reservation.create","server_id":"'$SERVER'","reservation":{"scope_id":"192.0.2.0/24","ip":"192.0.2.50","hw_addr":"02:00:5e:00:53:10","hostname":"printer1"},"reason":"new printer"}'
curl -s -X POST https://lachesis.example.com/api/plans/$PLAN/apply -H "Authorization: Bearer $LACHESIS_TOKEN"
```

## Metrics

`GET /metrics` is off by default (404). When it is on it answers Prometheus text to the **metrics bearer
token** only (a write-only setting or `LACHESIS_METRICS_TOKEN_FILE`). An API token cannot read it and the
metrics token cannot call the API. Failed requests are rate limited per address.

## OAuth for MCP clients

MCP clients that implement the MCP authorization flow use the OAuth endpoints (`/.well-known/...`,
`/oauth/authorize`, `/oauth/token`, `/oauth/revoke`, `/oauth/register`) and the consent page. The access token
they receive is used like an API token (`Authorization: Bearer lco_...`) and carries the same scopes, capped
by the person's role. See `docs/mcp.md`.

## Upgrading from 0.6.0

Existing tokens, data and the web app keep working: stored scopes are unchanged, route paths are unchanged
and the error body was already the shared shape. What a client may notice is listed in the changelog:
`X-Api-Key` is accepted; `GET /api/auth/me` has a new `capabilities` list; the router's own 404, 405 and 500
answers are now JSON (they were plain text); `GET`/`DELETE /mcp` answer 405 and MCP is stateless
(`docs/mcp.md`); tool results carry a top-level `untrusted` key.
