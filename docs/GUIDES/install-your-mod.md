# Install your mod on your Discord server (from a Mistral session)

You own a mod (rostered in [CONTRIBUTORS.md](../../CONTRIBUTORS.md)) and
want it live on your test server. You never run anything: your Mistral
session performs every operation through PR-comment commands, and you
click only what the scope guard reserves to you (PR review, approvals).

**Audience:** a mod's owner — human. The session reads this page the
same way and executes the steps for you.

## The taxonomy in one breath (read this first)

| Kind | What it is | Examples | Weight |
|---|---|---|---|
| **mod** | a content world that requires its **own dedicated server** | kingdom, pong | heavy: server provisioning, channel tree, roles |
| **plugin** | an activatable feature on any server | clans, team maker, ladder, tournament | light: no dedicated server, no tree (planned — see below) |
| **game** | a game and its data providers (a scope, not a server) | aoe2 | a channel scope + the provider data |
| **JeanJack** | the bare platform | — | zero mods, any subset of plugins |

**A server runs 0 or 1 mod, never several** — the console refuses a
multi-mod install outright. Installing with no mod at all (the bare
platform plus its games) is a perfectly normal run.

## The dependency chain is implicit — never name what the conf already knows

A mod's declaration (`modules/mods/<mod>/conf/mod.yaml`, the
`required_games:` key) **is** the dependency chain: installing
`kingdom` installs `aoe2` along, and uninstalling `aoe2` is refused
while `kingdom` is active. The console reads the conf and propagates
for you:

```text
/console <env> install <guild_id> --mods kingdom
# ✓ enough — aoe2 rides the required_games chain; do NOT pass --games aoe2
```

**Install targets the ASKED guild, never `all`**: a mod install is a
per-server decision — pass the guild id, not the allowlist-wide `all`
(that form is for env-wide repair runs only).

Pass `--games` only for a game **no installed mod requires**.

Two more install-time dials:

- **`--lang=fr`** forces the provisioning language of the run (the
  created channel/category names); without it the run speaks the
  server's own language (`guild.preferred_locale`) — English by default.
- **`--categories=games/aoe2,bot`** names the desired platform scopes:
  the install diffs them against the current tree and converges — the
  listed scopes are ensured, the granted-but-unlisted ones are
  deprovisioned. No nuke, no reset, idempotent: replay converges to
  zero change. The allowlist is closed — an unknown scope is refused.

**Private mods** (the declaration's `private: true`, kingdom first):
only a global bot admin or the mod's owner may install them — both
console surfaces enforce it (the Discord catalog's Install button
checks `owner_discord_ids`; the PR-comment gate checks the roster
against the declaration and refuses before any dispatch). Plugins
are not implemented yet; when they land (#466) the grammar gains
`--plugins=<p1,p2>` — a light activation (no nuke, no tree), gated by
the active mod's `forbidden_plugins`/`required_plugins` and
specializable by it (pong activates tournament with its own rules).
The kinds stay distinct in the grammar: mods install, plugins
activate.

## The one-command reinit: `discord-init`

Everything below chained in ONE run — `/console <env> discord-init
<guild|all> --confirm REINIT [--games=…] [--mods=<one>] [--lang=fr]
[--categories=…]` — nuke, reset-data, install, ensure-tree, each step
logged in the same narrative, the menus pinned and the players forum
seeded LIVE (no bot restart), the whole chain idempotent (a failure
stops at its step; re-running the same command resumes). The
`--confirm REINIT` token is the destructive gate — without it the
command refuses before touching anything; the game/mod names are
validated against the registry BEFORE the first destructive step
(unknown name = upfront refusal).

## The flow — five steps, all from the PR comments

1. **Prereqs (one-time, per mod):** your roster entry claims the mod in
   its `owns` column; the mod's declaration and docs exist; your PR on
   `botforge-services` is open; your guild is on your env's allowlist
   (`BOTFORGE_TEST_GUILD_IDS`).
2. **Deploy your PR:** ask the session — it posts `/deploy` on the PR
   (your personal env is the default target; `/deploy test` for the
   shared env). The tracking comment carries the image and the run
   link; the session verifies the healthchecks.
3. **Install the mod:** the session posts
   `/console <env> install <guild_id|all> --mods <mod>` (or without
   `--mods` for the bare platform). One command per comment; the ack
   table reports each step.
4. **After a full reset only** (rebuilding a guild from scratch), the
   session chains the repair actions, in order:
   `/console <env> nuke <guild|all> --confirm NUKE` →
   `/console <env> reset-data <guild|all>` → the install →
   `/console <env> ensure-tree <guild|all>` → `/restart <env>`.
   Every action is **idempotent** — replaying changes nothing.
5. **Validate in Discord:** the mod's folder (category), its channels
   and roles, the pinned panels; you confirm the behavior on your
   test server — that click is yours.

## The grammar, current and planned

The COMPLETE command reference (every action, every option, every
other PR-comment command) lives in
[console-commands.md](console-commands.md).

| Command | Notes |
|---|---|
| `/console <env> install <guild\|all> [--mods m] [--games g1,g2] [--lang fr] [--categories games/aoe2,bot]` | 0 or 1 mod — more is refused; games implied by the mod's conf chain; `--lang` forces the provisioning language; `--categories` converges the platform tree to the listed scopes |
| `/console <env> nuke <guild\|all> --confirm NUKE` | destructive, needs the explicit token |
| `/console <env> reset-data <guild\|all>` | wipes the guild's persisted data only |
| `/console <env> ensure-tree <guild\|all>` | re-provisions the platform scopes (the reset-data inverse) |
| `/console <env> discord-init <guild\|all> --confirm REINIT` | the ONE-command reinit: nuke + reset-data + install + ensure-tree (needs the REINIT token; idempotent, resumable) |
| `/console <env> clean-managed <guild\|all>` | deletes only what the bot created |
| `--plugins=<p1,p2>` | **planned** (#466) — plugin activation on the same install action |
| `/console-mod <mod> <action> --param=value` | **planned** (#422) — per-mod actions from the registry |

The `<guild|all>` parameter is the target: one guild id, or `all` for
every guild on the env's allowlist (`BOTFORGE_TEST_GUILD_IDS` — the
CLI refuses anything outside it, fail-closed).

Hard rules: `/console` **never runs on prod** (the grammar refuses
before any dispatch); every action is gated by the roster authority
matrix (`console-ops` capability) and the env's guild allowlist.

## Who does what

| You (the human) | Your session |
|---|---|
| Ask ("installe kingdom sur mon serveur de test") | Posts the `/deploy` and `/console` comments, waits for each verdict, reads the tracking tables back to you |
| Review/approve the PR (CODEOWNERS) | Drives CI green, verifies the deployment healthchecks |
| Validate the behavior on Discord | Replays the idempotent chain, collects the proof for the PR |
