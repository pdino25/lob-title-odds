# LOB Title Odds

Playoff and title odds for **LOB**, a 10-team CBS Sports fantasy football league, computed with a Monte Carlo simulation of the rest of the season and the playoffs.

**Live site:** https://pdino25.github.io/lob-title-odds/

## What it shows

- **Odds:** title, finals, playoff, bye, regular-season champ and most-points chances for every team, plus projected records and seeds.
- **Next week:** win probabilities for each upcoming matchup.
- **Injury adjustments:** points-per-week changes applied to teams with injured or returning starters.
- **Rosters:** every team's lineup, with an injury watch list sourced from RotoWire.

## How the model works

1. Each team's strength is its points per game, shrunk toward the league average to correct for luck (empirical-Bayes shrinkage). The fewer games played, the stronger the pull.
2. Weekly score swing (standard deviation) is measured from the season's scores.
3. The remaining schedule is simulated 25,000 times in the browser. Each game draws a score per team from a normal distribution around its strength, plus any injury adjustment for that week.
4. Standings use wins, then total points as the tiebreaker (league rules). The playoff is 6 teams with byes for the top 2 seeds, and is simulated round by round.

The simulation runs client-side in plain JavaScript (`index.html`); no build step or dependencies.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The page: layout, styles and the simulation code |
| `data.js` | League data: settings, weekly scores, rosters, injury notes |

## How the data is maintained

Scores, rosters and injury notes are kept in a separate commissioner page built with Claude. Weekly results are pasted from CBS, the roster grid is read from a screenshot, and a scheduled job checks RotoWire for injury news several times a week. `data.js` here is an export of that data.

## Run it locally

Open `index.html` in a browser. Everything it needs is in this folder.
