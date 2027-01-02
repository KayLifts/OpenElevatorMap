# OpenElevatorMap
Map of elevators in Finland for elevator spotting

## Supabase

The app uses `public.elevators` as its shared data source. It expects the existing
`id` UUID, `latitude`, `longitude`, `address`, `status`, and `data` columns, plus
a unique `local_id` text column for IDs from browser storage. App-specific fields
are stored in `data` as JSON. App status keys are mapped to the table's checked
values (`locked`, `public`, `open`, `unknown`, `needs_info`, and `no_elevator`).

On first successful load, each browser imports its existing
`openelevatormap_data_v1` localStorage records without overwriting rows already
in Supabase. After the database load and migration succeed, the old local
records are removed; subsequent elevator data is kept in Supabase, not
localStorage. If the database is empty but local records remain, they are
imported even if that browser's migration marker was previously set. Failure to
update or remove the local migration cache does not prevent database use.

The current anonymous RLS policies permit anyone to read, add, edit, or delete
every elevator. Do not use this setup for private data; public writes can be
abused. Photos remain compressed data URLs in the JSON payload.
