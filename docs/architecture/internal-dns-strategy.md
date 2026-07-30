# Internal DNS Strategy

Date: 2026-07-07

## Recommendation

Use Tailscale MagicDNS fully qualified names for cross-host service references:

- `otternet.husky-escalator.ts.net`
- `otterops.husky-escalator.ts.net`
- `desktop.husky-escalator.ts.net`
- `ottermedia.husky-escalator.ts.net`

Short names may work on hosts that receive the tailnet search domain, but container resolvers are less consistent. Use the full MagicDNS name in persisted config.

## Why

MagicDNS follows Tailscale node identity and survives Tailscale IP changes. It requires less maintenance than `/etc/hosts` and avoids duplicating static records in AdGuard Home. Docker network aliases remain appropriate only for containers on the same Docker network.

## Resolution Audit

| Source host | `otternet` | `otterops` | `ottermedia` | `desktop` | FQDN notes |
| --- | --- | --- | --- | --- | --- |
| `otternet` | resolves | resolves | resolves | resolves | `ottermedia.husky-escalator.ts.net` resolves to `100.115.49.48` |
| `otterops` | resolves | local host | resolves | resolves | `ottermedia.husky-escalator.ts.net` resolves to `100.115.49.48` |
| `ottermedia` | resolves | resolves | local host and MagicDNS | resolves | `ottermedia.husky-escalator.ts.net` resolves to `100.115.49.48` |
| `desktop` | resolves | resolves | resolves | local host | `ottermedia.husky-escalator.ts.net` resolves to `100.115.49.48` |

`ottermedia.husky-escalator.ts.net` is the canonical internal hostname for the media platform. The previous Tailscale machine name has been retired from active configuration.

## Naming Rules

- Host-to-host config: use MagicDNS FQDNs.
- Same-compose service calls: use Docker service names, for example `http://homepage:3000`.
- Cross-host Docker calls: use MagicDNS FQDN plus the published host port.
- Public ingress: Cloudflared and Traefik own public hostnames; app stacks should not add public labels unless the gateway route is not viable.
- LAN convenience aliases such as `.home` may live in AdGuard Home, but they are not the canonical config target.

## Current Media Canonical

The architecture name and current resolvable MagicDNS record are both:

```text
ottermedia.husky-escalator.ts.net
```

Use this in Homepage, Traefik upstreams, Prometheus scrape targets, scripts, and direct media links.

## When IP Addresses Are Acceptable

Raw IPs are acceptable for:

- local listen or bind addresses when Docker or a daemon must bind to a specific interface
- inventory facts and audit history
- VPN-internal tunnel addresses assigned by a provider
- router or ISP device admin addresses that do not have stable DNS

Raw machine IPs should not be used for service upstreams, dashboard links, health checks, Prometheus scrape targets, or scripts when a MagicDNS name exists.

## Adding A Host

1. Set the Linux hostname.
2. Set or confirm the Tailscale device name.
3. Verify from each host:

```bash
getent hosts <host>.husky-escalator.ts.net
curl -I http://<host>.husky-escalator.ts.net:<port>
```

4. Use the FQDN in persistent config.
5. Use Docker service names only for containers sharing the same Docker network.

## Troubleshooting

- Check `tailscale status --self` and `tailscale debug prefs`.
- Check host resolver state with `resolvectl status`.
- Test host resolution with `getent hosts`.
- Test container resolution with `docker exec <container> getent hosts <name>`.
- If a MagicDNS rename has not propagated, keep the previously resolvable MagicDNS name temporarily rather than falling back to a raw IP, then update active configuration after the new name resolves from every host.
