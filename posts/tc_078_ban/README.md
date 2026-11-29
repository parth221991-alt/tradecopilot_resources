# Your stock hit F&O ban. Now what?

**The F&O Ban-Day Checklist (TradeCopilot)**

**What a ban is, in plain words**
- Each stock in F&O has a Market-Wide Position Limit (MWPL), a cap on total open positions across all traders.
- MWPL = the lower of 15% of the stock's free float or 65 times its average daily delivery value, with a floor of 10% of free float. Limits are recalculated periodically (quarterly, per broker explainers).
- Since SEBI's circular of 29 May 2025 (SEBI/HO/MRD/TPD-1/P/CIR/2025/79), open interest is measured as Future Equivalent OI (FutEq OI): positions are weighted by delta. A future counts fully, an option counts by its delta (calls between 0 and +1, puts between 0 and -1).
- Ban starts: when FutEq OI crosses 95% of MWPL.
- Ban ends: when FutEq OI falls below 80% of MWPL.
- Clearing corporations monitor FutEq OI intraday at least 4 times, at random.

**What you may and may not do during a ban**
- Allowed: square off, reduce your position.
- Not allowed: anything that increases your exposure. SEBI's text: any trading after a stock enters ban "should result in reduction of FutEq OI on end of day basis".
- Breaches attract penalties, which brokers recover from the client. Some brokers also force-reduce non-compliant positions intraday (for example, Kotak says after 2:00 PM). Check your own broker's policy page.

**Your 2-minute pre-open routine**
1. Open NSE's "Securities in Ban Period" list (nseindia.com → Market Data → F&O → Securities in ban period). Your broker app usually shows it too.
2. Compare it with your open F&O positions.
3. For each match, decide BEFORE the open: hold as is, reduce, or exit. Write it down.
4. Do not add, average down, or roll up exposure in a banned stock.
5. Already holding a stock that is often in the news or heavily traded in F&O? Write your ban-day rule for it today, not on the day it enters ban.

**Write this rule into your trading plan**
"If a stock I hold enters F&O ban, I will [hold / reduce by half / exit] at [time]. I will not add to it until it exits the ban."

**After the day**
- Journal every trade in a banned stock: why you took it, the fill, the cost.
- Over time, check whether ban-period trades help or hurt your P&L. Crowded stocks often move fast and spreads can widen, so your journal is the honest judge.

**Want this automated?** TradeCopilot (tradecopilot.in) is an AI trading journal: tag trades, see P&L by setup and situation, and get AI analysis of your own behaviour. If you trade fixed rules, we can also code a custom bot from your OWN rules, including a "skip or exit banned stocks" check.

Education only. Not investment advice. No tips, no calls.

## Sources
- https://www.kotakneo.com/bulletins/sebi-new-f-o-rules-explained-delta-based-oi-new-mwpl-what-it-means-for-your-trading/ — ban entry at FutEq OI ≥ 95% of MWPL, exit below 80%, MWPL = lower of 15% free float or 65x ADDV with 10% floor, delta weighting, allowed/not allowed during ban, at least 4 random intraday checks, penalties recovered from clients, broker force-reduction after 2 PM, circular number SEBI/HO/MRD/TPD-1/P/CIR/2025/79
- https://www.5paisa.com/blog/sebis-fo-ban-rules-put-delta-based-trading-restrictions-under-the-spotlight — 95% entry / 80% exit, MWPL formula with 10% floor, limits recalculated every quarter, May 29, 2025 circular, ban thresholds measured on delta-adjusted exposure
- https://www.businesstoday.in/markets/story/sebi-equity-fo-rules-futeq-method-mwpl-risk-management-478321-2025-05-29 — SEBI announcement 29 May 2025; trades after ban entry must reduce FutEq OI by end of day; intraday monitoring at least four random times
- SEBI circular SEBI/HO/MRD/TPD-1/P/CIR/2025/79 dated 29 May 2025 (text quoted in exchange circulars, found via web search 2026-11-28; sebi.gov.in was unreachable from our network today) — "Once the market wide Open Interest for any scrip exceeds 95% of the MWPL ... trade only to decrease their positions"; "should result in reduction of FutEq OI on end of day basis"
