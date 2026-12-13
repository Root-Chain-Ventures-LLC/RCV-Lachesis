# ISC Stork adapter (Kea, read-only)

ISC Stork is a monitoring server for Kea DHCP. This adapter shows the Kea DHCPv4 servers that **one Stork server** manages, without
Lachesis talking to Kea: only Stork's address, port and an account on Stork are needed. Vendor id `stork`. **Read-only: there is no
write capability of any kind**, so every plan against such a server is refused as not supported. IPv4 only in this version.

**Tested:** Stork **1.9.0** (with Kea 2.2.1) and Stork **2.6.0** (with Kea 3.2.1), each against a simulator seeded with three subnets (two in one
shared network), four reservations and twelve leases. Other versions from 1.8 on use the same read API (the API definitions of 1.8, 1.9, 1.10, 1.12,
1.19, 2.0, 2.2 and 2.3 were compared); a version outside 1.8 to 2.6 is a probe **warning**, never a refusal. **Not tested:** a Stork with a high
availability pair of Kea servers (HA state is read loosely and was never seen with real data), several machines, DHCPv6, a hosts database
(`host_cmds`), a Stork behind a reverse proxy.

## What is shown, and what is not

| Lachesis | From Stork |
|---|---|
| Scope | An IPv4 subnet. The scope id is Stork's subnet id. A subnet served by several Kea daemons is **one** scope. |
| Scope name | The subnet's shared network, when it has one |
| Pools | Every pool of the subnet (union of all daemons, duplicates dropped) |
| Lease time and options | The Kea configuration of the daemon that serves the subnet: `valid-lifetime` (the subnet's, else the shared network's, else the global one) and the subnet's `option-data` |
| Pool use (`Stats`) | Kea's statistics as Stork collects them: addresses in the pools, addresses assigned (declined ones **not** included), addresses declined, and when Stork collected them |
| Reservations | Stork hosts of the subnet that have an identifier `hw-address`, `client-id` or `duid` and an IPv4 address reservation |
| Leases | **Lookup only** (see below). There is no list of leases. |
| Which daemons serve a scope | `ServedBy` (`served_by`): one label per serving Kea daemon, `host (daemon, Kea version)` such as `kea1 (dhcp4, Kea 3.2.1)`; parts Stork does not give are left out. Stork 1.9 names the machine in the subnet (`machineHostname`, else `machineAddress`); Stork 2.5 and later nest daemons under machines, so the host comes from the machine (`hostname`, else the daemons' `machineLabel`, else its address) and the daemon from `daemonId`. When the machines cannot be read the label falls back to Stork's own daemon label or app name. Cleaned like all server text, at most 16 labels per scope, shown on the scope page, the server page and the Organise scopes list. The daemon ids and Kea subnet ids stay in the vendor facts. |

Not shown: leases as a list, DHCPv6, subnet options inherited from the shared network or the global level (only the subnet's own `option-data`),
pool-level options, reservations by `flex-id` or another identifier (left out, and counted in the probe), reservation options, Stork's own
utilisation figure, and HA state beyond the probe's text.

### Lease lookup

`GET /api/leases?text=` is a live question that Stork passes to the Kea servers. It matches **only** an exact address, a MAC address
(colon form, upper case or bare hex), a client id, or a **full** host name. A partial value (`lease-1`, `192.0.2`, `02:00:5e`, `example.com`) is
answered **200 with no items**, which would read as "no such lease". Lachesis therefore refuses a host name that cannot be a full name (shorter
than 3 characters, or without a dot) as *too broad* **without calling Stork**; the Leases page shows "Stork finds a lease by its full host name,
address or MAC". An address, MAC or client id is sent as typed in canonical form (MAC lower case with colons; a client id as lower case hex with
colons). A lease is assigned to the scope whose subnet contains its address; a lease in no listed subnet is dropped. Kea's state 0 is `active`,
1 `declined`, 2 `expired`; a state Kea does not define is shown as `expired` (the raw value is kept in the vendor facts and counted); the lease ends at `cltt + valid lifetime`, and has no end when the lifetime is missing, 0 or Kea's infinite `0xFFFFFFFF`.
When Stork says which Kea answered (Stork 2.x: `daemonId`, `daemonLabel`; Stork 1.x: `appId`, `appName`) the lease carries `answered_by`, labelled like a served-by label; the lookup table then shows an "Answered by" column. Without that the field is absent.

### Pool use: assigned versus declined

Kea's own counters include declined addresses in `assigned-addresses` (the Kea manual: the server does not decrease it on a DHCPDECLINE; checked on
Kea 2.2.1 and 3.2.1 by declining a lease and reading `statistic-get-all`). What Stork shows depends on which Kea command it used to collect:

| Stork | Collects with (inferred from the members and values it shows) | `assigned-addresses` | Verified |
|---|---|---|---|
| 2.6 (any Kea) | `statistic-get-all` (statistics carry `reclaimed-*` members) | includes declined | Kea 3.2.1 |
| 1.9 with the `stat_cmds` hook | `stat-lease4-get` (four members only) | **excludes** declined on Kea 2.2.1 (assigned 3, declined 1 where the counters said 4 and 1) | Kea 2.2.1 |
| the same shape from Kea 3.x | `stat-lease4-get` | includes declined | Kea 3.2.1 |

Lachesis reports `Assigned` without declined addresses, by this rule:

| The statistics carry | Kea version of the serving daemon | Declined addresses are in `assigned-addresses` | `Assigned` is |
|---|---|---|---|
| `reclaimed-*` members | any | yes | assigned minus declined |
| four members only | 3 or later | yes | assigned minus declined |
| four members only | below 3 (tested: 2.2.1; 2.3 to 2.6 untested, treated as below 3) | no | as reported |
| four members only | **not known** | cannot be told | **not reported** (`Declined` and the pool size are); the probe warns that pool use is not shown for those scopes |

The Kea version is the one Stork reports for the daemon (also when only the subnet-wide statistics exist, where the serving daemon's version is
used). Tested: Kea 2.2.1 under Stork 1.9 and Kea 3.2.1 under Stork 2.6. Other rules: the figures of each daemon are used (not Stork's
subnet-wide ones, which on Stork 1.9 count reserved addresses into the total); with figures for every pool (Stork 2.x) the pool figures are summed
(a sum that overflows is not used); a missing or unparseable statistic is "not reported" (never 0). **Several daemons serving one subnet** are told
apart by their pools: when every daemon that reports pools reports the same ones (a high availability pair, which sees the same leases; Stork 1.x
reports no pools per daemon, so there they are taken to be a pair) the **largest** figure of each is kept; when the pool sets differ (separate servers
sharing the subnet) the figures are **added**, and a figure missing on any of them is not reported. Neither case was seen with real data (no HA
or second daemon in the simulators). Reservations are not part of the counts. A lease held outside the pools (the lease of a reserved host) can still
be in Kea's own counters; Stork 1.9 does not separate them.
Statistics appear one to two minutes after Stork starts polling Kea; until then the probe warns and no pool use is shown.

## The account to create

Lachesis needs a Stork account and sends only `GET` requests, the sign-in and the sign-out (the tests assert it at a fake Stork).

| Stork | Group of the account |
|---|---|
| 2.2 and later | **read-only** (Stork's user guide lists `super-admin`, `admin`, `read-only` from 2.2.0) |
| before 2.2 (for example 1.9) | **admin**. These versions have no read-only group; the probe says so. |

Give the account a long random password; use the login name or the e-mail address as on Stork's own page. A password is never sent anywhere but
the sign-in. The probe **warns** when the account is not in the read-only group.

## Connection settings

| Setting | |
|---|---|
| Endpoint | `https://stork.example.com` or `https://stork.example.com:8443`. HTTPS only: plain `http` is refused. |
| TLS | The server's TLS settings: system roots, a private CA, or the certificate's pinned SHA-256 (Stork's own certificate is often self-signed). Verification is never turned off by the adapter. |
| Username, Password | Adapter secrets, used inside a session only |
| `dhcp_version` | `4`. Only IPv4 scopes in this version. |

One Lachesis server is one Stork server and covers every Kea daemon it manages.

## Sessions

The Stork version comes from `GET /api/version` (answered without a login) and decides the sign-in body: through 1.10 `{"useremail", "userpassword"}`,
from 1.12 `{"authenticationMethodId":"internal", "identifier", "secret"}`; a version that is read but is not a version number uses the new body. When the
version **cannot be read** (an error, an answer that is not JSON, a proxy's page) the session fails as unreachable ("Stork's version could not be read")
and the password is **not sent at all**: the body is never guessed, and never both bodies with the same password. A refused sign-in is remembered for the
session, so a wrong password is presented once; a limited or failing one (429, 5xx) is not counted against anything. The sign-in answer must be the
signed-in user, else it is an unexpected answer (not auth-failed). The cookie `session` is held in the session only; the session is signed out
(`DELETE /api/sessions`, best effort, five seconds, also after a cancelled request) when it closes.

Reads are of two kinds. **Required** reads (machines, subnets, hosts, leases) renew the session: a refusal (401, or 403, which is what Stork sends for a
session it no longer knows) signs in once more and repeats that one request, at most once per call; any answer that works clears the count, so a long
session can survive many expiries, but two refusals in a row with no answer between them end the session as `auth failed`. **Optional** reads (the
account's groups, a daemon's configuration, HA status) only add detail: a 401 or 403 there means "not available to this account", never renews the
session and never sends the password again (the probe warns, for the configuration: "this account may not read the daemons' configuration, so options
and lease times are not shown"). A refused sign-in is `auth failed`, which pauses the background probe of the server until its credentials change
or a person's probe succeeds. 429 and 503 are *busy*, other 5xx and no answer *unreachable*.

(Recorded fixtures never carry `Set-Cookie`, so the conformance replay cannot give a session cookie: a sign-in that answers with the user but sets no
cookie is accepted, and the next required read decides.)

## Bounds

| What | Bound |
|---|---|
| Subnets read | 5000 kept, 100 per request, at most 102 requests per list (so a Stork that caps its page at 50 is still read completely); the bound is on what is kept, not on the server's `total`; a page larger than asked for, more than 5000 items or an endless list fails the read; an item that cannot be read is skipped and counted |
| Hosts per scope | 5000, paged and bounded the same way; more fails the read of that scope |
| Machines | 500, paged and bounded the same way; the probe lists at most 16 of them in its details, then "and N more" |
| Served-by labels | 16 per scope, 128 characters each |
| Daemon configurations read per session | at most 16 daemons, **each once per session**; one that cannot be read leaves its scopes without options (see below) |
| An answer | 32 MiB, JSON nested at most 64 deep |
| Pools / options kept per scope | 256 each |
| A lookup | one `GET /api/leases`, at most 100 results |

Every text from Stork (names, host names, versions) is untrusted: control and format characters are removed and lengths are capped.

## The probe

Details: Stork version, sign-in form, machines and how many are authorised, Kea DHCPv4 daemons and how many are active, Kea versions, a `machine_list` (per machine: host name, authorised or not, its DHCP daemons with Kea version and whether Stork reaches them; at most 16 machines), HA states where
Stork reports them (Stork 1.x: `GET /api/apps/{appId}/services/status`; Stork 2.x: `GET /api/daemons/{id}/services/status`; read loosely and **not tested with a real HA pair on either version**), subnets and how many have statistics, the account's groups.

Warnings (never refusals; a refused sign-in, an unreadable version or an unreachable server fails the probe): a Kea daemon Stork cannot reach, is inactive or reports communication errors for;
machines not authorised on Stork; **no statistics yet**; a daemon whose configuration could not be read (its scopes show lease times and options only
where Stork parsed them itself, which Stork 2.x does and 1.9 does not); a Stork version outside 1.8 to 2.6 ("not tested with this version"); an account
that can do more than read (with the note that Stork older than 2.2 has no read-only group); that a lease can be looked up only by full address, MAC,
client id or full host name; and what was left out of what was read (reservations of other kinds, subnets that are not IPv4, overlapping pools).

## Evidence

Every API fact the adapter relies on, and where it comes from. "Swagger" is the API definition each Stork server serves at `/swagger.json`
(compared for the versions in the first section); "simulator" is an observation on the test simulators (Stork 1.9.0 + Kea 2.2.1, Stork 2.6.0 + Kea 3.2.1,
synthetic data in the documentation ranges), recorded in `testdata/` after scrubbing.

| Fact | Source |
|---|---|
| `GET /api/version` answers `{"date","version"}` without a sign-in | simulator, both versions; swagger 1.9.0 and 2.6.0, tag `Services` |
| Sign-in `POST /api/sessions`: body `useremail`+`userpassword` in 1.9.0; `authenticationMethodId`+`identifier`+`secret` in 2.6.0 (and from 1.12) | swagger 1.9.0 and 2.6.0 (tag `Users`, definition `SessionCredentials` on 2.6), a comparison of Stork's published API definitions of the releases 1.8 to 2.3; simulator |
| The session is the cookie `session`; `DELETE /api/sessions` ends it | simulator (after the DELETE the cookie is answered 403); swagger tag `Users` |
| No cookie is answered 401, an unknown cookie 403 "user unauthorized", a wrong password 400 | simulator, both versions |
| A user's groups are in the sign-in answer (`groups`: ids); `GET /api/groups` names them: 1.9 lists `super-admin`, `admin`; 2.6 also `read-only` | simulator; Stork user guide (read-only group from 2.2.0) |
| Machines: `GET /api/machines` lists `authorized` and, in 1.9, `apps[].details.daemons[]`, in 2.6 `daemons[]` (`name` `dhcp4`, `active`, `version`, `id`) | simulator; swagger tag `Services` (1.9 also has `/apps`, 2.6 `/daemons`) |
| Subnets: `GET /api/subnets` (`start`, `limit`, `dhcpVersion`) with `id`, `subnet`, `sharedNetwork`, `stats`, `statsCollectedAt`, `localSubnets[]` (`id` = Kea's subnet id, `daemonId`, `stats`, `statsCollectedAt`); `pools` at the top level in 1.9, inside `localSubnets[].pools[]` in 2.6 (with their own `stats`) | simulator; swagger tag `DHCP` |
| Statistics keys are Kea's (`total-addresses`, `assigned-addresses`, `declined-addresses`, ...) as decimal strings; empty until Stork has polled (one to two minutes) | simulator |
| Stork 1.9 subnet-wide `total-addresses` counts reserved addresses (102 for a 100-address pool and two reservations); daemon-level figures do not | simulator |
| Kea's `assigned-addresses` includes declined addresses; `stat-lease4-get` of Kea 2.2.1 does not, of 3.2.1 does | Kea manual (DHCPv4 statistics); simulator, a lease set to state 1 and Stork's next collection |
| Hosts: `GET /api/hosts` (`start`, `limit`, `subnetId`) with `hostIdentifiers[]` (`idType`, `idHexValue`), `addressReservations[]`, `hostname`, `localHosts[]` | simulator; swagger tag `DHCP` |
| Leases: `GET /api/leases?text=` takes an address, MAC, client id or host name; matches exactly; a partial value is 200 with `items: null`; a client id is found in `01:02:...` colon form and as bare hex; a six-octet value is read as a MAC | swagger tag `DHCP` (text parameter); simulator, both versions |
| A lease carries `ipAddress`, `hwAddress`, `clientId`, `hostname`, `state`, `cltt`, `validLifetime` and `subnetId` (1.9) or `localSubnetId` (2.6) | simulator; the id is Kea's, not Stork's, so the scope is chosen by the address |
| Kea lease state 0 default, 1 declined, 2 expired-reclaimed | Kea manual (lease states); simulator (1 seen after `lease4-update`) |
| `GET /api/daemons/{id}/config` returns `{"Dhcp4": ...}` in 1.9 and `{"config": {"Dhcp4": ...}, ...}` in 2.6 | simulator |
| 2.6 also parses lease time and options per subnet into `localSubnets[].keaConfigSubnetParameters` | simulator |
| HA state: `GET /api/apps/{appId}/services/status` on 1.x (the daemons path is a 404 there), `GET /api/daemons/{id}/services/status` on 2.x; lists `haServers` | swagger (`KeaStatus`, `KeaHAServerStatus`); **not observed** (the simulators have no HA) |

## Fixtures and tests

The unit tests run a fake Stork over HTTPS that serves both shapes, built from what the simulators answered (scrubbed), and records every request.
