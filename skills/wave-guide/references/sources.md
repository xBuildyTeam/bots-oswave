# Sources, and where the two guides disagree

Hand-written; `scripts/sync_from_sources.py` never touches this file.

## What the skill was built from

| Source | Path | Commit | Date |
| --- | --- | --- | --- |
| Wave desktop (consumer harness) | `xBuildyTeam/wave-desktop` `src/shared/appGuide.ts` (30,196 B, 154 lines) | `dc9c0aeabe86b5360f9b312d2a4aaf377f4e1d80` | 2026-11-26 |
| Wave Web (Wavey planner) | `xBuildyTeam/wave-web-app` `base44/shared/wavey-guide.ts` (9,232 B) | `d82ce686e6b942e27243a2aea0ede9b6d98abc9c` | 2026-11-29 |

Both are shipped inside the apps: the desktop harness loads the guide a few sections at a time (the
basics, the current screen, and up to two sections the question is about) and parses a single
` ```wave-do ` block per reply; Wave Web builds Wavey's `SYSTEM` text from `GUIDE` + `RULES` and expects
a JSON plan of `say`, `actions` and `refused`.

Generated from them by `scripts/sync_from_sources.py`:

* `screens.md` — the 12 `APP_GUIDE` sections, in app order (wave, web, bots, builder, dapps, build,
  cascade, vault, wallet, node, settings, assistant, admin).
* `actions.md` — `ACTION_KINDS` (18), `LOOKUP_KINDS` (9), `APPS_FOR_ACTIONS`, `SETTINGS_SECTIONS` and
  the `HARNESS_SPEC` verbatim.
* `web.md` — the `GUIDE` sections plus the planner's `RULES` verbatim.

Guide text is quoted, with two kinds of edit only: the UI-label lines that would otherwise read as an
instruction to the agent on a wallet — the user's Send TFUEL box, the Mint Card chip, and "it mints
the changed cards" — are rewritten so the user is the actor, and the generated file gets a header. Nothing is added.

## Drift: desktop `appGuide.ts` vs Web `wavey-guide.ts`

The two guides describe the same product from different seats. Concrete differences found:

* **Wallet vs Vault.** Desktop has no Wallet app: it was replaced by the **Vault** (Home, Memory,
  Migrate, Mint, Wallet, Agents, Train, Settings) with a super chat, the local engine `vaultd`,
  unlocking by password, Ask mode (Vault only / Vault + AI) and Dry run on by default. Wave Web's
  Wallet is just "Wave Wallet, credits and plans" — no unlock, no Dry run, no super chat.
* **Left rail.** Desktop: Web, Bots, dApps, Build, Cascade, Favorites, then System (Admin, Wave Node,
  Vault, Settings, Wavey). Web: Web, Bots, dApps, Build, Cascade, Wallet, Settings (Admin) — no Vault,
  no Wave Node, no Favorites group, and a search box in the top bar instead of a desktop address bar.
* **Bot name limit.** Desktop Info: name up to **24 characters**. Web: **max 60**.
* **Card sizes.** Desktop builder: cards **2,200 bytes** each. Web: private cards **max 1,800 bytes**,
  public cards **max 4,096 bytes**.
* **Builder "Talk to".** Desktop: Maker / Wave helper / **Test the bot**. Web: My bot (owner preview) /
  Maker / Wave helper — same switch, different first option.
* **Rules tab.** Desktop: chat mode (public or private with an allow list), free questions per person
  per day, max answers per day, open hours + away message, "Price and payout (paid answers are off for
  now)". Web adds a **signed-out visitor cap (default 200 a day)** and says paid bots need a price and a
  payout wallet, without the "off for now" caveat.
* **Maker chips.** Desktop lists "Fill empty tabs / From recipe", "Check for new templates" (13
  templates) and the 20x20 pixel editor (Face/Thinking/Sleeping, Mark eyes/mouth, eyelid and
  talking-mouth colors, Canvas White/Black, Float/Swirl). Web keeps the pixel design and 20x20 grid but
  compresses Customize to color, animation (idle, swirl, stretch, none) and an optional avatar (NFT or
  image, "public even when memory is private").
* **dApp creator limits.** Web gives the numbers: name **max 40**, pitch **max 140**, up to **6 tags**,
  description **max 1000**, up to **3 screenshots**, and says "Phase 1: admins only; other accounts see
  Coming soon". Desktop lists the same steps plus a **12-template design recipe**, a Saved indicator and
  a Guided switch, and does not mention the admin-only phase.
* **Wave Trainer backups.** Desktop: Make it yours › Back up to my wallet / Restore from my wallet,
  as a private card in the To mint tray. Web: "Backups need Wave desktop for now".
* **Trainer on-chain references.** Web: listing `v3:389`. Desktop: listing `v3:389`, manifest
  `v3:388`, files `v3:376-385`.
* **Wave Command.** Both: 15 chunk cards `v3:360-374`, manifest `v3:375`. Web quotes the fingerprint
  prefix `5d4d4e41…3e65`; desktop adds that the app refuses a base whose fingerprint does not match, and
  documents the Wallet's Wave Command box, Plan it, "Review in wallet", nicknames and shortcuts, and
  "Use my Wave Trainer backup".
* **Actions available to the assistant.** Desktop: 18 action kinds (adds `settings`, `inbox_to_mint`,
  `core_idea`, `core_add`) and 9 read-only lookups. Web: 14 plan actions, **no lookups**, plus a
  `refused` list the desktop block does not have.
* **Cascade.** Desktop documents the shelf (Pinned, Sets, Bots, Mine), the canvas, Start (CHIEF), Chat,
  Run timeline, Handoff data, Team chat, paid bots blocked and Schedule locked. Web has one sentence:
  "a chief bot plans, the team works in steps, and you approve".
* **Build.** Desktop: Cards/Memory Manager, Projects, Wave Sites, Migration (Connect, Scope, Plan,
  Waves, Report), Games, plus NFT / Smart Contract / Launch Pad (coming soon), Import from ChatGPT,
  Claude, Gemini Takeout, Superagent, Hermes, Inbox and To mint. Web: one line — "cards, projects, Wave
  Sites, migration and games. It never makes bots or dApps."
* **Admin.** Desktop has a full Admin app (projects, builds, ratings, reports, specs, history,
  proposals, backups, Admin chat, `core_idea` / `core_add`). Web only mentions "Settings (Admin for
  admins)".
* **Web app itself.** Desktop's Web is an address bar for Theta content (`v3:154`, `wave.theta`,
  `bots.theta`, `dapps.theta`). Wave Web describes itself as a read-only search engine and browser.
* **Share & embed.** Desktop: link `web.oswave.io/b/<name>` + QR, Widget (Inline/Button, Light/Dark/
  Auto, code pinned to the widget's sha256), Iframe, and a bot needs a `.bots.theta` name to be shared.
  Web: link `/b/<label>`, widget and embed code, embeds run from `web.oswave.io`.

Where the two disagree the skill follows the **desktop** guide for desktop behaviour and the **web**
guide for Wave Web behaviour, and says which app it is describing. Anyone regenerating the references
should re-read this list: the drift is the first thing a future sync will change.
