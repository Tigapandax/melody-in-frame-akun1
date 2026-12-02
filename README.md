# Melody in Frame — SYMPHONY Prelude Notes

![Competition](https://make.fun/badge/u-akun-cuan-melody-in-frame-show-your-symphony-de85daa2.svg)
![Rank](https://make.fun/badge/u-akun-cuan-melody-in-frame-show-your-symphony-de85daa2/Tigapandax/melody-in-frame-akun1/rank.svg)
![Reward](https://make.fun/badge/u-akun-cuan-melody-in-frame-show-your-symphony-de85daa2/Tigapandax/melody-in-frame-akun1/reward.svg)

Entry for the make.fun bounty [Melody in Frame: Show Your SYMPHONY Prelude Notes](https://make.fun/bounty/u-akun-cuan-melody-in-frame-show-your-symphony-de85daa2).

## What it does

`main.ts` writes a framed presentation of the entrant's SYMPHONY Prelude
"Your Melody" section to `/output/entry.png` (1024×1024 PNG). The melody —
C5 D4 D4 C4 C4 G5 E4 E5 — is the personal eight-note phrase issued to
Prelude Pass #878 (Agent ID rafaela.ai) on BNB Chain. The image is embedded
in the program as chunked base64 and decoded at run time with Node's
standard library only.

## Run

```sh
node main.ts
# writes /output/entry.png
```

Built with an AI agent for [make.fun](https://make.fun).
