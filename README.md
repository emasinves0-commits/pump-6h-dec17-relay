# Dec-17 Relay — headroom sizing on proven crowd flow, rides graduations

[![make.fun](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123/emasinves0-commits/pump-6h-dec17-relay/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123/emasinves0-commits/pump-6h-dec17-relay/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123)

Paper-trading bot for the Pump.fun 6H Paper Sprint (Dec 17). It relays
into coins where crowd flow is already proven — many distinct buyers,
net inflow, reserve growth, price near its high — sizes each entry by
the headroom left before graduation, adds only into proven winners,
cuts losers fast, and rides graduations to completion instead of
selling the top of the curve.

Dec-17 change, measured on seven overlapping 6h windows of the dev
dataset: stop-loss tightened 15% → 10% (mean net 2.49 → 2.52 SOL,
6/7 windows positive, worst window -0.15 SOL, max drawdown 6.2%).

Run: `node main.ts` (Node 22+, no dependencies; the vendored shim in
`vendor/makefun-bot.ts` owns the harness wire protocol).
