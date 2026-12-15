# Season Board

A board for Yahoo 9-category head-to-head fantasy basketball: weekly and rest-of-season category odds, plan labels (target, secure, hold, punt), free-agent and trade ideas.

This repo holds only the page. League data lives in a separate private repo of your own, which this page reads and writes through the GitHub API with a token you paste once. Nothing league-specific is in this code.

## How data gets in

1. The **Season snippet** (in the page's ? panel) runs in DevTools on a Yahoo league page. It reads the league, then commits `leagues/<league>-<id>/snapshot.json` and `summary.md` to your data repo.
2. **This page** reads the newest snapshot for each league from that repo, and saves back what you change:

| File in `leagues/<league>-<id>/` | Written by |
| --- | --- |
| `snapshot.json`, `summary.md` | the Season snippet, every run |
| `settings.json` | this page, when you paste the league settings snippet's output |
| `plan.json` | this page: plan labels and games-left numbers |
| `board.json` | this page: what it shows, so an assistant can read it |

The page checks for new commits when you come back to it, and every two minutes while it's open.

## Setup

1. Make a fine-grained GitHub token with **Contents: read and write** on your data repo only.
2. Open the page and paste the repo name and token. Both stay in that browser's local storage. A token that can only read works too: the board shows everything, and your plan changes stay in that browser.

The same file also runs as a claude.ai artifact, where it uses the artifact's own store instead of git.
