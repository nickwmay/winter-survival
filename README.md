# Winter Survival: a team decision game in one HTML file

**[Run it with your team](https://nickwmay.github.io/winter-survival/)**: click **Start a session**, send your players their link, and open yours. No sign-up, nothing to install.

**[Try the demo](https://nickwmay.github.io/winter-survival/?demo&host)** to click through it on your own first. It runs in your browser and saves nothing online.

Your small plane has crashed in Northern Canada in mid-January. It's -25° by day and -40° at night, the nearest town is 20 miles away, and your group has salvaged 12 items. Everyone ranks the items alone, then each team agrees on one ranking, then the expert answer comes out and you see whether the team beat its own members.

It's a version of the classic Winter Survival exercise, built for a facilitator running a live session of about 45 minutes, in person or on a video call.

## What's in the folder

| File | What it is |
|---|---|
| `index.html` | The whole game: page, styles and code. No build step, no dependencies beyond Google Fonts. |
| `README.md` | This file. |
| `database.rules.json` | Security rules for your own Firebase database (Option C). |
| `LICENSE` | MIT, for the code. See Credits for the exercise itself. |

## How a session runs

1. **Teaser.** Before the session, share the link. People see a locked page with the map and a short teaser.
2. **Lobby.** Players type their name and browse the 12 items. They can save private notes on each one.
3. **Stage 1, on your own (6 min).** Each person ranks the items from 1 (most important) to 12. Nobody else sees their list.
4. **Stage 2, as a team (10 min).** Players join a team (2 or 3 teams) and agree on one ranking. Lists save as people go.
5. **Holding screen.** Rankings lock. The facilitator reveals the expert's top 3, one at a time.
6. **Rescue report.** Everyone sees their score, their team's score, and whether the team beat its members. Scores are the total gap from the expert ranking across all 12 items: lower is better, 0 is perfect.

Each move from one stage to the next gives everyone a 15-second warning, then locks what they have.

## Three ways to run it

### Option A: the hosted version (no setup)

1. Go to **[nickwmay.github.io/winter-survival](https://nickwmay.github.io/winter-survival/)** and click **Start a session**.
2. You get two links. Send the **player link** to your group. Keep the **facilitator link** to yourself and bookmark it, because there's no way to get it back.
3. Open the facilitator link when you're ready to start.

Each session gets its own room, so groups never see each other's answers. Links work for 14 days. Each browser is one player, so to play two people on one computer, use a normal window and a private window.

### Option B: demo mode (one computer)

Open the page with `?demo&host` on the end to be the facilitator, and open more tabs with just `?demo` on the end to play as other people. Everything stays in that one browser, so it's only good for a dry run.

### Option C: your own copy (free Firebase database, about 10 minutes)

Use this if you'd rather keep your group's names and rankings in your own database.

1. Use **Code > Download ZIP** above.
2. In the [Firebase console](https://console.firebase.google.com), create a project, then a **Realtime Database**. Pick a region and start in **locked mode**.
3. In the database's **Rules** tab, paste in everything from `database.rules.json` and click **Publish**. These rules only let the game create rooms and write to rooms less than 14 days old.
4. Copy the database URL. It looks like `https://your-project-default-rtdb.firebaseio.com`.
5. In `index.html`, find `GAME_CONFIG` near the top and set `firebaseUrl` to that URL.
6. Put `index.html` somewhere with a web address. Any static host works: GitHub Pages, Netlify Drop (drag the folder onto the page), Cloudflare Pages, or your own server.
7. Open your copy and click **Start a session**.

## Running the session (facilitator)

- Open your facilitator link. A dark banner across the top shows what everyone else is seeing and the next button to press. "More controls" opens the full panel.
- In **More controls** you can:
  - jump to any stage
  - start a timer (5, 10 or 15 minutes)
  - pick 2 or 3 teams and rename them
  - pre-assign people to teams (one name per line, spelled the way each person typed it)
  - see who has ranked, without seeing their answers
- **Live view** during the ranking stages shows rankings as they come in. Only the facilitator sees it.
- To run it again with a new group, start a new session from the main page, or use **Start a fresh session** in More controls.

## Privacy and data

- Players give a first name or nickname only. No email, no login.
- In demo mode, nothing leaves the browser.
- In a real session, names and rankings are stored in plain text in a Firebase database under `wsurv/<room>/`. On the hosted version that's the author's database, and old rooms get cleared out from time to time. On your own copy, delete them in the Firebase console whenever you like.
- Anyone with the player link can see the session. Don't share your screen with the facilitator link showing in the address bar.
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
