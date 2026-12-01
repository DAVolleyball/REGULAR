# REGULAR · Durham Attack Regular Volleyball Tracker

A one-page web app that replaces the Excel regular-season workbook. It tracks rally outcomes (our serve / receive, won or lost) and skill tallies by rotation for every set, then rolls them up by match, tournament and season.

**Players are stored by jersey number only.** No names appear anywhere in the app or its files.

## Tabs
- **Live**: tap counters during a set. Includes the score, a court view of the current rotation, a Rotate button, Undo, the starting lineup, and an editable tally table for corrections.
- **Matches**: the match register (tournament, date, opponent, status), with a Tournaments panel at the top to add, edit and delete tournaments. Open any set to track it or review it.
- **Review**: filter by tournament, match or set. Shows the top lineup, each player's best court position, results by rotation (with ranks) and results by server.
- **Season**: records, rally win %, serve %, serve-receive and free-ball pass averages, and a table for each tournament.
- **Team**: roster numbers, tournaments (add, edit, delete), theme (Dark / Light / Auto), and backup/import/CSV export.

## Theme
Dark is the default. Tap the button at the top right to cycle Auto → Light → Dark, or pick one on the Team tab. Auto follows the device setting. The choice is saved on each device and shared with the triple-ball app.

## Data
- Data saves automatically in the browser on each device (localStorage), separately from the triple-ball app (POWER), so the two never mix.
- **Download backup** after each tournament. Use **Import** to move the data to another device.
- If you commit a backup to this repo as `data.json`, any device opening the site for the first time starts with that data. This repo is public, so anything in `data.json` can be seen by anyone.

## Hosting
In the repo, go to Settings → Pages → Deploy from branch → `main` / root. The site will be at `https://davolleyball.github.io/REGULAR/`.
