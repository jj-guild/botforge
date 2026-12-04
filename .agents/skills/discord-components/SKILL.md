---
name: discord-components
description: Build Discord components the right way (discord.py / Components V2) — each component (button, select, modal, Label, action row, emoji, timestamp), the wire traps that fail silently, and the patterns to follow. Generic and reusable in any bot project.
---

# Discord components — how to build, pitfalls, patterns

## How to build each component

- **Button** — `discord.ui.Button` with a stable `custom_id`; dispatch at click time. Register persistent views at bot setup so restarts keep the callbacks.
- **Select** — a select occupies a **whole action row**: never two selects in one row. Create the row **inside** the loop, one row per select — a row created before the loop and re-fed each iteration accumulates children and fails at render with `maximum number of children exceeded`.
- **Modal** — subclass `discord.ui.Modal` **and define `async def on_submit`**: a Modal without `on_submit` opens fine, then the submit dies with "interaction failed" and leaves zero logs. Cap: 5 top-level components per modal (a Label counts as one).
- **Label (type 18)** — wraps a select or a text input inside a modal: `discord.ui.Label(text=..., component=select)`. A **bare select in a modal is rejected** by the API (50035, `type must be one of (4,)`); the Label-wrapped one works. A TextInput label is capped at 45 characters. An optional select needs `required=False` + `min_values=0` (the API rejects `min_values=0` on a required component).
- **Emojis** — only API-validated symbols. Discord silently rejects unknown U+1F5xx symbols with 50035 (Invalid emoji) — one bad codepoint can kill buttons in production while the whole test suite stays green. Keep an allowlist and validate any new symbol live before adding it; a guard test should fail the build on unallowlisted 1F5xx codepoints.
- **Timestamps** — use the `<t:...>` mention format, never pre-formatted date strings.

## The Components V2 budgets (stated together, checked together)

- **40 components TOTAL per message**, nested included — a Container's children count, a Media Gallery counts as **1** (its items are not components). A rich deck of cards blows it with a 50035 nobody traces back here.
- **4000 characters** of shared text budget across every Text Display of the message.
- Each Separator counts toward the 40 — never two consecutive separators for "more space".

## The V2 component reference (brick by brick)

- **Container (type 17)** — the modern embed: `accent_color` (int — hex→decimal, `0x5865F2`), spoiler container (`spoiler=True`), **never nested inside another Container** (50035); several per message allowed, each keeps its own color.
- **File (type 13)** — `attachment://name` ONLY (never `https://`); one file per component; an attachment NOT referenced by a component is never shown.
- **Section (type 9)** — 1–3 Text Displays + a REQUIRED accessory (Thumbnail or Button). Text alone does not make a Section — that is a bare Text Display.
- **Thumbnail (type 11)** — Section accessory only, images only; `description` = the alt text (accessibility, 1024 max) — `user.display_avatar.url` for avatars.
- **Media Gallery (type 12)** — 1–10 items; per-item spoiler. The items are NOT components (the gallery counts as 1 toward the 40 budget).
- **Separator (type 14)** — `divider` (default `True`) + `spacing` (`1` small, `2` large).
- **Text Display (type 10) cheat sheet** — `#`/`##`/`###` headings, **`-#` subtext** (small grey — card credits), `<t:...:R>` relative timestamps, lists, quotes.

## The V2 foundations (written once, true everywhere)

- **The flag `32768` (`1 << 15`)** — a V2 message carries NO `content`/`embeds`/`poll`/`stickers`; a V2 message STAYS V2 (an edit never reverts it); ephemeral adds `64` → `32832`.
- **`id` vs `custom_id`** — `id` addresses a component WITHIN the message (targeted edits — the staleness-refresh machinery); `0` = empty; `custom_id` is what a click returns.
- **The V2-vs-embeds table**: `content` → Text Display, embed → Container, one-image+thumbnail → Media Gallery + Section accessories, buttons anywhere, fixed order → free order.

## Mention safety (`allowed_mentions`)

A mention inside a Text Display **NOTIFIES like a regular message**. Any card that names users or roles (candidate dashboards, enrollments, credits) must set `allowed_mentions: {parse: []}` — unless the ping IS the feature.

## Wire traps (all fail silently)

- **The 3-second rule.** Discord invalidates an interaction ~3 s after it fires → `NotFound 10062 (Unknown interaction)`. Ack first (`defer()` or an in-place `edit_message`), do the slow work after, answer via followup.
- **One ack per interaction.** Never defer twice: the second raises `InteractionResponded` and the click dies silently. A dispatcher callback that delegates to sub-handlers must NOT defer if those handlers own their ack.
- **custom_id must match its own template.** A constant id against a template that expects a pattern raises `ValueError` at every rebuild — the control dies at first click, silently. Keep templates and emitted ids consistent; a test resolving the constants against the templates catches it at build time.
- **A silent failure with empty logs = the dispatch never happened.** The interaction never reached a callback: a modal nobody submits, an id nobody matches, a component nobody registered. Grep the dispatch path (modal `on_submit`, template vs custom_id, view registration) before suspecting backend services.
- **A modal submit refreshes the message it came from.** Capture `interaction.message` at the click, then `origin.edit(view=fresh)` at submit. Never send a second copy of the view; if the origin is gone, answer with plain text. Never edit a Components V2 message through `content` (50035) — edit through a View/container.
- **Never open a modal from a modal** — chain through an ephemeral message.
- **A `-#` subtext line eats its leading whitespace.** Discord's renderer trims the gap after the `-#` prefix \u2014 regular spaces AND `\u00a0` nbsp both vanish (a line that reads aligned in the source renders flush left), and an inline-code span of spaces shows as a visible boxed token, not an indent (owner 2026-11-23, the match cards' elo lines). The invisible fixed-width decal is the braille blank `\u2800`: a glyph, not whitespace, never trimmed, renders as a blank. Repeated per column: `"\u2800" * n`.

## Patterns to follow

- **Admin gating on public posts**: one visible ⚙️ button opens an ephemeral management view, checks the permission at click time, and greys out dangerous actions by state — dangerous buttons are never exposed on a public surface.
- **Pinned menus are static**: their buttons open ephemeral views for navigation; the pinned message is edited in place when content changes; clicking a pin answers with an ephemeral and never moves the pin.
- **Build-time guards**: a small architecture test suite fails the build on the trap shapes above (unallowlisted emoji codepoint, Modal subclass without `on_submit`, double-defer shape, more than one select per action row, custom_id/template mismatch).
