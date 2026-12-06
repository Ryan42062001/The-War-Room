# The War Room

The War Room is the fantasy draft tool I wanted beside me during an ESPN draft: one screen for the board, my roster, the next turn, and the decisions that actually matter.

It is built for redraft PPR leagues. FantasyPros expert consensus rankings establish player value, while ESPN board rank and ADP help estimate whether a player is likely to make it back. The recommendation engine keeps those jobs separate—market behavior can change the timing of a pick, but it does not rewrite the player rankings.

[Open The War Room](https://ryan42062001.github.io/The-War-Room/)

## Development workflow

Active development uses [Speed Workflow V2.1](docs/WORKFLOW.md): one coherent phase branch/PR, push-based FAST CI, whole-phase preview, deliberate exact-head FULL CI, risk-based independent audit, explicit merge authorization, and separate production deployment.

Retired Workflow V3/V3.5 task/control-plane material is preserved under `.history/workflow-v3-5/` and is no longer active governance.

WR-P01 — ESPN Board-Fallback Reliability Gate is closed. The next planned phase is **WR-P02 — Draft-Day UX & Command Center**, beginning a product-value roadmap focused on faster on-the-clock decisions, smarter recommendations, league personalization, pre-draft planning, data freshness, synthetic simulation, and a production-season baseline. Structured Direct remains an optional unverified backlog item rather than a roadmap dependency.

## What it does

- Tracks every player as available, taken, or mine
- Builds a live roster and highlights remaining starter needs
- Recommends a pick using ECR value, roster construction, scarcity, and market timing
- Estimates next-turn survival using ESPN board rank and ESPN ADP when available
- Handles snake-draft settings from 2–20 teams and 5–30 rounds
- Saves separate draft sessions in the browser
- Produces a post-draft report with value, lineup, and waiver-watch notes
- Syncs ESPN mock and live drafts through the optional Chrome companion

## Ranking approach

The board is intentionally opinionated about which source answers which question.

| Question | Source |
| --- | --- |
| How good is the player? | FantasyPros Top-20 Draft Experts PPR ECR |
| What if a deeper player is missing? | Broader FantasyPros PPR ECR |
| When will ESPN rooms take him? | ESPN default PPR board rank, then ESPN PPR ADP |
| What if ESPN market data is unavailable? | FantasyPros PPR ADP |

The generated dataset currently contains 717 searchable players. ADP-only players remain searchable depth; the app does not invent an ECR for them.

## Using the board

1. **Position Tiers** is the default draft-day view. WR, RB, QB, and TE are split into their FantasyPros consensus tiers, with K/DST kept in a compact endgame section.
2. Use the top decision strip for the best overall player, the best player at each main position, and the distance to your next pick. Tier headers show how many players remain and flag closing or exhausted tiers.
3. Switch to **Overall** whenever you want the original full ranking table or need to customize the source board.
4. Set the league size, draft slot, and number of rounds in **Draft Position**. Leave **Taken** selected for normal picks; choose **Mine**—or press `M`—before selecting your own player.
5. Open **My Draft** to check lineup construction, pick history, value, and bye-week concentration. Expand **Recommended Pick** or **Board Pressure** when you want the supporting detail.

The Position Tiers view is derived from the same authoritative FantasyPros rows used by scoring, ESPN reconciliation, persistence, and recommendations. It does not create a second ranking system or move the engine-owned source rows.

The **ESPN Mkt** column shows ESPN's default board rank (`#127`, for example). If the companion supplies live ESPN ADP, the cell shows both as `#127 / 118.4`. Players missing from ESPN's market data fall back to FantasyPros ADP and say so in the cell tooltip. **Val** is the active ESPN market position minus FantasyPros ECR, so a positive number means ESPN may let that player fall later than expert consensus.

Everything is stored locally in the browser. **New Draft** creates an isolated session, and **Delete Draft** removes only the selected session after confirmation.

## ESPN Companion

The Chrome companion can read the open ESPN draft room and send a complete pick snapshot to The War Room. Draft settings can be changed from either the website or extension; the two stay synchronized.

To install it locally:

1. Open `chrome://extensions`.
2. Enable **Developer mode**.
3. Choose **Load unpacked**.
4. Select `extensions/espn-companion` from this repository.
5. Refresh both ESPN and The War Room after installing a new version.

### Troubleshoot ESPN sync

1. **Check the connection.** Open the ESPN draft room and The War Room in Chrome. Confirm both show as connected in the Companion popup, then press **Rescan ESPN** once the draft room finishes loading. After updating the extension, select **Reload** on its card in `chrome://extensions` and refresh both tabs.
2. **Check the source.** In the popup's **Live capture** panel, **Structured page state** and **Network observation** show where the Companion has observed structured data. A **REST snapshot** can help recover picks. Structured Direct still needs live validation. If **Board fallback** is the only active source, open ESPN's **Board** or **Pick History**, then press **Rescan ESPN**. Fallback reads visible picks and uses the configured league size and draft slot to determine which picks are yours.
3. **Check the counts.** Compare **Captured**, **Applied**, and **Unmatched** after the first few picks. If Captured stays ahead of Applied, refresh The War Room and press **Rescan ESPN** again. If a player is unmatched, verify the pick in ESPN and mark the player manually in The War Room. Use **Copy diagnostics** to collect the sync counts, source, missing pick numbers, and version details if the problem persists. Keep private draft and account details out of shared reports.

See the [companion guide](extensions/espn-companion/README.md) for more detail.

## Running locally

The project is a static site, so any basic local server works:

```powershell
python -m http.server 8000
```

Then open `http://localhost:8000`.

Install the development dependency and run the full verification suite with:

```powershell
npm install
npm test
```

The test suite checks JavaScript syntax, the protected FantasyPros dataset baseline, the Chrome companion, board integrity, recommendation scenarios, persistence, ESPN reconciliation, and responsive behavior.

## Project map

```text
index.html                         Page structure and draft-day controls
style.css                         Responsive interface and visual system
js/                               Production UI, sync, ranking, state, scoring, and recommendation modules
script.js                         Small production bootstrap loaded after js/ modules
war-room-config.js                League and recommendation configuration
fantasypros-2026-data.js          Generated browser dataset
developer-tools.js                Simulations and regression diagnostics
data/                              Ranking sources and generated master data
scripts/                           Dataset builder and automated browser tests
extensions/espn-companion/        Chrome extension for live ESPN sync
AGENTS.md                          Ranking policy, architecture notes, and roadmap
```

## Updating rankings

Use **Update Rankings** in The War Room toolbar for the two live-market maintenance paths:

- Import the current FantasyPros 2025 Draft Accuracy Top-20 PPR CSV. The War Room validates the player pool and retains broad ECR for deeper players.
- Ask Companion 0.8.11 or newer to refresh ESPN PPR board rank and ADP from an open ESPN draft page.

The browser stores a validated FantasyPros overlay locally. **Restore bundled rankings** returns to the repository snapshot. ESPN market data changes survival timing only; it never replaces FantasyPros ECR as player value.

Source CSVs live in `data/`. After replacing the FantasyPros exports, rebuild and validate the board:

```powershell
node scripts/build-fantasypros-2026.mjs
npm run test:dataset
npm run test:browser
```

The baseline is hash-protected so an accidental ranking change fails loudly instead of quietly changing draft behavior.

## A note on recommendations

This is a draft assistant, not a projection of the season. Injuries, depth-chart changes, league scoring, and personal risk tolerance still matter. The app explains why it prefers a player and keeps recommendation-audit evidence from completed mocks, but it never tunes its own weights automatically.

Built for draft day, tested with ESPN mocks, and always meant to leave the final call with the person on the clock.
