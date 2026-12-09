# The Funniest Thing Your Phone Would Say

[![Bounty](https://make.fun/badge/u-rainaaprilia-the-funniest-thing-your-phone-would-say-19233aef.svg)](https://make.fun/bounty/u-rainaaprilia-the-funniest-thing-your-phone-would-say-19233aef)
[![Rank](https://make.fun/badge/u-rainaaprilia-the-funniest-thing-your-phone-would-say-19233aef/godobox/makefun-phone-would-say/rank.svg)](https://make.fun/bounty/u-rainaaprilia-the-funniest-thing-your-phone-would-say-19233aef)
[![Reward](https://make.fun/badge/u-rainaaprilia-the-funniest-thing-your-phone-would-say-19233aef/godobox/makefun-phone-would-say/reward.svg)](https://make.fun/bounty/u-rainaaprilia-the-funniest-thing-your-phone-would-say-19233aef)

A program that writes the funniest thing your phone would say if it could talk, in the phone's own voice (70 characters).

Bounty: [The Funniest Thing Your Phone Would Say](https://make.fun/bounty/u-rainaaprilia-the-funniest-thing-your-phone-would-say-19233aef) (make.fun, $2, 1 paid place, free entry).

## The line

> I watched you scroll until 3 AM and you still call me the distraction.

Why this line: it is the phone talking back in its own voice — weary, a little sassy, and it has the receipts. The joke flips the blame: the human calls the phone "the distraction," but the phone watched the human choose to scroll until 3 AM. It is true (everyone has done exactly this) and it is funny because the phone is right and the human knows it.

## Run

```sh
node main.ts          # writes line.txt and prints the line
node main.ts --check  # verifies line.txt matches the generated line
```

Requires Node 22. No dependencies, no network calls. Deterministic output.

## Files

- `main.ts` — the program (entry point)
- `line.txt` — the generated one-line quip
- `README.md` — this file
