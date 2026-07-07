# Docker GC

`clockworksoul/docker-gc-cron` runs Docker garbage collection on a cron schedule and can remove unused containers, images, and dangling volumes.

## Files

- `docker-compose.yml` defines the service.
- `docker-gc-exclude` is the exclusion list mounted into the container at `/etc/docker-gc-exclude`.

## Policy

- Runs weekly at 03:30 Sunday using standard 5-field cron syntax.
- Uses a 7-day grace period before removing recently exited containers and newly created images.
- Removes stopped containers older than the grace period unless excluded.
- Removes unused images older than the grace period unless excluded.
- Does not force image removal.
- Does not remove Docker volumes.
- Does not remove anonymous volumes attached to removed containers.

## Notes

- This stack uses the host Docker socket directly because there is no socket-proxy service in the current compose layout.
- Add one image or container pattern per line to `docker-gc-exclude` if you want to pin resources in place.
- Keep `CLEAN_UP_VOLUMES=0`, `REMOVE_VOLUMES=0`, and `REMOVE_ASSOCIATED_VOLUME=0` unless a separate volume cleanup procedure has been reviewed.
