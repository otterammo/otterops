# Tailscale TLS Certificates

This stack uses a Tailscale-issued certificate for private Traefik entrypoints such as:

- `https://<TAILSCALE_HOST>:5055` for Jellyseerr
- `https://<TAILSCALE_HOST>:3001` for the Web UI
- other private Traefik ports bound to `TAILSCALE_HOST`

Traefik loads the certificate from:

- `traefik/config/certs/tailscale.crt`
- `traefik/config/certs/tailscale.key`

## Symptoms Of An Expired Cert

- Browsers warn that the certificate is expired or not trusted on `https://<TAILSCALE_HOST>:<port>`
- Private Tailscale routes behave inconsistently while public Cloudflare routes still work
- Apps may render but browser-side requests can fail or show offline banners

## Check The Cert On Disk

Run this from the repo root:

```bash
openssl x509 -in traefik/config/certs/tailscale.crt -noout -subject -issuer -dates
```

Look at `notAfter`. If that date is in the past, rotate the cert.

## Check The Live Cert Traefik Is Serving

This verifies the certificate actually presented on a private Traefik entrypoint:

```bash
openssl s_client -connect 127.0.0.1:5055 -servername <TAILSCALE_HOST> </dev/null 2>/dev/null | openssl x509 -noout -subject -issuer -dates
```

If the live cert expiry does not match the file on disk, Traefik has not reloaded it yet.

## Rotate The Cert

1. Confirm the host is connected to Tailscale:

```bash
tailscale status --json
```

2. Write a fresh certificate and key for the host's MagicDNS name:

```bash
tailscale cert \
  --cert-file ~/otterops/traefik/config/certs/tailscale.crt \
  --key-file ~/otterops/traefik/config/certs/tailscale.key \
  --min-validity 720h \
  <TAILSCALE_HOST>
```

3. Restart Traefik so it reloads the updated files:

```bash
docker restart traefik
```

4. Verify the live certificate again:

```bash
openssl s_client -connect 127.0.0.1:5055 -servername <TAILSCALE_HOST> </dev/null 2>/dev/null | openssl x509 -noout -subject -issuer -dates
```

5. Verify a private HTTPS route responds:

```bash
curl -k --resolve '<TAILSCALE_HOST>:5055:127.0.0.1' https://<TAILSCALE_HOST>:5055/api/v1/status
```

## Notes

- `docker compose up -d traefik` may leave the existing container running without reloading in-memory TLS material. Use `docker restart traefik` after cert rotation.
- Tailscale certificates are hostname-specific. Use the exact MagicDNS name shown by `tailscale status --json`.
- Public Cloudflare routes do not use this certificate path, so public access can still work while private Tailscale routes fail.
