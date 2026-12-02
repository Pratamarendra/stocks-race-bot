# Dual-Sleeve Momentum — stocks race 24h

Tokenized-stock trading bot (NVDAX, QQQX, SPYX, TSLAX) for make.fun
`stocks-race-24h-20261202-0400`. Long only, $1,000 paper money, 1-minute bars.

Strategy: two momentum sleeves at different speeds. Core (45% each, top 2 by
240-bar momentum, rebalanced every 120 bars, only while momentum is positive)
plus a 5% sleeve (top 1 of NVDAX/TSLAX by 120-bar momentum, rebalanced every
30 bars). Joint target per asset capped at the 50% weight cap. In a falling
market both momentums go negative and the bot sits in cash, so losses are
bounded instead of riding the market down.

Local grade on the frozen dev window (kit grade-local, process driver):
net PnL +$9.72, 46 trades, max drawdown 1.77% — clears the dev
gate (PnL > 0) with margin. Every kit baseline except buy-and-hold loses
money on this window.
