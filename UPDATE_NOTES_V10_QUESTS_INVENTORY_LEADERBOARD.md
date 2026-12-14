# War Word Battle — UI and gameplay update

- Retired Black Kit and White Kit from shop, inventory, wheel rewards, header, and battle UI. Legacy saved inventory entries are removed on load.
- Hidden Word automatically advances to the next word after a correct answer.
- Replaced the old Vazifalar shortcut with a daily task page: learn 5 words, complete a battle, finish a test, and play a mini-game. Reward: 100 tokens + 50 XP.
- Restyled inventory as a classic dark-blue/gold item list.
- Added a server leaderboard endpoint (`POST /api/leaderboard`) and ranking UI with the current player's place and other players. Scores are submitted from each player's saved game stats.

## Deployment note
Upload the full project folder to the existing GitHub repository and redeploy the Render service. The global leaderboard is server-backed and written to `leaderboard.json`; on Render, durable retention across instance replacement/redeploy requires a persistent disk or external database. Server endpoint syntax and inline browser JavaScript syntax were checked. The server integration could not be run in this environment because the `ws` package is not installed here.
