# Nimbus — Same Prompt, Three Time Budgets

An experiment: I gave **Claude Design** (Opus 4.8) the exact same brief three
times — with **1 minute**, **1 hour**, and **1 day** of working time — and gave
it **zero design input**. Every time it asked what I wanted, I told it to decide
for itself. This repo is everything, untouched.

📺 **Watch the video:** <!-- YOUTUBE LINK HERE -->

## What's inside

| File | What it is |
|---|---|
| `builds/1-minute.html` | One prompt, one shot, no revisions. |
| `builds/1-hour.html` | Same brief + 60 min of self-critique (2 rounds). It threw away the 1-minute design and rebuilt from scratch, then found and fixed a real bug on its own. |
| `builds/1-day.html` | Same brief + 8 hours / 26 rounds of self-critique. Around round 12 the returns collapsed; in the final round it pushed back and told me to stop. |
| `brief.md` | The exact, frozen brief — the only human instruction. |
| `critique-prompt.txt` | The one instruction sent on repeat every round. |

Each HTML file is self-contained — open it in a browser.

## The rule

One brief. One tool (Claude Design · Opus 4.8). Three time budgets. Zero human
design opinions. What time buys: the first minute buys structure, the first hour
buys taste, the day buys craft — but the curve flattens hard. ~90% of the value
arrived in the first 90 minutes. That's not my conclusion; it's what the AI
itself recommended in its final round.

## Run it yourself

Take the brief, open Claude Design, paste it, and send the critique prompt on a
loop. Costs you one prompt.
