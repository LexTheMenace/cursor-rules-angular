# Offline Sync Rules

Design systems assuming network failure.

Records should have sync states:

- local-only
- pending-sync
- synced
- failed-sync

Requirements:

- queue offline writes
- retry on reconnect
- prevent duplicate submissions
- maintain idempotency