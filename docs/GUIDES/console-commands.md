# The console commands — the complete reference

Every PR-comment command the platform answers, with its exact grammar,
its gates and its semantics. The audience is the humans AND their
agent sessions: this page is what a session loads to drive an
environment without touching Discord.

**Where the commands live:** PR or issue comments on
`botforge-services` (the `Ops commands` workflow watches them). One
command per comment. The workflow resolves the requestor's roster alias
(CONTRIBUTORS.md — never a @mention, no pings), acknowledges with a
tracking comment carrying the run links, then dispatches to
`botforge-infra` where the target environment's own runner executes it.

**The two golden gates (fail-closed, before any dispatch):**

- the **roster authority matrix** — each command maps to a capability
  (`console-ops`, `env-logs`, `env-control`, `rollback`, `db-dump`,
  `env-reset`) and the requestor's roles decide;
- the **guild allowlist** — `BOTFORGE_TEST_GUILD_IDS` on each env; the
  CLI refuses anything outside it. `/console` **never runs on prod**
  (the grammar refuses before any dispatch).

## The `/console` family — the guild's Discord state

`/console <env> <action> <guild_id|all> [options]`

| Action | What it does | Destructive? |
|---|---|---|
| `clean-managed` | Deletes only what the bot created (channels, categories, roles it provisioned) | yes (no token) |
| `nuke` | Deletes the guild's channels, categories and provisioned roles | **yes — needs `--confirm NUKE`** |
| `reset-data` | Wipes the guild's PERSISTED data (channels store, guild_access, guild_settings, pins registry, registrations…) — **the locale survives** | yes (no token) |
| `install` | Grants games/mods and provisions their surfaces (roles, folder, channels) — the desired state | no — idempotent |
| `ensure-tree` | Re-provisions the platform scopes: the channels, the pinned menus, the mirror posts | no — idempotent |
| `discord-init` | The one-command reinit: nuke → reset-data → install → ensure-tree, one narrative, resumable at the failing step | **yes — needs `--confirm REINIT`** |

### The install options (also valid on `discord-init`)

| Option | Semantics |
|---|---|
| `--mods <one>` | **A server runs 0 or 1 mod — more is refused outright.** A mod's `required_games` chain is implicit: `install --mods kingdom` installs `aoe2` along; never name what the conf already knows. A PRIVATE mod (`private: true`, kingdom first) installs only for a global bot admin or its declared owner. |
| `--games g1,g2` | Only for a game **no installed mod requires** (the chain covers the rest). |
| `--lang fr` | Forces the provisioning language of the run (categories, channels, posts). Without it: the guild's own language (`guild_settings.locale`, then `guild.preferred_locale`), English by default. The language is a **parameter of the nuke** — nuke resets it, every other action conserves the stored one. |
| `--categories games/aoe2,bot` | The desired platform scopes, closed allowlist: the install **diffs against the current tree and converges** — the listed scopes are ensured, the granted-but-unlisted ones are deprovisioned. No nuke, no reset, replay converges to zero change. |
| `--plugins p1,p2` | **Planned** (#466) — plugin activation (a plugin is an activatable feature, a mod is a dedicated-server world). |

### `<guild_id|all>`

The target: one guild id, or `all` for every guild on the env's
allowlist. **An install targets the ASKED guild, never `all`** — `all`
is for env-wide repair runs only.

### Idempotence and resumption

Every action is idempotent (replay changes nothing) and `discord-init`
is **resumable**: a failure stops at its step, the log names it, and
re-running the same command resumes the chain. The run needs room: the
mirror forums seed one thread per entity and Discord rate-limits thread
creation hard (429, minutes-long retries) — the workflow carries a
25-minute step budget for it.

### The reference run

```text
/console merlin discord-init 1556420786720473178 --confirm REINIT \
  --games aoe2 --lang fr --categories bot,games,games/aoe2,mods
```

## The environment family

| Command | What it does | Capability |
|---|---|---|
| `/deploy <env>` | Deploy the PR's branch to an env (a personal env is the default target for its owner) | deploy |
| `/logs <env> [--service <svc>]` | Read the env's logs (the filter takes the listed names) | env-logs |
| `/status <env>` | The env's stack status | env-logs |
| `/start`, `/stop`, `/restart <env>` | Stack lifecycle | env-control |
| `/seed <env>` | Run the env's seed job | env-control |
| `/rollback <env>` | Re-pin and redeploy the previous state | rollback |

## The destructive data family

| Command | What it does | Capability |
|---|---|---|
| `/dump-db <env>` | Dump the env's database | db-dump |
| `/reset-env <env>` | Reset the environment (self env only; ops anywhere) | env-reset |
| `/clean-env <env>` | Clean the environment's strays | env-reset |
| `/clear-db <env> <collections>` | Clear named collections (at least one name required) | db-reset |

**Never on prod** — the destructive family refuses before any dispatch.

## How the pieces relate

- **The deploy pin**: `main`'s CI builds `branch-main-<ts>-<sha7>`;
  pushing a state commit on `deploy/<env>`
  (`envs/<env>/state/botforge-bot.yml`) deploys that exact image.
- **The help**: `WORKFLOWS.md` carries the per-workflow details; the
  `pull-request-ops` skill is the agent-side procedure that drives
  these commands; the `diagnose-deploy` skill takes over when a run
  fails.
- **The install story**: [install-your-mod.md](install-your-mod.md) is
  the mod owner's quickstart built on this reference.

## Adding or changing a command

The grammar is enforced at THREE layers, fail-closed each time: the
`Ops commands` workflow (botforge-services, comment parsing + roster
gate), the `env-console` workflow (botforge-infra, input validation),
and the CLI itself (`botforge.cli.console_ops` — the allowlists, the
confirm tokens, the registry reads). A new command updates all three,
its capability row in this table, the roster matrix
(CONTRIBUTORS.md), the skill's table and this page — in the same PR.
