# volsync-futo component

Per-app restic backup of a PVC to FUTO Backups. Backup only: one `ReplicationSource` (`${APP}-restic`) opted in to [volsync-futo-backups](https://github.com/bo0tzz/volsync-futo-backups), which runs in `backups` and writes the `${APP}-volsync` Secret against the `futo-backups` standalone there.

Runs alongside the kopia `volsync` component, which still owns the app PVC and the restore-on-create RD. Names don't collide (RS `${APP}-restic`, cache PVC `volsync-src-${APP}-restic-cache`).

## Variables

Shares the kopia component's variables so both back up the same PVC the same way, except the schedule, which is offset so the two don't snapshot the PVC at once.

| var | required | default |
| --- | --- | --- |
| `APP` | yes | — |
| `VOLSYNC_STORAGECLASS` | no | `ssd-block` |
| `VOLSYNC_ACCESSMODES` | no | `ReadWriteOnce` |
| `VOLSYNC_FUTO_SCHEDULE` | no | `30 4 * * *` |
| `VOLSYNC_CACHE_CAPACITY` | no | `2Gi` |
| `VOLSYNC_COPY_METHOD` | no | `Snapshot` |
| `VOLSYNC_PUID` / `VOLSYNC_PGID` | no | `568` (LSIO default) |

## Notes

- The repository is `clusterfuck_<namespace>_${APP}-volsync`. Moving an app to another namespace starts a new repository unless the RS gets a `volsync-futo-backups.bo0tzz.me/endpoint-name` annotation with the old name.
- volsync doesn't watch the Secret, so a new RS's first sync can lag the operator by up to ~16 min.
- Retention runs as `restic forget` after each backup; `restic prune` every 14 days (prune rewrites packs, and FUTO meters transfer).
- The cache is always an RWO `ssd-block` PVC, also for RWX CephFS sources.
