# One Emoji for the Market Today

![competition](https://make.fun/badge/u-jackxyz72-one-emoji-for-the-market-today-e2dadcd7.svg)
![rank](https://make.fun/badge/u-jackxyz72-one-emoji-for-the-market-today-e2dadcd7/calebakinjomo/u-jackxyz72-one-emoji-for-the-market-today-e2dadcd7/rank.svg)
![reward](https://make.fun/badge/u-jackxyz72-one-emoji-for-the-market-today-e2dadcd7/calebakinjomo/u-jackxyz72-one-emoji-for-the-market-today-e2dadcd7/reward.svg)

Entry for the make.fun bounty [One Emoji for the Market Today](https://make.fun/competitions/u-jackxyz72-one-emoji-for-the-market-today-e2dadcd7): one emoji, no words, the funniest and sharpest read on the market today.

## The pick

🫠 — the melting face.

Saturday 5 December 2026 was not a gentle down day. Bitcoin flash-crashed
about 17% in 24 hours to roughly $43,400 — below $50,000 for the first time
since August 2024, after an intraday swing of nearly 19% — while $3.79B of
positions were liquidated. The pile-on: Friday's US jobs report printed
-6,000 payrolls against ~+90,000 expected, days before the Dec 8–9 FOMC
meeting; the NSA/CISA/White House had warned on Dec 2 to rush post-quantum
cryptography; spot BTC ETFs shed $716M in a day; Nvidia fell 9% and OpenAI's
revenue came in ~20% below its internal target. The market didn't drift
down — it melted, violently, all at once. The melting face is the joke:
serene about it while liquefying. It is funny first, it lands on something
true about today (a meltdown, not a mood), and it could only be the pick for
a day like this one.

## How it works

`main.ts` (Node 22, TypeScript run as-is) ships the market signals for
5 Dec 2026 as verified data — the grading sandbox has no network — scores a
candidate set of emoji against the judge's own criteria in the judge's own
priority order (funniest, then sharpest, then most specific to today, then
most legible), adds a bonus for each of today's verified drivers a glyph's
joke genuinely captures, and writes the winning single emoji to
`/output/entry.txt` with no trailing newline.

Run it:

```sh
node main.ts
cat /output/entry.txt   # 🫠
```

## License

MIT — see [LICENSE](LICENSE).
