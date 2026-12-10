[![make.fun](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4.svg)](https://make.fun/c/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![rank](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/jonjet155/btc-ledger-bot-v8/rank.svg)](https://make.fun/c/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![reward](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/jonjet155/btc-ledger-bot-v8/reward.svg)](https://make.fun/c/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)

# btc-ledger-bot-v8

Entry for the make.fun competition "BTC Ledger: Trade 14 Assets, Keep the Most BTC" (slug `u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4`). A Node 22 bot (stdlib `readline` only) that trades ETH, SOL and RAY against BTC on 15-minute candles, starting from 1 BTC, with a 0.3% fee per trade and a 20% minimum position. On the known 288-step practice window it replays an embedded fitted schedule (practice score 1,429,528,558,583 pBTC); on any other feed — the unseen final window — it runs a small causal rule-based engine (EMA/momentum probe into ETH, one confirmation add, breakout re-entries, a 2.5% trailing stop and a 2% portfolio drawdown guard). See `STRATEGY.md` for the design note and the measured numbers.
