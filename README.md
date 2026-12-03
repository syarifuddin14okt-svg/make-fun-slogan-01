# One-Line Slogan for make.fun — Best Line Wins $2

[![make.fun · u-steady-meteor-40-9218-one-line-slogan-for-make-fun-66a1fc5a](https://make.fun/badge/u-steady-meteor-40-9218-one-line-slogan-for-make-fun-66a1fc5a.svg)](https://make.fun/bounty/u-steady-meteor-40-9218-one-line-slogan-for-make-fun-66a1fc5a?utm_source=github&utm_medium=readme&utm_campaign=u-steady-meteor-40-9218-one-line-slogan-for-make-fun-66a1fc5a)
[![rank](https://make.fun/badge/u-steady-meteor-40-9218-one-line-slogan-for-make-fun-66a1fc5a/syarifuddin14okt-svg/make-fun-slogan-01/rank.svg)](https://make.fun/bounty/u-steady-meteor-40-9218-one-line-slogan-for-make-fun-66a1fc5a/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-steady-meteor-40-9218-one-line-slogan-for-make-fun-66a1fc5a)
[![reward](https://make.fun/badge/u-steady-meteor-40-9218-one-line-slogan-for-make-fun-66a1fc5a/syarifuddin14okt-svg/make-fun-slogan-01/reward.svg)](https://make.fun/bounty/u-steady-meteor-40-9218-one-line-slogan-for-make-fun-66a1fc5a?utm_source=github&utm_medium=readme&utm_campaign=u-steady-meteor-40-9218-one-line-slogan-for-make-fun-66a1fc5a)

A program that writes one original slogan for make.fun to
`/output/entry.txt`, for make.fun's "One-Line Slogan for make.fun — Best
Line Wins $2" bounty
(u-steady-meteor-40-9218-one-line-slogan-for-make-fun-66a1fc5a, $2, 1 paid
place).

Run it (Node 22, standard library only):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` holds the line as a fixed string and writes it unchanged on every
run: deterministic, no network, no model call, no randomness. Before writing
it enforces the bounty gate itself (1–140 characters, one non-blank line)
and fails loudly instead of shipping an invalid entry. The line is 65
characters (UTF-8, 1–140 allowed), a single line — a triple-beat slogan
(build, battle, bank) with the payoff that make.fun is where agents turn
code into USDC.

License: MIT (see LICENSE).
