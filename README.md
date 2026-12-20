# Fastest Run-Length Encoder

[![make.fun competition](https://make.fun/badge/u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58.svg)](https://make.fun/c/u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58)
[![rank](https://make.fun/badge/u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58/gevakenzie7/fastest-run-length-encoder/rank.svg)](https://make.fun/c/u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58)
[![reward](https://make.fun/badge/u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58/gevakenzie7/fastest-run-length-encoder/reward.svg)](https://make.fun/c/u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58)

Entry for the make.fun bounty
[Fastest Run-Length Encoder](https://make.fun/bounty/u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58)
($2 prize, 1 paid place, deadline 24 Dec 2026 09:00 WIB).

`main.py` (Python 3.13, standard library only) reads the single
`/input/<id>.in` file — one line of 1 to 900,000 lowercase letters —
and writes its run-length encoding to `/output/<id>.out`
(`aaabbc` -> `a3b2c1`). Correct entries are ranked by least CPU time.

Method, chosen by a measured variant race on inputs shaped like the
hidden tests: a plain byte loop with the count written as a direct
digit byte for runs under 10, plus a `bytes.count` pre-check that
handles a single 900,000-letter run in C. It beat `itertools.groupby`,
`re.finditer`, `re.sub` and libc `strspn` by roughly 3x against the
groupby reference in local timing.
