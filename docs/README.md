# Lachesis documentation

| Topic | Page | What is in it |
|---|---|---|
| Installing and upgrading | [`install.md`](install.md) | Requirements, `.env`, the master key and its rotation, where the port is published, the reverse proxy and `TRUST_PROXY`, starting and upgrading, backups and rollback, first administrator, single sign-on, local accounts, roles, sessions, API tokens, database roles, audit retention, secret references |
| HTTP API | [`api.md`](api.md) | Authentication (Bearer and X-Api-Key), a token's authority and the capability table, the error body, paging and limits, the plan, approve, apply path, the OpenAPI document, discovery and `/llms.txt` |
| MCP server | [`mcp.md`](mcp.md) | The stateless endpoint, authentication, tools with their read-only and destructive annotations, untrusted content, plan and apply over MCP, errors, audit, resources, prompts and the stdio bridge |
| Kea adapter | [`adapters/kea.md`](adapters/kea.md) | ISC Kea DHCPv4: control API and credentials, what Probe reports, write modes, capabilities, high-availability pairs and vendor quirks |
| Windows adapter | [`adapters/windows.md`](adapters/windows.md) | Windows Server DHCP over WinRM/PSRP: least-privilege account and JEA endpoint, TLS pinning, failover sync modes, capabilities and vendor quirks |
| VyOS adapter | [`adapters/vyos.md`](adapters/vyos.md) | VyOS 1.4 and later over the HTTPS API: API key, TLS pinning, high-availability pairs, commit and save, lease time zones, capabilities and vendor quirks |
| UniFi adapter | [`adapters/unifi.md`](adapters/unifi.md) | UniFi Network application: local account, site, TLS pinning, fixed IPs and DHCP ranges, writes the controller discards, DHCP-off networks; UniFi OS console mode is experimental |
| Stork adapter (read-only) | [`adapters/stork.md`](adapters/stork.md) | ISC Stork and the Kea servers it manages, read-only: the account per Stork version, scopes with pool statistics, reservations, lease lookup rules, bounds and the source of every API fact; tested on Stork 1.9.0 and 2.6.0 |
| EdgeRouter adapter (experimental) | [`adapters/edgeos.md`](adapters/edgeos.md) | Ubiquiti EdgeOS: the undocumented web API and the source for every fact used, TLS pinning, static mappings, ranges and options; reads field-checked on EdgeOS 3.0.1; writes and the SSH transport not validated |
| Network facts from Seshat | [`integrations/seshat.md`](integrations/seshat.md) | Seshat's Device Tracker as an optional, read-only information source: the integration client and token, mapping servers and scopes to sites, the facts next to leases and reservations, plan checks, the drift report, the MCP tools, degraded states, caching and rate limits |

Lachesis runs as one container image plus PostgreSQL, wired together by the `compose.yaml` in the root of this
repository.
