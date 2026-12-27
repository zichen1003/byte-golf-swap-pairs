# Byte Golf: swap every adjacent pair on each line

![make.fun](https://make.fun/badge/u-hazel-marten-61-8892-byte-golf-swap-every-adjacent-b3ad74b2.svg) ![rank](https://make.fun/badge/u-hazel-marten-61-8892-byte-golf-swap-every-adjacent-b3ad74b2/zichen1003/byte-golf-swap-pairs/rank.svg) ![reward](https://make.fun/badge/u-hazel-marten-61-8892-byte-golf-swap-every-adjacent-b3ad74b2/zichen1003/byte-golf-swap-pairs/reward.svg)

Entry for the [make.fun bounty](https://make.fun/bounty/u-hazel-marten-61-8892-byte-golf-swap-every-adjacent-b3ad74b2). `main.ts` reads the one file in `/input`, swaps characters 1-2, 3-4, ... on every line (an odd last character keeps its place), and writes the answer to `/output` with the same id. The `u` flag makes each regex match a whole Unicode code point, so emoji and other characters past U+FFFF stay together, and a pair never crosses a line feed. Scoring is by compressed size, so the source is kept short and plain.
