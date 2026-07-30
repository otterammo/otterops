# Federated Docs Standard Design

## Context

`otterops` publishes its `docs/` directory through the `otternet` federated docs portal. The supplied standard requires one lowercase canonical entrypoint at `docs/infrastructure-inventory.md`, kebab-case Markdown filenames under `docs/`, repo-relative links, no `docs/superpowers/` planning artifacts, and reference-only treatment of secrets.

The current `docs/` directory already uses the recommended support directories:

- `architecture/`
- `operations/`
- `reference/`
- `history/`

The main mismatch is filename case. Existing Markdown files under `docs/` use uppercase names, and internal links point to those uppercase paths.

## Scope

This change applies only to `otterops`.

Included:

- Rename Markdown files under `docs/` to kebab-case.
- Preserve existing support directories.
- Update Markdown links that point to renamed docs.
- Update validation examples and federated route examples to the lowercase entrypoint.
- Update root `README.md` references that point to renamed docs.
- Run the repo docs checks and Compose validation.

Excluded:

- Do not rename conventional `README.md` files.
- Do not rename service-local docs outside the published `docs/` tree, such as `DETAILS.md` or `CERTS.md`.
- Do not modify `otternet`, `ottermedia`, service names, ports, networks, secrets, or runtime configuration.

## Target File Map

| Current path | Target path |
|---|---|
| `docs/INFRASTRUCTURE-INVENTORY.md` | `docs/infrastructure-inventory.md` |
| `docs/architecture/NETWORK-ARCHITECTURE.md` | `docs/architecture/network-architecture.md` |
| `docs/architecture/INTERNAL-DNS-STRATEGY.md` | `docs/architecture/internal-dns-strategy.md` |
| `docs/operations/BACKUP-VERIFICATION.md` | `docs/operations/backup-verification.md` |
| `docs/operations/MONITORING-VERIFICATION.md` | `docs/operations/monitoring-verification.md` |
| `docs/reference/SECRETS.md` | `docs/reference/secrets.md` |
| `docs/history/EXTERNAL-ACCESS-AUDIT.md` | `docs/history/external-access-audit.md` |
| `docs/history/BURN-IN-REPORT.md` | `docs/history/burn-in-report.md` |
| `docs/history/INDEPENDENCE-AUDIT.md` | `docs/history/independence-audit.md` |
| `docs/history/OTTERAI-MIGRATION-READINESS.md` | `docs/history/otterai-migration-readiness.md` |

## Link And Content Updates

All repo-relative Markdown links inside `docs/` will be updated to the target paths. The root `README.md` docs pointers will also be corrected to the current nested paths.

The inventory page will refer to `docs/infrastructure-inventory.md` as the federated entrypoint and use this served route:

```text
http://otternet:8000/federated/otterops/infrastructure-inventory/
```

## Validation

Run these checks from `otterops`:

```bash
find docs -maxdepth 3 -type f -name '*.md' | sort
find docs -type f -name '*.md' | grep -E '[A-Z_ ]' && exit 1 || true
test ! -d docs/superpowers
COMPOSE_ENV_FILES=port_pins,.env,version_pins docker compose config --quiet
```

Run `docker compose ps` only if runtime behavior changes. This design is docs-only, so the config check is enough unless Compose unexpectedly reports an issue that needs runtime confirmation.
