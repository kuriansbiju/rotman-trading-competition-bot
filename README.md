# Algorithmic Trading Bot: Rotman International Trading Competition

An automated trading bot I designed and built (AI-assisted, in Python) for the
**Liability Trading** case of the **Rotman International Trading Competition**
(University of Toronto), Dublin event, sponsored by **Virtu Financial** and
**Positive Equity**, November 2026. It was the bot both members of my team
traded with, each on our own account.

**Our team placed 21st of 94 teams from across the UK and Ireland (top quarter).**

> This repository is a write-up of the project's results and engineering.
> The source code and the trading strategy are deliberately not published.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/team-heats-dark.png">
  <img alt="Grouped bar chart: trading P&L in each of the 16 official heats for my account and my teammate's account; all 32 bars are positive, between $18K and $96K" src="images/team-heats-light.png">
</picture>

## Results at a glance

| Official competition heats | My account | Teammate's account | Team |
|---|---|---|---|
| Final placing | | | **21st of 94 teams** |
| Profitable heats | **16 of 16** | **16 of 16** | **32 of 32** |
| Total trading P&L (simulated) | $726K | $817K | **$1.54M** |
| Average per heat | $45K | $51K | $48K |
| Accepted tenders that made money | 93% (64 of 69) | 92% (59 of 64) | **92% (123 of 133)** |
| Rule-breach fines | one ($3K) | none | 1 in 32 account-heats |

Across all practice and competition sessions, **96% of 707 accepted tenders made money.**

Scoring ranked teams in every heat and averaged the ranks, with ties broken by the
steadier team, so the goal was **consistency, not one big win**. In practice heats,
other traders on the server lost over $150K in a single heat; neither of our
accounts had a losing official heat.

<details>
<summary>P&L per official heat (table)</summary>

| Heat | My account | Teammate's account |
|---:|---:|---:|
| 1 | $46,784 | $31,343 |
| 2 | $38,607 | $52,659 |
| 3 | $23,986 | $83,603 |
| 4 | $62,655 | $53,991 |
| 5 | $39,483 | $49,219 |
| 6 | $60,508 | $95,738 |
| 7 | $34,986 | $42,928 |
| 8 | $36,252 | $34,405 |
| 9 | $56,476 | $44,151 |
| 10 | $83,764 | $52,220 |
| 11 | $17,595 | $57,053 |
| 12 | $31,111 | $38,557 |
| 13 | $39,978 | $40,011 |
| 14 | $68,007 | $21,785 |
| 15 | $37,424 | $68,287 |
| 16 | $47,945 | $50,771 |

</details>

## The challenge

The Liability Trading case runs on the Rotman Interactive Trader (RIT) platform.
Institutions offer to trade large blocks of stock at set prices; a trader decides,
under time pressure, which offers to take and then manages the resulting positions
in a live market shared with other teams, within position limits and with penalties
for breaking the case rules. Each heat lasts five minutes, and a competition day runs
many heats back to back.

## How I built it

The project was as much about **process** as code. My rule was **no change without
evidence that it improves realized profit or safety.**

- **Live trading through the platform's REST API:** the bot reads market data and
  offers several times a second and manages its own orders, with no manual input
  during a heat.
- **Logging and attribution:** every tick, order and decision is recorded. An automatic
  report breaks each trade's result into its components, so luck and skill can be told apart.
- **A replay simulator:** it replays recorded sessions under alternative settings, with a
  calibrated model of our own market impact, so ideas are tested on hundreds of past
  trades before they go near live trading.
- **Live A/B testing:** whole sessions with one setting against another, one change at a
  time, judged on realized P&L rather than hindsight estimates.
- **Stress testing:** a fake trading server that injects slow and malformed replies,
  delayed order processing, account lockouts and crowds of other traders, checking that
  the bot never crashes, never breaks a rule and never leaves a position open.
- **Automated tests:** 166 unit tests, each failure mode found in practice reproduced as
  a test before it was fixed.
- **Team deployment:** one-click start files, a frozen tested competition version,
  safe updates, and a one-click tool that uploads session logs for review between heats,
  so both team members could run it on their own laptops.

## Reliability and risk engineering

- **Pre-trade risk checks** on every order, so the bot can't break position rules.
- **Fault tolerance:** platform errors, timeouts, malformed data and temporary lockouts
  are handled without stopping the bot or skipping its end-of-heat checks.
- **Self-protection:** the bot detects penalties as they happen and adjusts its own
  behaviour to prevent repeats.
- **Safe operation:** only one instance per account, start-up checks of the case
  settings, and crash recovery that picks up cleanly mid-heat.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/team-tenders-dark.png">
  <img alt="Histogram of realized P&L per accepted tender across both accounts: 707 tenders, 96% profitable, most between $5K and $15K profit, the worst loss about minus $22K" src="images/team-tenders-light.png">
</picture>

## What I learned

- **In a consistency-ranked competition, avoiding the disaster matters more than chasing
  the big win.** The changes with the biggest effect were the ones that cut the worst outcomes.
- **Hindsight is a trap.** An early idea that looked great on hindsight estimates cost
  money on realized P&L. Judging only on realized results, one change at a time, kept me honest.
- **A model is only useful if you check it against reality.** The simulator was right most
  of the time, but live tests caught the case where it wasn't.
- **Operations matter as much as strategy.** Some of our biggest losses came from the
  platform locking us out for minutes at a time, not from trading decisions.

## My role and tools

I set the strategy and the standard of evidence, ran the live practice sessions, analysed
the results, and decided which changes to keep or reject. The code was written with an AI
coding assistant (Claude Code) to my specifications.

**Tools:** Python (requests, pandas, NumPy, pytest), REST APIs, Git and GitHub,
Claude Code, matplotlib for these charts.

---

*All P&L figures are simulated competition money. Team results are shared with my teammate's permission.*
