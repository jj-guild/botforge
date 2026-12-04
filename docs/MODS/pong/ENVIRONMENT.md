# Pong — Mod Environment

The mod's environment and configuration. Defaults come from the S5
rulebook ([REFERENCE.md](REFERENCE.md)) and the decisions
([DECISIONS.md](DECISIONS.md), D-PONG-001..035).

## Configuration

| Key | Type | Description |
| --- | ---- | ----------- |
| `enabled` | bool | Whether the mod is enabled |
| `game_key` | str | Bound game key; default `aoe2` (game-bound mod; the mod reads the catalog through the core, never owns it) |
| `season_name` | str | Active season name (form "AOE Pong S<N>") |
| `rounds_per_season` | int | Rounds per season; default **4** (D-PONG-005) |
| `round_window` | dict | Round window; default Wednesday to Tuesday (7 days), automatic closing timer |
| `round_grace_days` | int | **Grace in days beyond the window; default 3** (D-PONG-012): the next pairing uses the results **validated at the deadline**; a match played during the grace counts for the recap, with **movement deferred by one round** |
| `bo_format` | int | Best-of for matches; default 5 (BO5) |
| `civs_remaining` | int | Civilizations left after the automated per-table ban; default 15 |
| `tables_count` | derived | **Enrolled players / 2** (D-PONG-008); the playable count is never odd (parity chain, D-PONG-019, RG-TAB-4) |
| `elo_seed_formula` | expr | Ladder seed = `(2 × current Elo + max Elo) / 3`, computed at enrollment (D-PONG-007) |
| `human_seed` | dict | **Human seed (D-PONG-013)**: level self-declaration at enrollment + `admin_override: true` (admin correction before the draw and between rounds, console). Used for placement only, **never displayed** |
| `move_policy` | enum | **`classic`** (winner up, loser down) or **`semi_blocked`** (groups of 2 tables, 3 if odd; intra-group moves only); definitions D-PONG-006 |
| `move_policy_schedule` | str | **Per-season alternation (D-PONG-012)**: `alternate` = S1 `classic`, S2 `semi_blocked`, S3 `classic`, ... (default value) |
| `table_naming` | enum | **Neutral names (D-PONG-014)**: table channels carry no order number and no level; default `neutral_random`; internal `chain_position`, never displayed |
| `waitlist_admin_pairing` | bool | Waitlist pairing into insertion duos is decided by the admin, duo by duo (D-PONG-015); default true (no automatic tolerance) |
| `orphan_match` | enum | Voluntary make-up match against an orphan with no replacement: `recap_only` (default, D-PONG-018), no table movement, offered to the neighbours by proximity; last-resort fuse: a waitlist volunteer, then the admin (D-PONG-019) |
| `recap_delivery` | dict | Personal per-season recap (sets, W/L, opponents, table history): **`on_request: ephemeral`** (the `/recap` reply is visible only to the requester, D-PONG-014) and **`season_close: dm`** (closing recap as a private DM). If the player's DMs are closed: ephemeral notice in `pong:bot-commands` + resend button (D-PONG-021). No comparative view published |
| `draft_map_preset` | url | aoe2cm preset of the season's map pool (S5: https://aoe2cm.net/preset/pGWoJ) |
| `civ_draft_base_preset` | url | aoe2cm `base_preset` the mod **derives** each table's draft-civ preset from (D-PONG-009; endpoints `GET /api/preset/<id>` and `POST /api/preset/new`, payload field `encodedCivilisations` as a hex bitmask over the 60 civs; excluded indexes {0, 12, 46, 47, 48, 54, 55, 56}, max 3 DLC civs (> 42) with reroll; 7/11/15 civs for BO1/BO3/BO5) |
| `map_pool` | ref | Reference to the core's season map pool (`GameDataService`); never a hard-coded list in the mod |
| `open_stream` | bool | Open stream allowed; default true ("AOE Pong" title required, not checked by the bot) |
| `patch_policy` | enum | In-tournament patch policy; default "admin decides" (console) |
| `close_tables` | bool | Close the table channels at round close; default true |
| `planning_requirement` | str | Declarative enrollment requirement: "two 3-hour consecutive windows within 17:00-23:00" (FR timezone), captured at enrollment |
| `records_provider` | ref | **Phase 2 (D-PONG-010)**: provider generating the records zip from the players' games (lead: https://replaypacker.zeta-two.com) |
| `withdrawal` | dict | Self-service withdrawal (`/unregister_from_tournament`) and admin removal (console op `remove_player`), both notifying the admins, in two modes (D-PONG-023): **scheduled** (effective next round, the running match plays out and its result counts) or **immediate** (forfeit + replacement attempt at the exact slot); leaving the Discord server = automatic withdrawal + **immediate forfeit**, profile kept, re-enrollment free (D-PONG-024) |
| `caster_events` | dict | Automatic announcement of caster-planned Discord events when they start (D-PONG-025); target channel chosen in the season-creation view: an existing channel, a channel to create, or **off** (feature disabled) |
| `roster_export` | dict | Admin-initiated export of the enrolled roster (Discord nickname, in-game nickname, 1v1/max Elo, tournament seed); the target channel MUST be staff-restricted (seeds are never player-facing, D-PONG-027) |
| `logo_url` | url | Tournament logo URL, cosmetic, editable after creation (D-PONG-028) |
| `caster_table_access` | str | Caster access to table channels; default `read_write` (D-PONG-027) |
| `archive_retention_days` | int | Days a round-closed table channel stays readable in the archive category before the purge job deletes it (D-PONG-031); default **14** |
| `schedule_board` | dict | Bot-managed per-round schedule board in `pong:schedule` (D-PONG-032): `/update_date` (Discord timestamp) creates/updates the table's line in the pinned board message; read for everyone, write bot + admins; T-48h reminder in the table channel when no date is set |
| `results_channel` | dict | `pong:records` is **bot-written** (D-PONG-033): a result card (map draft link, per-table civ draft link, score in a spoiler, records zip when available) is posted on every validation; members read only, pinned manual template as fallback |
| `cast_studio` | dict | Optional `cast-studio` **voice** channel offered by the season-creation view, referenced by the events announcements; default **off** (D-PONG-034) |

## Player state (lifecycle)

`candidate` → `registered` → (`waitlist` — after the enrollment
window closes, D-PONG-015) → `player` (active season) →
`replacing` (entered at a departing player's exact slot,
D-PONG-017) → `departed` (withdrawal validated by the admin, recap
closed; on a guild leave the withdrawal is automatic and the forfeit
immediate, D-PONG-024). Every withdrawal transition is **facts
stated by the bot, decision by the admin in the console** (RG-ADM),
except the guild-leave auto-withdrawal which applies as stated
above.

## Channels and roles

Two tiers (D-PONG-039..050): ONE permanent **main category** owned
by the mod, and a **provisioned template per tournament instance**.
Channels are addressed by mod-scoped keys; roles by logical keys.
The core provisions them through `ModRegistry` + provisioning;
never any platform category here.

### Main category (permanent)

| Key | Name | Kind | Access | Role |
| --- | ---- | ---- | ------ | ---- |
| `annonces` | annonces | text | read | new-tournament discovery, mod news |
| `questions` | questions | text | public | bot/general questions |
| `hall-of-fame` | hall of fame | forum | read | one post per tournament (D-PONG-047/048) |
| `admins` | admins | text | admin | staff lounge + the admin-only usage view |
| `casts` | casts | text | public | cast announcements, all tournaments |

### Tournament template (provisioned per instance, in its locale)

| Key | Name | Kind | Access | Role |
| --- | ---- | ---- | ------ | ---- |
| `annonces-$nom` | annonces-$nom | text | read | one-way megaphone |
| `helper` | helper | text | read | minimal, generated, action-oriented (D-PONG-041) |
| `handbook` | handbook | text | read | the rulebook, in the tournament's locale |
| `questions` | questions | text | public | this tournament's contract |
| `registrations` | registrations | text | public read | the Enroll panel is pinned here (D-PONG-042) |
| `records` | records | text | read | bot-written result cards (D-PONG-033) |
| `planification` | planification | text | read | the pinned schedule board (D-PONG-046) |

`$nom` is the instance's slug (derived from the tournament name
at creation). Every provisioned name follows the tournament's
locale (D-PONG-040).

### Per-round categories (generated)

Each round provisions its own category (e.g. "🏓 S5 · R2") with
its table channels inside: neutral names (D-PONG-014), players
tagged at creation, grants pair + staff + casters (D-PONG-027);
division channels are generated the same way (D-PONG-044). At
round close the channels move read-only to the mod's archive
category and the empty round category is deleted; the archive
purges on retention (14 days default, 7 when the guild runs
tight — the wizard shows the headroom, D-PONG-049).

### Roles

Staff, Caster and the transitory states stay **mod-level**; a
tournament's players carry exactly ONE participants role, kept
after close as a veteran badge (D-PONG-043).

| Key | Display name | Scope | What it gates |
| --- | --------------- | ----- | --------------- |
| `candidate` | Pong Candidat | mod | registration done, not enrolled (D-PONG-036) |
| `member` | Pong Joueur | tournament | enrolled player of a tournament |
| `pong_waitlist` | Pong Waitlist | mod | enrolled after the window (D-PONG-015) |
| `admin` | Pong Admin | mod | staff, console, admin ops |
| `pong_caster` | Pong Caster | mod | casting (descriptive, open stream) |

## Tournament configuration

Tournaments are registered in the core's tournament registry (the season registry generalized, D-PONG-038) with visible game-scoped ids (the mod never runs its own counter). At tournament activation: map pool (core
reference), presets (map + civ `base_preset`), `bo_format`,
`rounds_per_season` (4), `round_grace_days` (3), `move_policy`
resolved by `move_policy_schedule: alternate` (S1 classic, S2
semi_blocked, S3 classic, ..., D-PONG-012), parity policy
(`waitlist_admin_pairing`, `orphan_match`), `recap_delivery`
(`on_request: ephemeral`, `season_close: dm`), withdrawal policy
(`withdrawal`, D-PONG-023/024), caster events
(`caster_events`, D-PONG-025), policies (`open_stream`,
`patch_policy`).
