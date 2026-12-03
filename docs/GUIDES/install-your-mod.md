# Install your mod on your Discord server (from a Mistral session)

You own a mod (rostered in [CONTRIBUTORS.md](../../CONTRIBUTORS.md)) and
want it live on your test server. You never run anything: your Mistral
session performs every operation through PR-comment commands, and you
click only what the scope guard reserves to you (PR review, approvals).

**Audience:** a mod's owner \u2014 human. The session reads this page the
same way and executes the steps for you.

## The taxonomy in one breath (read this first)

| Kind | What it is | Examples | Weight |
|---|---|---|---|
| **mod** | a content world that requires its **own dedicated server** | kingdoms, pong | heavy: server provisioning, channel tree, roles |
| **plugin** | an activatable feature on any server | clans, team maker, ladder, tournament | light: no dedicated server, no tree (planned \u2014 see below) |
| **game** | a game and its data providers (a scope, not a server) | aoe2 | a channel scope + the provider data |
| **JeanJack** | the bare platform | \u2014 | zero mods, any subset of plugins |

**A server runs 0 or 1 mod, never several** \u2014 the console refuses a
multi-mod install outright. Installing with no mod at all (the bare
platform plus its games) is a perfectly normal run.

## The dependency chain is implicit \u2014 never name what the conf already knows

A mod's declaration (`modules/mods/<mod>/conf/mod.yaml`, the
`required_games:` key) **is** the dependency chain: installing
`kingdoms` installs `aoe2` along, and uninstalling `aoe2` is refused
while `kingdoms` is active. The console reads the conf and propagates
for you:

```text
/console <env> install <guild_id|all> --mods kingdoms
# \u2713 enough \u2014 aoe2 rides the required_games chain; do NOT pass --games aoe2
```

Pass `--games` only for a game **no installed mod requires**. Plugins
are not implemented yet; when they land (#466) the grammar gains
`--plugins=<p1,p2>` \u2014 a light activation (no nuke, no tree), gated by
the active mod's `forbidden_plugins`/`required_plugins` and
specializable by it (pong activates tournament with its own rules).
The kinds stay distinct in the grammar: mods install, plugins
activate.

## The flow \u2014 five steps, all from the PR comments

1. **Prereqs (one-time, per mod):** your roster entry claims the mod in
   its `owns` column; the mod's declaration and docs exist; your PR on
   `botforge-services` is open; your guild is on your env's allowlist
   (`BOTFORGE_TEST_GUILD_IDS`).
2. **Deploy your PR:** ask the session \u2014 it posts `/deploy` on the PR
   (your personal env is the default target; `/deploy test` for the
   shared env). The tracking comment carries the image and the run
   link; the session verifies the healthchecks.
3. **Install the mod:** the session posts
   `/console <env> install <guild_id|all> --mods <mod>` (or without
   `--mods` for the bare platform). One command per comment; the ack
   table reports each step.
4. **After a full reset only** (rebuilding a guild from scratch), the
   session chains the repair actions, in order:
   `/console <env> nuke <guild|all> --confirm NUKE` \u2192
   `/console <env> reset-data <guild|all>` \u2192 the install \u2192
   `/console <env> ensure-tree <guild|all>` \u2192 `/restart <env>`.
   Every action is **idempotent** \u2014 replaying changes nothing.
5. **Validate in Discord:** the mod's folder (category), its channels
   and roles, the pinned panels; you confirm the behavior on your
   test server \u2014 that click is yours.

## The grammar, current and planned

| Command | Notes |
|---|---|
| `/console <env> install <guild\|all> [--mods m] [--games g1,g2]` | 0 or 1 mod \u2014 more is refused; games implied by the mod's conf chain |
| `/console <env> nuke <guild\|all> --confirm NUKE` | destructive, needs the explicit token |
| `/console <env> reset-data <guild\|all>` | wipes the guild's persisted data only |
| `/console <env> ensure-tree <guild\|all>` | re-provisions the platform scopes (the reset-data inverse) |
| `/console <env> clean-managed <guild\|all>` | deletes only what the bot created |
| `--plugins=<p1,p2>` | **planned** (#466) \u2014 plugin activation on the same install action |
| `/console-mod <mod> <action> --param=value` | **planned** (#422) \u2014 per-mod actions from the registry |

Hard rules: `/console` **never runs on prod** (the grammar refuses
before any dispatch); every action is gated by the roster authority
matrix (`console-ops` capability) and the env's guild allowlist.

## Who does what

| You (the human) | Your session |
|---|---|
| Ask ("installe kingdoms sur mon serveur de test") | Posts the `/deploy` and `/console` comments, waits for each verdict, reads the tracking tables back to you |
| Review/approve the PR (CODEOWNERS) | Drives CI green, verifies the deployment healthchecks |
| Validate the behavior on Discord | Replays the idempotent chain, collects the proof for the PR |
