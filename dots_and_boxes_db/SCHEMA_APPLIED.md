# Dots & Boxes DB schema status

This database already contained the core multiplayer schema when inspected.

## Connection
Use:
- `psql postgresql://appuser:dbuser123@localhost:5000/myapp`

## Tables present (public)
- `users`
- `rooms`
- `room_memberships`
- `games`
- `game_players`
- `game_scores`
- `game_edges`
- `game_boxes`
- `game_events`
- `game_room_states` (added for backend snapshot persistence)

## Important schema alignment note
The existing `users` table does **not** have a `username` column.
Instead, it stores the user identifier as:
- `display_name TEXT NOT NULL`

Because of that, a planned index on `lower(username)` was not applied.  
A case-insensitive unique index was applied on `lower(display_name)` instead.

## Indexes added in this step
- `idx_users_display_name_ci` on `users (lower(display_name))`
- `idx_rooms_status` on `rooms (status)`
- `idx_rooms_created_at` on `rooms (created_at DESC)`
- `idx_room_memberships_user_active` on `room_memberships (user_id) WHERE is_active`
- `idx_games_room_id` on `games (room_id)`
- `idx_game_edges_claimed` on `game_edges (game_id, claimed_by_seat) WHERE claimed_by_seat IS NOT NULL`
- `idx_game_boxes_claimed` on `game_boxes (game_id, claimed_by_seat)`
- `idx_game_players_user_id` on `game_players (user_id)`
- `idx_game_room_states_updated_at` on `game_room_states (updated_at DESC)`

## Notes
- `pgcrypto` extension is enabled (for `gen_random_uuid()`).
- `game_scores` has an `updated_at` trigger using `trg_set_updated_at()` (already present).
- Backend persistence uses `db_connection.txt`. If the backend cannot locate it via its default relative-path logic, set `DOTS_DB_CONNECTION_FILE` to point to:
  `multiplayer-dots-and-boxes-platform-206416-206425/dots_and_boxes_db/db_connection.txt`
