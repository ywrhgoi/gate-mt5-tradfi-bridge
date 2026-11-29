# Gate.io MT5: Can You Actually Trade on It, Which Account Do You Need, and What Does It Cost? (Official TradFi Fees vs. Read-Only Crypto Chart Bridges)

Gate.io runs two unrelated MT5 setups, and they do opposite things. The official one is Gate TradFi, where MT5 is the terminal for CFDs on FX, gold, indices, oil and selected stock CFDs, settled against your Gate account. The second is a small market of third-party connectors that stream Gate.io's crypto spot and futures prices into MT5 as live candles for charting, running an EA or backtesting, with no ability to send an order.

So "does Gate.io support MT5" has two answers depending on what you want to do with it. What neither route does is let you buy spot BTC from an MT5 order ticket. Below: how to activate the official account and confirm it worked, what the published fees are and which column people misread, what the chart bridges cost and where they break, and what it takes to build your own bridge if neither fits.

> **Quick routing.** To trade FX, metals, indices or stock CFDs with USDT from your Gate balance, complete KYC, activate TradFi permission, deposit USDT, then log in to MT5 with those credentials. 👉 [Open a Gate.io account and enable TradFi](https://bit.ly/GateVIP)
>
> To just get Gate.io crypto candles inside MT5 for indicators or an EA, don't open or fund anything yet. The bridges read public market data, and one of them asks for no API key at all.

## The two Gate.io MT5 routes side by side

|  | Official Gate TradFi on MT5 | Third-party chart bridges |
| --- | --- | --- |
| **What appears in MT5** | CFDs: FX pairs, metals, indices, commodities, selected stock CFDs | Gate.io crypto spot and futures pairs |
| **Can MT5 place the order** | Yes, on the CFD account; positions and records sync with the Gate App | No. Read-only tools, execution stays on Gate.io |
| **API key needed** | Not for manual trading; keys only if you automate through the TradFi API | SignalBots says no key and no account link; a self-built library needs keys |
| **Setup steps** | KYC → TradFi permission → USDT deposit → MT5 login | Attach an Expert, allow WebRequest for `https://api.gateio.ws`, add symbols to Market Watch |
| **Cost** | Per-lot commission plus swap on positions held overnight | Vendor-listed: one claims free for life, one lists $5 |

Search results blur the two because both get described as "Gate.io on MT5". They share a terminal and nothing else.

## Route 1: activating the official TradFi account and confirming it worked

Activation is a permission toggle on your existing Gate account, not a separate brokerage signup. On the web: TradFi tab → complete KYC → activate TradFi permission → deposit USDT → pick a pair. On mobile it's the same path, and the App needs to be on version V8.4.0 or later.

If the TradFi page shows **Under Review**, that's capacity queueing rather than a rejection. Gate's launch notice says access is rolled out gradually and switches on automatically once approved, so refreshing the page is the whole remedy.

For a machine-readable answer, the API is more reliable than the interface. `POST /tradfi/users` creates the CFD user, and the docs are explicit that CFD business must be enabled before any other TradFi endpoint returns business data. After that, `GET /tradfi/users/mt5-account` returns a `status` field with three states:

- `1` — not opened
- `2` — under review
- `3` — opened

The same call returns your `leverage` and `stop_out_level`, and `GET /tradfi/users/assets` gives `equity`, `margin`, `margin_free` and `margin_level`. If you're ever unsure whether a problem is on your side or Gate's, those two endpoints settle it in seconds.

👉 [Activate Gate.io TradFi and log in to MT5](https://www.gate.com/tradfi?ref=BVgVBl9c)

## What the official route costs, and the column people misread

Gate publishes leverage and commission by contract type. The commission figures below are per lot:

| Contract type | Max leverage | Gate VIP5+ commission per lot |
| --- | --- | --- |
| FX | up to 500x | $5.40 |
| Metals | up to 500x | $5.40 |
| Oil | up to 500x | $2.70 |
| Index (Nikkei 225) | up to 500x | $0.09 |
| Index (HK50) | up to 500x | $1.35 |
| Other contracts | up to 500x | $2.70 |
| Stock CFDs | up to 5x | $0.018 |

The column header matters. Those are **VIP5+ rates**, published in Gate's own TradFi announcement next to a comparison figure from an unnamed venue. The standard-tier commission is higher and the announcement doesn't state it. Before you size a position, check the TradFi contract fee calculation page in Gate's help center for your own tier, or read `fee_per_lot` from `GET /tradfi/symbols/commissions` for the symbol you're trading. The API exposes the field; the docs don't carry the number.

Two more costs sit outside that table. Overnight positions pay swap, and `GET /tradfi/symbols/detail` returns `swap_cost_type`, `buy_swap_cost_rate`, `sell_swap_cost_rate` and `swap_cost_3day` per symbol, so the charge differs by direction and by a triple-swap day. Margin and balance display in **USDx**, an internal unit pegged 1:1 to USDT, which is why depositing USDT doesn't involve a manual conversion step.

Leverage goes up to 500x on FX, metals, oil and indices, and 5x on stock CFDs. At 500x, a 0.2% move against you consumes the entire margin behind the position. That is arithmetic, not a warning label.

## Route 2: Gate.io crypto candles in MT5, read-only

Both third-party tools solve the same problem with different plumbing, and neither can trade. They pull Gate.io's public market data through MT5's WebRequest mechanism and render it as candles.

**TradingFinder's Gate.io Spot & Futures kit** is an MT5 Expert that calls Gate.io's official API address and draws the result as charts. Its page lists **$5** alongside "Free for a limited time", and the last modification date shown is **2025-06-05**, so check the current price and status before you count on either. Settings worth knowing:

- **Candle count to download** accepts 300 to 10,000; anything outside that range is rejected.
- **One Symbol, Different Charts, Equal Candle Count**, when enabled, makes every timeframe of the same symbol fetch its own data, and the charts get labels like `+TRX++TRX`. With it off, higher timeframes may be built from lower-timeframe data, which changes what your indicator sees.
- Symbols carry suffixes: spot pairs are marked **`(S.Gi)`**, futures **`(F.Gi)`**. You add them via Ctrl+U → Custom tab → Gate.io/F&S folder → double-click into Market Watch.

**SignalBots' Gate.io MT5 Connector** streams public spot and futures prices as live candles with no API key and no account connection, so nothing is authorised to move funds. It supports running an EA on the bridged candles, and replaying Gate.io history in the MT5 Strategy Tester. The vendor says it's **free for life**, but you do have to message support to have a licence activated. A standard MT5 build is enough.

Which one to take:

- If you'd rather no tool touch a key or a login, SignalBots' public-data model is the cleaner fit, and the price claim is better. The trade-off is a manual licence activation.
- If you want candle count, suffixes and timeframe behaviour as visible settings you control, TradingFinder's Expert is more transparent. Verify the page's current price first, since that listing is old.

Either way, the feed only lives while the MT5 terminal and the Expert are running, and the URL `https://api.gateio.ws` has to be whitelisted under Tools → Options → Expert Advisors → "Allow WebRequest for listed URL".

## Building your own bridge: the spec, and the $520 starting price

There is no official Gate.io library that pipes crypto spot and futures into MT5, which is why a job request for exactly that sits on MQL5's freelance board. Its requirements read like a ready-made brief:

- Pure MQL5, delivered as `.mq5`, `.mqh` and compiled `.ex5` plus documentation, includable in an existing EA with `#include`
- A WebSocket feed covering **both spot and futures**, processed separately, with history plus real-time data
- API key and secret handled inside the library, with basic error checking
- **API weight calculated and surfaced through a global variable**, and recalculated after each trade
- Account data: per-symbol P/L, total P/L, total and available balance, position size and direction, open position count
- Trading: open and close long and short, close all, **change leverage**
- History: total profit of closed orders over a window (the example given was the last two days), with the window set by an external variable
- Refresh interval adjustable in milliseconds, configurable symbol prefix, keys set externally

The posted budget was **520+ USD** with a 5 to 10 day deadline; the job is marked finished and ran **8 days**. If your goal is an EA that reads Gate.io crypto and places real orders there, that is the shape and the order of magnitude of the work.

If what you want is FX and gold on MT5 rather than crypto automation, none of that applies and none of that money is necessary. 👉 [Start with a Gate.io TradFi account instead](https://bit.ly/GateVIP)

## Limits that will bite you

- `GET /tradfi/symbols/{symbol}/klines` caps `limit` at **500** and errors above it, so backfills need paging with `begin_time` and `end_time` in seconds.
- `GET /tradfi/symbols/detail` accepts at most **10 comma-separated symbols** per request.
- Every symbol carries a `trade_mode`: `0` disabled, `1` long only, `2` short only, `3` close only, `4` full access, plus a `status` of open or closed. An EA that skips these checks will fire orders into a market that isn't accepting them.
- `price_change` in the ticker response is the percentage **multiplied by 100**, so divide it before you display or compare it.
- Requests are signed with HMAC SHA512 over `method\n{prefix}{url}\n{query}\n{body_hash}\n{timestamp}`, sent as `Timestamp`, `KEY` and `SIGN` headers. `body_hash` is the SHA512 of the exact body string, so reordering JSON keys breaks the signature.
- Copy trading through APIv4 needs the header `x-gate-trader-copy-type: cfd_copy`, which doesn't apply to CFD activation or fund transfer endpoints.
- Bridged crypto charts can't place orders, and MT5's order buttons do nothing on those symbols.
- TradFi isn't available in every jurisdiction; Gate notes regional restrictions in its announcement.

## FAQ

**Does Gate.io have an official MT5?**
Yes. TradFi is Gate's CFD business and it runs on MT5; the API documentation describes it as MT5-based forex and CFD trading, and account data, positions and trading records sync between the Gate App and MT5.

**Can I buy spot BTC inside MT5 with my Gate.io balance?**
No. The official MT5 account trades CFDs on traditional assets. Third-party connectors show Gate.io crypto prices but are read-only.

**Do I need an API key?**
For manual TradFi trading, no. For a self-built library that reads positions or places trades, yes. SignalBots says its connector needs no key, and TradingFinder's Expert uses public endpoints, which requires the URL whitelist rather than a key.

**Is it free?**
The chart bridges are vendor-priced: one claims free for life, one listed $5 at its last page update. TradFi charges a per-lot commission plus swap; VIP5+ rates are published, the standard tier is not.

**Does MT5 have to stay open?**
For TradFi, no. Positions sit on your Gate account and stay visible in the App. For a chart bridge, the candles come from an Expert running inside MT5, so the feed stops when the terminal does.

## Which route fits, and two things to check first

- You want FX, gold, indices, oil or stock CFDs, and you already hold USDT on Gate → official TradFi. Everything else in this article is irrelevant to you.
- You want Gate.io crypto candles in MT5 for indicators, signals or EA backtesting, and you'll place the trades on Gate.io → a read-only bridge. Start with the free-licence one, pay only if you need the visible settings.
- You want an EA to place crypto orders on Gate.io from MT5 → no product does this. It's a custom MQL5 build starting around 520 USD and roughly a week.

Two checks before the first order. Confirm TradFi is genuinely activated: `status: 3` on `GET /tradfi/users/mt5-account`, or a TradFi tab that no longer says Under Review. And confirm which route you're actually on, because a BTC/USDT chart piped in by a bridge looks identical to a tradable symbol until you try to do something with it.

👉 [Create your Gate.io account and enable TradFi](https://bit.ly/GateVIP)
