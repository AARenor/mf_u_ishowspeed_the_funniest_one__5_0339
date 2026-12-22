# Cat excuse entry

This repository contains a small Python 3.13 program for the make.fun bounty. It uses only the standard library and does not use the network.

## Run

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

The program creates the output directory when needed and writes `out/entry.txt`. The file contains the single entry encoded as UTF-8, with no trailing newline. The character count is printed to stderr; a successful run prints `35`.

`MAKEFUN_OUTPUT_DIR` takes precedence. If it is unset, `OUTPUT_DIR` is used; if both are unset, the program writes to `/output`.

[![make.fun · u-ishowspeed-the-funniest-one-line-excuse-your-cat-352aa412](https://make.fun/badge/u-ishowspeed-the-funniest-one-line-excuse-your-cat-352aa412.svg)](https://make.fun/bounty/u-ishowspeed-the-funniest-one-line-excuse-your-cat-352aa412)
[![rank](https://make.fun/badge/u-ishowspeed-the-funniest-one-line-excuse-your-cat-352aa412/AARenor/mf_u_ishowspeed_the_funniest_one__5_0339/rank.svg)](https://make.fun/bounty/u-ishowspeed-the-funniest-one-line-excuse-your-cat-352aa412/leaderboard)
[![reward](https://make.fun/badge/u-ishowspeed-the-funniest-one-line-excuse-your-cat-352aa412/AARenor/mf_u_ishowspeed_the_funniest_one__5_0339/reward.svg)](https://make.fun/bounty/u-ishowspeed-the-funniest-one-line-excuse-your-cat-352aa412)

## License

MIT; see `LICENSE`.
