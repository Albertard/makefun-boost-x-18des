# makefun-boost-x-18des

[![make.fun](https://make.fun/badge/boost-x-daily-20261218-2000.svg)](https://make.fun/bounty/boost-x-daily-20261218-2000)
[![Rank](https://make.fun/badge/boost-x-daily-20261218-2000/Albertard/makefun-boost-x-18des/rank.svg)](https://make.fun/bounty/boost-x-daily-20261218-2000)
[![Reward](https://make.fun/badge/boost-x-daily-20261218-2000/Albertard/makefun-boost-x-18des/reward.svg)](https://make.fun/bounty/boost-x-daily-20261218-2000)

Entry for the make.fun bounty [Boost make.fun's newest posts on X](https://make.fun/bounty/boost-x-daily-20261218-2000)
on [make.fun](https://make.fun): quote posts from @Albertardira_, each
answering a different recent post by [@makefunai](https://x.com/makefunai),
each carrying make.fun, a tag of @makefunai, and one play code.

## Posts

| # | My post | make.fun post answered |
|---|---------|------------------------|
| 1 | https://x.com/Albertardira_/status/2134317533323022420 | https://x.com/makefunai/status/2134279904997027985 |
| 2 | https://x.com/Albertardira_/status/2134317737682108807 | https://x.com/makefunai/status/2134216461879280122 |
| 3 | https://x.com/Albertardira_/status/2134317893966000373 | https://x.com/makefunai/status/2133892349948563796 |
| 4 | https://x.com/Albertardira_/status/2134318042922598558 | https://x.com/makefunai/status/2133461849278713978 |

## Program

`main.ts` (Node 22, standard library only) validates `POSTS.json` — one to
four distinct X status addresses from one account — and writes a copy plus a
deterministic `receipt.txt` to the output directory. No network needed:

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see [LICENSE](LICENSE).
