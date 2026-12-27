# ADR-0009: The platform restores the backups

- **Status:** Accepted
- **Date:** 2026-11-25
- **Decided by:** Angel Figueroa (@afigueroahn)

## Context

Restoring a backup from the console was done by the helper (`helper`), the only service with
access to Docker. It restored the databases and the files aside, stopped the platform and
Traccar, swapped the databases by name, brought them back up and undid the change if the
platform did not start. The platform did not do it because it would have to change the database
it lives in and stop Traccar.

Neither of the two things needs Docker. The platform connects with the only Postgres user, which
can create, rename and delete databases; its image comes with `pg_restore`, and it mounts the
backups folder and the files folder. It can end its own process, and Docker brings it back up
(`restart: unless-stopped`). Traccar is restarted through its API (`POST /api/server/reboot`,
only for administrators), and the platform already signs in to Traccar as an administrator.

## Options considered

### The platform restores by itself

It handles the same request (`restore.request`) that the helper handled, leaves the same result
(`restore.result`) and the console does not change. For: restoring lives in a single place, in
TypeScript and with tests, and does not depend on another container; in Dokploy and Coolify,
where the helper only restored, it can be removed along with its access to Docker. Against: the
check that everything came back is done by the platform itself when it starts, and restarting
Traccar depends on an endpoint of its API.

### Letting the helper restore

Nothing to change, but the helper is still required to restore in all the ways of installing,
with access to Docker only for that in Dokploy and Coolify.

### Giving the platform access to Docker

Mounting `docker.sock` in the platform. Ruled out for the same reason as in ADR-0004: a
container exposed to the web with access to Docker amounts to access to the server.

## Decision

The platform restores by itself, with the request left by the console, or by the helper when
neither a new version nor the previous one starts (ADR-0004):

1. While it keeps serving, it restores the two databases and the files aside (`<database>_new` and
   `.restore-new`) and checks that the backup brings the history. If the backup cannot be read
   whole, it stops there and changes nothing.
2. It ends its process, and Docker brings it back up.
3. On starting, before opening the database, it opens a session in Traccar, swaps the databases
   by name (the ones in use are left as `<database>_previous`) and the files, and restarts Traccar
   with that session, so that it forgets what it kept from the previous database. The session is
   opened first because the platform's password may not be in the restored database.
4. It starts on what was restored. Once it has started and Traccar answers, it deletes what was
   there before. If it does not start, or Traccar does not come back in 5 minutes, it goes back
   to what there was.

`restore.running` says which step it is on. If the platform is cut off halfway, the next start
undoes what was left half done.

## Consequences

- The helper only installs versions. It no longer mounts the files folder or uses the database.
  It is still needed in the ways with Docker Compose.
- The console offers restoring whenever the platform has access to the databases, without
  depending on the helper.
- While it restores aside, the platform keeps serving. It stops only for the time it takes to
  restart, swap the databases and start.
- If a new version and the previous one do not start, the restore is done by the platform of the
  previous version when it starts. If that version is from before this change, its helper does
  it: the request is the same.
- The end-to-end test (`.github/scripts/update-e2e.sh`) restores a backup with Docker and the
  pinned Traccar, and checks that an unreadable backup changes nothing and that one on which the
  platform does not start is undone.
