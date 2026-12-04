# Pong — Decisions

Validated decisions win over the rest of the doc set (platform rule:
see docs/MODS/README.md — if it was discussed, it is written here,
dated). Decisions marked **open** are design questions awaiting the
mod owner.

## 2026-11-23 — Mod bootstrap

- **D-PONG-001** — `pong` is a **distinct mod** from `ladder`: the
  ladder (Elo queue, blossom matchmaking, botforge-services#15) and
  pong (a montante/descendante table tournament, a season of weekly
  rounds) coexist; neither derives from the other. Validated by
  Aramatu (mod owner), session of 2026-11-23.
- **D-PONG-002** — The mod's **functional source** is the official
  AOE Pong tournament rulebook (S5, "Antre de l'Ours"), provided by
  Aramatu and archived as-is in [REFERENCE.md](REFERENCE.md) — same
  pattern as the ladder mod's JeanJack V2.0 reference.
- **D-PONG-003** — The mod is **game-bound AoE2** (`game_key: aoe2`,
  like kingdoms): draft presets and BO formats are tied to AoE2; the
  civ/map/pool catalog is read through `GameDataService` (never
  duplicated).
- **D-PONG-004** — The rulebook's human-discretion decisions (admin
  win/loose, dispute arbitration, enrollment refusal, patch policy,
  sanctions) stay **facts stated by the bot, decision by a human**:
  the mod provides the documents and time-stamped fact threads, the
  admins arbitrate through the console.

## 2026-11-23 — Mod owner answers (design questions)

- **D-PONG-005 (ex Q-PONG-001)** — `rounds_per_season` = **4** (the
  S5 source contradiction is settled: 4 rounds).
- **D-PONG-006 (ex Q-PONG-002)** — **Two movement policies**
  (`move_policy`, a season parameter):
  1. **`classic`** — the winner moves up, the loser moves down (one
     table);
  2. **`semi_blocked`** — tables are grouped 2 by 2 (3 for the last
     group if the table count is odd); moves are handled **within
     each group only** (e.g. group {T1, T2}: T1's winner stays in T1,
     T1's loser goes to T2, T2's winner goes to T1, T2's loser stays
     in T2). No inter-group movement.
- **D-PONG-007 (ex Q-PONG-003)** — **A/B assignment**: player A is
  the player seated in the table's **first slot**. Every player is
  ranked by their **elo seed** = `(2 × current Elo + max Elo) / 3`,
  computed **at enrollment**. Round 1: A = the higher-ranked of the
  two. Following rounds: **the player moving up takes slot B, the
  player moving down takes slot A** (the winner climbs into B, the
  loser drops into A).
- **D-PONG-008 (ex Q-PONG-004)** — **Table count = player count /
  2**, provisioned at season open (or round open, to be settled in
  implementation). **Odd** case: solved by the parity chain
  (D-PONG-019).
- **D-PONG-009 (ex Q-PONG-005)** — **External drafts via aoe2cm**:
  the map draft uses a plain preset (the map pool); the civ draft is
  **derived from a `base_preset`** (automated generation — the mod
  owner provides his current Python generator; aoe2cm source:
  https://github.com/SiegeEngineers/aoe2cm2). The "3 bans = 1
  category" rule stays **declarative** (a report button tags an
  admin), the external platform not being pilotable by the bot.
- **D-PONG-010 (ex Q-PONG-006)** — **Automatic records**: the mod
  builds the records zip by fetching the players' games (lead:
  https://replaypacker.zeta-two.com) so casters always get the 5
  records of a BO5 **spoiler-free**, with a message showing the map
  draft and the civ draft. Targeted at phase 2 (depends on the
  records provider).
- **D-PONG-011 (ex Q-PONG-007)** — **Off-format scores**, three
  distinct cases:
  1. **Forfeit** — a player declares a forfeit on their table: they
     enter a "lost" result, the other player validates, done (a
     dedicated format `/add_result --forfeit` or equivalent, no
     score manipulation);
  2. **No date found** — two players who fail to schedule:
     **settling is reserved to the competition's admin** (admin
     win/arbitration via console);
  3. **Partially played match / in-set forfeit** — allowed: the
     forfeit grants the remaining wins to the opponent (score
     completed, normal declaration + validation).

## 2026-11-23 — Session 2: flexibility, human seed, player flows

- **D-PONG-012 — v1 format kept + alternation + ±3-day grace.**
  The v1 stays weekly (1 match per week, a Wednesday to Tuesday
  window), with two relaxations:
  1. **`move_policy` alternates per season**: S1 `classic`, S2
     `semi_blocked`, S3 `classic`, ... (an automatic season
     parameter; D-PONG-006 keeps its definition);
  2. **±3-day grace per round**: the next pairing is computed from
     the results **validated at the round deadline**; a match played
     during the grace counts at once (recap), and its movement
     applies from the next round (**movement deferred by one
     round**).
- **D-PONG-013 — Human seed at enrollment.** On top of the ladder
  seed (D-PONG-007 formula), the player **self-declares their
  level** ("I play above/below my ladder Elo"); the admin can
  **correct a player's seed** before the draw and between rounds
  (console, facts stated, decision by a human). Seeds are never
  displayed to players.
- **D-PONG-014 — No global standings; personal recap.** Tournament
  goal: a competitive frame **without pressure** (no cash prize,
  focus on improvement and kindness). No standings, leaderboard,
  podium or comparative score is published. Every player can access
  their **personal per-season recap** (sets played, W/L, opponents,
  table history): **on demand, via an `ephemeral` reply to
  `/recap`** (visible only to the requester), and **as a private DM
  at season close** (final recap). A player leaving mid-season: the
  recap closes on their played sets, no reordering. The table order
  exists only as **internal data** (`chain_position`): neutral
  table names, player messages with no mention of moves or
  position.
- **D-PONG-015 — Late enrollment = waitlist.** The enrollment window
  closes at round 1's opening. After that: the candidate goes to
  **`waitlist`** (a mod state). The **pairing** of candidates into
  insertion duos is decided **by the admin** (no automatic level
  tolerance).
- **D-PONG-016 — "Half" tables theorised (local insertion).** A
  validated duo enters as a **full table inserted in the chain
  between the two tables bracketing its level**: the bot proposes
  the insertion point, the admin validates. The insertion can happen
  **mid-round** (the duo plays itself from the running round, zero
  impact on other tables) and takes effect in the movement chain
  from the next round, with **automatic renumbering**. Strictly
  local effect: the neighbours only change their movement
  neighbour, no global re-shuffle.
- **D-PONG-017 — Departures.** Notification → the bot builds the
  dossier (dates, played matches, pending match — facts) → admin
  validation in the console. **Already validated results stay
  acquired** for the opponents. The leaver's slot is offered
  **first to the waitlist**, at the **exact slot** in the chain (no
  re-shuffle). Leaving during a round with a pending match =
  **forfeit (loss)** for the leaver, the opponent validates and
  advances (D-PONG-011 case 1).
- **D-PONG-018 — Voluntary match (orphan absorption).** Without a
  replacement, the bot offers the **neighbouring players (by
  proximity)** a **voluntary** make-up match against the orphan.
  This match is **recap-only: no movement** in either direction
  (movements are computed only on table matches, RG-TAB-1).
- **D-PONG-019 — Parity chain (resolves Q-PONG-002).** The playable
  count is **never odd**; each level absorbs the next one:
  1. arrivals are **paired** (an isolated player waits for a
     partner);
  2. a departure is **filled at the exact slot** by the waitlist;
  3. without a replacement: a **recap-only voluntary match**
     (D-PONG-018);
  4. last resort: the **fuse** — a waitlist volunteer first, the
     admin next.
  Three-player tables are excluded. Q-PONG-002 is closed.

## 2026-11-24 — Session 3: pairing, recap delivery, withdrawals, caster events

- **D-PONG-020 — Round 1 pairing is seed-adjacent.** The first round
  pairs the sorted seed order adjacently: 1v2, 3v4, 5v6, and so on.
  No global shuffle and no random draw: the two seeds bracketing a
  level meet from round 1.
- **D-PONG-021 — Recap delivery when DMs are closed (settles the
  ARCHITECTURE.md fallback).** The closing recap stays a private DM;
  when the player's DMs are closed or the DM fails, the bot posts an
  **ephemeral notice in `pong:bot-commands`** with a **"resend it
  to me" button** (`pong:resend_recap`) so the player can retrieve
  the final recap at any time. No other DM use changes.
- **D-PONG-022 — The future "ladder" tournament type is a distinct
  concept.** A future ladder-style tournament type (if ever added) is
  **not** the JeanJack ladder mod and will be **renamed** when its
  spec lands (spec to come from the mod owner); the ladder mod keeps
  its own perimeter (D-PONG-001).
- **D-PONG-023 — Withdrawals: self-service and admin-initiated, in two
  modes (revised 2026-11-24).** A player can self-withdraw from the
  season (`/unregister_from_tournament`); an admin can remove a
  player (console op `remove_player`). Both pick one of two modes:
  1. **scheduled** — the withdrawal takes effect from the next round;
     the current-round match **plays out to the end, its result counts
     normally and no forfeit applies**;
  2. **immediate** — forfeit on the running-round match and a
     replacement attempt through the parity chain (waitlist at the
     exact slot → voluntary match → fuse).
  In both modes the admins are notified and the player keeps their
  validated results (D-PONG-017).
- **D-PONG-024 — Guild leave: automatic withdrawal and immediate
  forfeit.** A member leaving the Discord server is automatically
  withdrawn from every active season, with an **immediate forfeit**
  on the pending match (unlike D-PONG-023, the leaver will not play
  it) and a **replacement attempt at the exact slot** (waitlist
  first). The player **profile is kept**; re-enrollment is free if
  the player returns. The admins are notified (leave + applied
  withdrawals/forfeits).
- **D-PONG-025 — Caster events announced automatically.** When a
  Discord event planned by a caster starts, the bot posts an
  announcement automatically. The target channel is chosen **in the
  season-creation view**: an existing channel, a channel to create
  from the view, or **off** (the feature is then disabled for that
  season). Caster streams remain freely announced by hand in
  `pong:casting` regardless.

## 2026-11-24 — Session 4: tournament wizard, roles scope, caster access, roster export

- **D-PONG-026 — v1 roles stay mod-level.** The role set declared by
  the mod (standard trio `candidate`/`member`/`admin` + extras
  `pong_waitlist`/`pong_caster`) applies in v1; per-tournament roles
  are the v2 multi-tournament pattern. The tournament-creation view
  works with the mod roles (e.g. assigning the tournament admin into
  the mod's `admin` role) and never creates new roles in v1.
- **D-PONG-027 — Casters get read+write on table channels; roster
  export is staff-only.** Casters (`pong_caster`) may read **and
  post** in the table channels (they need to interact to organize
  casts). The admin-initiated export of the enrolled roster (Discord
  nickname, in-game nickname, 1v1/max Elo, tournament seed) may only
  target **staff-restricted channels**: seeds are never
  player-facing (D-PONG-013/014).
- **D-PONG-028 — Tournament-creation view (wizard).** The admin
  creates a tournament by selecting its type (pong only in v1) and
  providing: the admin role assignment (an admin user must be set),
  the caster role (optional; when absent, caster **events** are
  disabled), the player role mapping (v1: the mod `member` role);
  non-blocking, editable-later extras: the map draft preset, the civ
  draft base preset (pong), the tournament logo URL, and the
  caster-events announcement channel (an existing channel, one to
  create, or off, D-PONG-025). A separate edit view and an info view
  (roster, rounds/matches played and missing, per-round results)
  complete the surface.
- **D-PONG-029 — On-demand admin draft at a chosen format.** The
  console op `redraft_preset` gains a format parameter: an admin can
  generate a fresh BO1/BO3/BO5 draft (map + civ preset) on request,
  e.g. for players in trouble; the generated link is hand-delivered
  by the admin. Same generation rules as the season presets
  (RG-CDRAFT-1).

## 2026-11-24 — Session 5: tournament channel topology

- **D-PONG-030 — Tournament channel layout (v1).** The
  season-creation view (D-PONG-028) provisions the tournament's
  category with the fixed channel set: **news** (the announcements
  channel), **events** (the D-PONG-025 target), **infos**
  (`pong:infos`, wizard-edited: audience, base preset links, map
  pack, handbook link; Elo-restricted ranges are a v2 bracket/swiss
  concern), **media-kit** (`pong:media_kit`: logo URL, tournament
  graphics), **register** (`pong:enroll`: players write,
  enrollment confirmations), **match-scheduled** (`pong:schedule`,
  D-PONG-032), **results** (`pong:records`, D-PONG-033), **roster**
  (`pong:roster`, staff-restricted, roster-export destination,
  D-PONG-027) and the staff space (the admin category + a staff
  discussion channel `pong:admins`). The registration front doors
  stay mod-level: `pong:tutorial` (pinned how-to),
  `pong:register_player` ("register-as-a-player") and
  `pong:register_caster` ("register-as-a-caster"). Platform caps
  drive the layout: **50 channels per category** (beyond that, table
  groups split as `tables`, `tables-2`, `tables-3`, ...) and
  **500 channels per guild** — the D-PONG-031 lifecycle keeps the
  count sustainable.
- **D-PONG-031 — Table-channel lifecycle: read-only archive, then
  purge.** At round close the table channels move to the mod's
  archive category **read-only** (history stays consultable,
  grace-window validations keep working there, SC-014/023); a purge
  job deletes archived channels older than `archive_retention_days`
  (default **14**). At season close the tournament's fixed channels
  enter the same flow. Validated over deletion: results already live
  in the results channel, the archive only buys grace and history.
- **D-PONG-032 — Match-scheduled is a bot-managed schedule board.**
  `/update_date` (a Discord timestamp parameter) creates or updates
  the table's line in the round's **pinned schedule board message** in
  `pong:schedule` (one line per table: players + rendered
  timestamp). Regular members **read only**; the bot and admins
  write. Scheduling negotiation stays in the table channel (no
  DMs). Anti-ghosting: T-48h before the deadline the bot posts a
  reminder in the table channel when no date is set. This
  supersedes the per-match planning thread (ARCHITECTURE §5).
- **D-PONG-033 — The results channel is bot-written.** On every
  validation (`/validate_score`, SC-009) the bot posts the match's
  **result card** in `pong:records`: map draft preset link, the
  table's civ draft preset link, the **score in a spoiler** and the
  records zip (phase 2, D-PONG-010; until then, the players' set
  link). Members read, never post; a pinned manual template stays
  as the documented last-resort fallback (provider outage).
- **D-PONG-034 — Optional cast voice channel (wizard, default
  off).** The season-creation view offers a `cast-studio` voice
  channel next to the caster-events choice; the events
  announcements reference it. Default **off** (casters keep their
  own platforms).
- **D-PONG-035 — Table welcome panel.** Every table channel opens
  with a pinned **welcome panel** containing: both players tagged by
  Discord id, the handbook link, the season map preset link, the
  table's generated civ preset link (D-PONG-009), the round end date
  (window + grace), the command list with an example each
  (`/update_date`, `/add_result`, `/validate_score`,
  `/contest_score`), the admin role tag to call for help, and a
  kindness reminder (fun-first, no-pressure frame, D-PONG-014). One
  message, pinned, bot-edited on replacement/withdrawal.

## 2026-11-24 — Session 6: registration surface alignment (platform review)

- **D-PONG-036 — No `/register` slash command in the pong perimeter.**
  The platform core has had no `/register` slash command since
  2026-10-16: the identity link (steam_id ↔ discord_id + AoE2 data)
  is the core's `/home` > Profil flow, and the mod reads it through
  the core profile route. The pong registration surface is the
  `register-as-a-player` front door (channel `pong:register_player`,
  button `pong:register:<discord_id>`, consent gate before any
  persistence, RG-REG-1); season enrollment keeps its own mod
  command (`/register_to_tournament`, RG-REG-2). SC-PONG-001/002
  follow this surface. Platform rectificatif of 2026-11-24 (Merlin
  pair review) applied to RULES/TESTS/README/ENVIRONMENT/ARCHITECTURE
  in the same PR.

## 2026-11-24 — Session 7: slice v1 surface (owner direction)

- **D-PONG-037 — The slice ships no mod slash commands.** Owner
  direction 2026-11-24: the v1 slice exposes NO standalone command
  (no `/pong`, no `/register_to_tournament`): the Discord surface is
  the two core commands `/home` and `/admin` plus the platform's
  auto-generated mod menus (`menu:mod:pong` / `menu:mod:pong:admin`,
  botforge-services#377 — the developer declares nothing). The
  declaration's `commands:` list stays empty. The future flows
  (registration front door SC-PONG-001/002, enrollment, results) ride
  declared action buttons on the generated menus (wired through
  `wire_action` in the cog), not mod-declared top-level commands;
  the exact enrollment surface (RG-REG-2) is settled at step 3.

## 2026-12-04 — Session 8: the tournament-first restructure (owner direction)

The owner direction (session of 2026-12-04): the bot hosts SEVERAL
temporary, dated tournaments on an existing guild — pong today,
other types later (ladder, single/double elimination brackets) —
so the structure scales from the start. The mod stops being "one
permanent tournament with implicit seasons" and becomes a **type
provider**; every tournament is a provisioned instance.

- **D-PONG-038 — The tournament is an entity; the mod is a type
  provider.** A `tournament` is a registry entity (id, guild,
  type/provider mod, game, start and end dates, locale, settings,
  roster, channel template) — the generalization of the core's
  season registry; several tournaments run concurrently on one
  guild. Identity stays where it is (the game-level profile and
  the players forum, shared by every tournament); **enrollment**
  is always tournament-scoped and carries a tournament id, never
  an implicit "current season".
- **D-PONG-039 — Two-tier Discord structure.** The mod declares
  (1) ONE permanent **main category**: `annonces`
  (new-tournament discovery), `questions` (bot/general contract),
  `hall-of-fame` (forum), `admins` (staff; hosts the admin-only
  usage view), `casts` (global casters, all tournaments); and
  (2) a **tournament template** provisioned per instance. The
  per-tournament channels of D-PONG-030 are superseded; the old
  mod categories (ladder/tables/admin) do not come back.
- **D-PONG-040 — Tournament locale.** The wizard assigns the
  tournament's language (fr/en first): it drives the provisioned
  channel names (`$nom` templated per instance, e.g.
  `annonces-pong-s5`), the bot's replies inside the tournament
  perimeter (panels, cards, announcements), and the displayed
  handbook (a `{locale: url}` dict may be provided at creation;
  the other locales ride as secondary links). Outside the
  perimeter the guild locale keeps command.
- **D-PONG-041 — The tournament template.** One category per
  tournament instance: `annonces-$nom` (read-only megaphone),
  `helper` (minimal, action-oriented, GENERATED by the type from
  the tournament's data — never a dense manual; the full platform
  usage doc is admin-only in main's `admins` channel),
  `handbook` (the rulebook, in the tournament's locale),
  `questions` (this-tournament contract), `registrations` (the
  enrollment front door), `records` (bot-written result cards,
  D-PONG-033), `planification` (the pinned schedule board,
  D-PONG-046).
- **D-PONG-042 — Enrollment is tournament-scoped.** The Enroll
  button lives on the tournament's panel, pinned by the wizard in
  `registrations`; the consented flow targets that tournament
  (candidate → player), riding the game-level identity already
  linked through the core profile route (D-PONG-036).
- **D-PONG-043 — Roles: shared staff, ONE role per tournament.**
  Staff and Caster are permanent mod-level roles (the same
  operators everywhere); each tournament carries EXACTLY ONE
  participants role, granted at enrollment and KEPT after close
  as a veteran badge. Transitory states (candidate, waitlist)
  stay mod-level — no per-tournament transitory roles, no
  per-tournament staff roles.
- **D-PONG-044 — Divisions are data plus generated channels.** A
  division is a `division_id` on roster entries; pairing is
  constrained intra-division; per-division channels are GENERATED
  with member-level overwrites; a division is pinged through its
  own channel (an @here seen by its members only); re-tiering
  moves data, never Discord roles. Generalizes `semi_blocked`'s
  table groups (D-PONG-006). Below ~16 players, seeded brackets
  (D-PONG-007/013) suffice — divisions are for large or
  gap-heavy fields.
- **D-PONG-045 — One category per round.** Each round provisions
  its own category (e.g. "🏓 S5 · R2") holding its table channels
  (Discord has no sub-categories: the round category sits beside
  the tournament's category). Table channels keep D-PONG-014
  neutral names, tag both players at creation, grant pair + staff
  + casters (D-PONG-027). At round close the channels go
  read-only and MOVE to the mod's archive category; the empty
  round category is deleted.
- **D-PONG-046 — Planification is a board, not a forum.**
  Scheduling happens in the table channels (one topic per match,
  permissioned); `planification` is a text channel with the
  pinned bot-managed schedule board (one line per table,
  D-PONG-032). Reason: Discord forum posts carry NO per-post
  permissions (a post is visible to everyone who sees the forum)
  and posts cannot move between forums — unfit for private
  tables and round archiving. The "forum-style planning" note of
  the v1 declaration is superseded.
- **D-PONG-047 — Hall of fame: minted at close, fields declared
  by the type.** Main's `hall-of-fame` forum carries one post
  per tournament, minted by the close routine FROM the tournament
  record (signature footer, re-mintable on correction). The
  summary fields are declared by the TYPE: bracket types may
  declare a top 3; pong declares the champion only (no
  comparative standings ever, D-PONG-014). Content: type + logo,
  start/close dates, player count, matches played, the base
  civ/map preset links, and a link to the archived channels
  before purge. The post survives the tournament's data purge —
  it is the durable artifact.
- **D-PONG-048 — Removal is a tombstone; the hall never
  resurrects.** The post's ⚙️ Admin button opens a guarded
  confirmation; on confirm the post is deleted AND the record
  carries `hall_of_fame: suppressed`. Public silence (no
  announcement, no placeholder); ONE line in the staff journal.
  Background syncs only REFRESH existing posts — a missing post
  is never recreated automatically; re-creation is an explicit
  admin re-mint. "Remove" (tombstone) and "correct" (re-mint) are
  distinct actions.
- **D-PONG-049 — Retention 14 days, 7 when tight, headroom
  visible.** Archived tournament and round channels purge after
  14 days by default, 7 when the guild runs tight on channels;
  the wizard displays the guild's channel/category headroom and
  the tournament's projection (template + tables per round +
  divisions) so the operator picks with the numbers in sight —
  never a silent shortening.
- **D-PONG-050 — The logo rides the tournament record (extends
  D-PONG-028).** `logo_url`, editable after creation, renders on
  the final recap, the hall-of-fame post and the tournament's
  communications; the per-tournament `media-kit` channel is
  dropped.
- **D-PONG-051 — The hidden tournament ratings (ratchet, seeding,
  admin-only).** Every player carries a `tournament_elo` and a
  `tournament_elo_max` in the guild's `tournament:<guild>:ratings`
  namespace. First touch = the live elo (both fields); every profile
  refresh ratchets: `tournament_elo = max(tournament_elo, live_elo)`
  — the live elo only ever hovers around the real level, so a higher
  reading catches the tournament elo up in ONE step (the Marcel case:
  1200 in January, 1600 in May — no collapse to chase), a lower
  reading changes nothing. Match results walk the tournament elo
  (part D computes the deltas), the max tracks the peak. The ratings
  are admin-visible and admin-editable (audited override), never
  player-facing (D-PONG-027). The seeding formula generalizes
  D-PONG-007: `(2×tournament_elo + tournament_elo_max) // 3`, frozen
  on the roster entry at `start` — where every enrolled profile is
  refreshed at the SAME moment (one ranking snapshot for all the
  players, the owner's rule). Implemented in part A
  (botforge-services#488).
- **D-PONG-052 — The bulk import of an existing player base (roster
  candidates, consent preserved).** An admin may feed the registry an
  existing player base (CSV/JSON export of a Discord server's
  players): `import_candidates(tournament_id, players=[...])` lands
  every entry as a CANDIDATE — the consent gate stays closed, the
  enrollment itself remains a deliberate validation (a click, a
  confirmation), exactly as for a self-applied candidate. Live
  entries are kept untouched (never a downgrade), a departed entry
  reopens in place (the embedded id pair is the uniqueness). The
  ratings ratchet per imported player (D-PONG-051's first touch = the
  live elo when the import carries one). The import runs on a DRAFT,
  OPEN or ENROLLING tournament only ("an import lands before or
  during the enrollment"), is idempotent, requires a `discord_id` per
  entry, and returns `{"imported": n, "kept": m}` so the surface can
  offer a dry-run read before the real call. One batch, one audit
  line (`tournament.roster`, action `import`). Implemented in part A
  (botforge-services#488).

## Open

- (none — Q-PONG-001..007 are resolved by D-PONG-005..011,
  Q-PONG-002 by D-PONG-019.)
