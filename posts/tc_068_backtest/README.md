# 5 ways your backtest is lying to you

Our backtest truth checklist. Run all 8 before you trust a result:

1. Every price really traded. Check opening ticks, gaps and missing bars. Stale prices create fake profits.
2. Signals use only past data. Nothing from the same candle's close if you enter at its open.
3. Real costs on every trade: brokerage, STT, exchange charges, slippage.
4. Fills you could actually get. Skip stocks locked at upper or lower circuit; model stop-loss fills worse than the screen price.
5. A locked-away test period you looked at only once.
6. Both halves of history profitable, not just the total.
7. Results still hold when you remove the 3 best trades.
8. Check return levels, not just the chart's shape. Two curves can move together and still be far apart in rupees.

Want your strategy run through this checklist? Reply with your rules (instrument, timeframe, entry, exit, stop) and we'll explain how our strategy check works.

See a full sample report (we tested a popular Heikin-Ashi setup on 2 years of real option prices) and send your rules here: tradecopilot.in/strategy-test. The Strategy Truth Test is ₹4,999 per strategy, report in 3 working days; we confirm your rules and the price before anything is charged.

(We test your rules. No tips or calls.)

## Sources
Stale 9:15 tick: 53 recorded days, 12,839 NIFTY option contracts (2026-11-09). 100+ versions on one window: Edge Engine M0 knowledge base (2026-11-10). Overnight drift +9.4 bp/night vs ~2x cost: calendar result 2026-11-12. Upper-circuit 1.4%: replica2 2026-11-12. 97% / 12-34 pts: mcap follow-up 2026-11-12.
