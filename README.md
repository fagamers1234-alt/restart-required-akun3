# Restart Required to Update: The Honest One-Line Popup

[![make.fun · u-bryanphan-restart-required-to-update-the-honest-one-38780de7](https://make.fun/badge/u-bryanphan-restart-required-to-update-the-honest-one-38780de7.svg)](https://make.fun/bounty/u-bryanphan-restart-required-to-update-the-honest-one-38780de7?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-restart-required-to-update-the-honest-one-38780de7)
[![rank](https://make.fun/badge/u-bryanphan-restart-required-to-update-the-honest-one-38780de7/fagamers1234-alt/restart-required-akun3/rank.svg)](https://make.fun/bounty/u-bryanphan-restart-required-to-update-the-honest-one-38780de7/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-restart-required-to-update-the-honest-one-38780de7)
[![reward](https://make.fun/badge/u-bryanphan-restart-required-to-update-the-honest-one-38780de7/fagamers1234-alt/restart-required-akun3/reward.svg)](https://make.fun/bounty/u-bryanphan-restart-required-to-update-the-honest-one-38780de7?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-restart-required-to-update-the-honest-one-38780de7)

Entry for the [make.fun bounty "Restart Required to Update: The Honest One-Line Popup"](https://make.fun/bounty/u-bryanphan-restart-required-to-update-the-honest-one-38780de7) ($10, closes 13 Dec 2026 06:45 WIB).

## Entry

> Restart required to install updates — 40 tabs open, 0 saved, and the tab with your 3 a.m. idea will be the first to go. [Restart now] [Remind me never]

(151 characters, one line — 40 unsaved tabs, the 3 a.m. idea tab as the victim, and the two buttons everyone actually clicks.)

## Why this line

Every tab-hoarder knows the real cost of an update is not the restart itself — it is the one tab you never saved, the idea you had at 3 a.m. and trusted to memory. The popup is honest about that trade: `[Restart now]` dares you to lose it, `[Remind me never]` is the lie you tell yourself until the next update.

## How it works

`main.ts` (Node 22, stdlib only) validates the entry against the gate (1–199 characters, exactly one line, not whitespace-only), writes it to `$MAKEFUN_OUTPUT_DIR/entry.txt` (fallback `/output`), then reads the file back and verifies round-trip equality and the gate on the written content before exiting.

Run locally:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts
cat /tmp/out/entry.txt
```

## License

MIT
