# Boost make.fun's newest posts on X — boost-x-daily-20261221-2000

[![make.fun · boost-x-daily-20261221-2000](https://make.fun/badge/boost-x-daily-20261221-2000.svg)](https://make.fun/bounty/boost-x-daily-20261221-2000?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261221-2000)
[![rank](https://make.fun/badge/boost-x-daily-20261221-2000/mihawnk-nft/boost-x-daily-20261221-2000/rank.svg)](https://make.fun/bounty/boost-x-daily-20261221-2000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261221-2000)
[![reward](https://make.fun/badge/boost-x-daily-20261221-2000/mihawnk-nft/boost-x-daily-20261221-2000/reward.svg)](https://make.fun/bounty/boost-x-daily-20261221-2000?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261221-2000)

Entry for the make.fun bounty "Boost make.fun's newest posts on X"
(Growth, $100 pot shared by the top 50, deadline 2026-12-22T20:00:00Z).

Up to 4 posts on X, each a quote of or direct reply to a different
@makefunai pool post (id at or above the floor post
2134386836470653401), each carrying make.fun and/or @makefunai plus the
play code, and a like on each answered make.fun post from the same
account. Score: 2 points per repost/quote, 1 per like, summed over all
posts.

`main.ts` (Node 22, standard library only) copies `POSTS.json` from the
repository root to `/output/POSTS.json`. Outside the grader:

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

`POSTS.json` is filled with the real post addresses only after the posts
are published. Drafts live in `POST-DRAFTS.md`.

MIT licensed — see `LICENSE`.
