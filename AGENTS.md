# AGENTS.md

Guidance for coding agents working in this repository.

## Scope and priorities

- This repo owns operational infrastructure for the homelab host.
- Keep changes local to otterops. Do not require files from `media`, `otternet`, or `otterai`.
- Preserve service names, container names, ports, networks, and bind-mounted data paths unless the user explicitly asks for a migration.

## Repository map

- Root orchestrator: `docker-compose.yml`
- Network declarations: `networks.yml` with external shared Docker networks
- Service compose files:
  - `backup/docker-compose.yml`
  - `cloudflared/docker-compose.yml`
  - `docker-gc/docker-compose.yml`
  - `dozzle/docker-compose.yml`
  - `fail2ban/docker-compose.yml`
  - `monitoring/docker-compose.yml`
  - `portainer/docker-compose.yml`
  - `termix/docker-compose.yml`
  - `traefik/docker-compose.yml`
- Local secrets: `secrets/`
- Operational docs: `docs/`
- Backup helpers: `scripts/`

## Validation

Use:

```bash
COMPOSE_ENV_FILES=port_pins,.env,version_pins docker compose config --quiet
```

When runtime behavior changes, also run:

```bash
COMPOSE_ENV_FILES=port_pins,.env,version_pins docker compose ps
```

## Critical invariants

- Traefik owns host entrypoints and must keep the existing ports.
- Shared Docker networks are external and must already exist.
- Secrets must be local to this repo under `secrets/`.
- Do not prune volumes, delete service data, or remove shared networks.
