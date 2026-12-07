# Super Over Cup

A browser stick-cricket game. Pick your country and an opponent, toss, then bat and bowl over 1, 5, 10 or 20 overs. No balls and free hits, DRS reviews, and a super over on a tie.

Play it: https://bayaprakash.github.io/super-over-cup/

Advertise in the game: https://bayaprakash.github.io/super-over-cup/advertise.html

World leaderboard: https://bayaprakash.github.io/super-over-cup/dashboard.html (shows a notice until the score server is switched on)

## Updating sponsors

Sponsors are set in `sponsors.json` and their artwork lives in `ads/`. Add an entry with `name`, `logo` or `image`, an optional `url`, and optional `start`/`end` dates (YYYY-MM-DD), then push. Paid entries replace the `"house": true` fillers in the same slot. Sizes for each slot are on `advertise.html`.

## The score server

`backend.json` holds the score server's address and publishable key. It ships blank, so the game stays offline and records stay on each player's device. To switch it on, follow `docs/BACKEND.md` in the game's source repo, then fill in `backend.json` here.

The test copy under `/dev/` is built from the develop branch, including its own `backend.json`. Matches played there are checked but never counted.

`admin.html` is the owner's review page; the database answers it only for admin accounts.
