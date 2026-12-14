# BACKUP & RESTORE

## Preserved source archives

`backups/source_archives/` contains the supplied V8.8.2, V8.8.3 and V8.8.4 ZIP files. Verify them using `SOURCE_ARCHIVE_HASHES.txt`. The root app code is extracted from V8.8.4.

## Current state limitation

This baseline stores some user/game state in browser `localStorage` and multiplayer rooms in server memory. No verified centralized database backup exists in this source package.

## Safe procedure for future migrations

1. Export and snapshot existing data without deleting it.
2. Validate backup checksum and record timestamp.
3. Restore to isolated staging.
4. Compare record counts and critical balances.
5. Obtain owner approval before production migration.
6. Keep rollback copy until acceptance is signed.

No destructive migration or restore operation was performed while preparing this ZIP.
