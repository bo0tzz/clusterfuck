# volsync-restic component

Per-app restic backup of a PVC to FUTO Backups through the shared `restic-proxy` in `operators`. Backup only: a `ReplicationSource` (`${APP}-restic`) and an ExternalSecret that builds the restic config from `${APP}` + the shared `RESTIC_PASSWORD`. No bucket, no per-app credentials.

Runs alongside the kopia `volsync` component, which still owns the app PVC and the restore-on-create RD. Names don't collide (RS `${APP}-restic`, cache PVC `volsync-src-${APP}-restic-cache`).

## Variables

Shares the kopia component's variables so both back up the same PVC the same way.

| var | required | default |
| --- | --- | --- |
| `APP` | yes | — |
| `VOLSYNC_STORAGECLASS` | no | `ssd-block` |
| `VOLSYNC_ACCESSMODES` | no | `ReadWriteOnce` |
| `VOLSYNC_SCHEDULE` | no | `0 3 * * *` |
| `VOLSYNC_CACHE_CAPACITY` | no | `2Gi` |
| `VOLSYNC_COPY_METHOD` | no | `Snapshot` |
| `VOLSYNC_PUID` / `VOLSYNC_PGID` | no | `568` (LSIO default) |

## Dependencies

- `restic-proxy` in `operators` (holds the account session token; NetworkPolicy only admits pods labelled `app.kubernetes.io/created-by: volsync`).
- `cluster-secrets` namespace's `restic` Secret with `RESTIC_PASSWORD` (shared cluster-wide).

## How the repo is picked

`RESTIC_REPOSITORY` is `rest:http://clusterfuck-${APP}@restic-proxy...:1434/`. restic sends `clusterfuck-${APP}:` as Basic auth; the proxy falls back to its default session token and, with `SMART_AUTO_REPOSITORY`, resolves the FUTO repo of that name or creates it. Names are matched account-wide and the first match wins, so:

- never reuse an `APP` name for unrelated data, and don't create repos with a `clusterfuck-` prefix by hand;
- keep the proxy at 1 replica — duplicate-create protection is in-process only, and a duplicate can make a restore pick an empty repo.

The repo name is the only identity (the volsync restic mover hardcodes `--host volsync` and path `/data`), so one repo per RS is required. The namespace is deliberately not part of it: moving an app between namespaces keeps its backups.

## Notes

- Retention runs as `restic forget` after each backup; `restic prune` every 14 days (prune rewrites packs, and FUTO meters transfer).
- The cache is always an RWO `ssd-block` PVC, also for RWX CephFS sources.
- Proxy restarts are survivable: restic retries 5xx/connection errors for 15 minutes.
