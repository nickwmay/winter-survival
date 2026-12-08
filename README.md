# Winter Survival: a team decision game in one HTML file

**[Try the demo](https://nickwmay.github.io/winter-survival/?host)** (it runs in your browser and saves nothing online)

To run it with your own team, use **Code > Download ZIP** above and follow the steps below.

Your small plane has crashed in Northern Canada in mid-January. It's -25° by day and -40° at night, the nearest town is 20 miles away, and your group has salvaged 12 items. Everyone ranks the items alone, then each team agrees on one ranking, then the expert answer comes out and you see whether the team beat its own members.

It's a version of the classic Winter Survival exercise, built for a facilitator running a live session of about 45 minutes, in person or on a video call.

## What's in the folder

| File | What it is |
|---|---|
| `index.html` | The whole game: page, styles and code. No build step, no dependencies beyond Google Fonts. |
| `README.md` | This file. |
| `LICENSE` | MIT, for the code. See Credits for the exercise itself. |

## How a session runs

1. **Teaser.** Before the session, share the link. People see a locked page with the map and a short teaser.
2. **Lobby.** Players type their name and browse the 12 items. They can save private notes on each one.
3. **Stage 1, on your own (6 min).** Each person ranks the items from 1 (most important) to 12. Nobody else sees their list.
4. **Stage 2, as a team (10 min).** Players join a team (2 or 3 teams) and agree on one ranking. Lists save as people go.
5. **Holding screen.** Rankings lock. The facilitator reveals the expert's top 3, one at a time.
6. **Rescue report.** Everyone sees their score, their team's score, and whether the team beat its members. Scores are the total gap from the expert ranking across all 12 items: lower is better, 0 is perfect.

Each move from one stage to the next gives everyone a 15-second warning, then locks what they have.

## Two ways to run it

The settings are in a block called `GAME_CONFIG` near the top of `index.html`. Open the file in any text editor.

### Option A: demo mode (no setup)

Leave `backend: 'local'`. Open `index.html` in a browser. Add `?host` to the end of the address to open it as the facilitator, and open more tabs without `?host` to play as other people.

Everything stays in that one browser, so this only works for a dry run on one computer. It's the quickest way to see the whole flow before you run it for real.

### Option B: a real group (free Firebase database, about 10 minutes)

For players on their own devices, the game needs somewhere shared to keep the rankings. It uses a Firebase Realtime Database through its plain web API, with no SDK or account login for players.

1. Go to the Firebase console, create a project, then create a **Realtime Database**. Pick a region and start in **test mode**.
2. Copy the database URL. It looks like `https://your-project-default-rtdb.firebaseio.com`.
3. In `index.html`, set:
   ```js
   backend: 'firebase',
   firebaseUrl: 'https://your-project-default-rtdb.firebaseio.com',
   room: 'team-offsite-jan',   // any word; change it for each group
   hostPin: '4821',            // optional; stops players from opening the host view
   ```
4. Put `index.html` somewhere with a web address. Don't commit a real PIN to a public repo, because anyone can read it there. Any static host works: GitHub Pages, Netlify Drop (drag the folder onto the page), Cloudflare Pages, or your own server.
5. Send players the link. Open it yourself with `?host` on the end (for example `https://example.com/winter-survival/?host`) and enter your PIN.

In this mode each browser is one player. To play two people on one computer, use a normal window and a private window.

**Lock the database down a little.** Test mode leaves the database open to anyone with the URL for 30 days. These rules let the game work for a set period and nothing else (set the date to just after your session, as milliseconds since 1970):

```json
{
  "rules": {
    "wsurv": { ".read": true, ".write": "now < 1798761600000" },
    "$other": { ".read": false, ".write": false }
  }
}
```

## Running the session (facilitator)

- Open the page with `?host`. A dark banner across the top shows what everyone else is seeing and the next button to press. "More controls" opens the full panel.
- In **More controls** you can:
  - jump to any stage
  - start a timer (5, 10 or 15 minutes)
  - pick 2 or 3 teams and rename them
  - pre-assign people to teams (one name per line, spelled the way each person typed it)
  - see who has ranked, without seeing their answers
- **Live view** during the ranking stages shows rankings as they come in. Only the facilitator sees it.
- To run it again with a new group, use **Start a fresh session** in More controls, or change `room` in the config.

## Privacy and data

- Players give a first name or nickname only. No email, no login.
- In demo mode, nothing leaves the browser.
- In Firebase mode, names and rankings are stored in plain text in your database under `wsurv/<room>/`. Delete that data in the Firebase console after the session.
- The expert ranking is in the page source. A curious player could find it, so don't share your screen with the code open.

## Changing things

- **Items and descriptions:** the `ITEMS` list in the code.
- **Item explanations shown at the reveal:** `RATIONALE`.
- **Expert ranking:** `ANSWER_KEY` in the config block.
- **Stage lengths:** `STAGE_MINUTES` (individual 6, team 10).
- **Team names and colours:** `DEFAULT_TEAMS` and `TEAM_COLORS`.

## Credits

- The scenario, the 12 items and the expert ranking come from the Winter Survival exercise ("Survival: A Simulation Game"). The ranking is credited to Mark Wanvig, a former survival instructor with the U.S. Army's 101st Division reconnaissance school. The item explanations in this version are written in our own words. If you plan to sell this or use it commercially, check the rights to the original exercise first.
- Code: MIT licence (see `LICENSE`).
