# Market Movers (n8n)

An [n8n](https://n8n.io) workflow that sends you a Telegram **awareness feed** for the companies in the **S&P 500, Nasdaq-100 and FTSE 100**. It covers big share moves (up or down 5%+) and market-moving news, each with a one-line explanation written by a local AI model through [Ollama](https://ollama.com).

It answers "what just happened, and to whom?", e.g. *Targa rises after agreeing $13.3bn deal to acquire Kinetik*. It doesn't predict prices. Free news usually arrives after professional traders have acted on it, so each alert shows how far the share has already moved.

![Workflow](screenshots/workflow.png)

<p align="center"><img src="screenshots/example-alert.png" width="480" alt="Example alerts and digest"></p>

## What it does

**Every 30 minutes on weekdays (07:00–21:30 UK):**

1. **Loads the universe**: about 610 companies with today's moves, from TradingView's screener. Index membership comes from TradingView, so there are no lists to maintain.
2. **Finds big moves**: shares up or down `MOVE_PCT` (5%) or more. A share is only alerted again the same day after a further `FURTHER_MOVE_PCT` (3%). Moves are only counted while that market is trading or just after it closes, so stale moves from the day before aren't repeated.
3. **Gathers fresh news** and matches each headline to a company in the universe:
   - Google News searches for market-moving phrases: guidance changes, profit warnings, takeovers, multi-billion deals, analyst rating changes;
   - new [SEC 8-K filings](https://www.sec.gov/cgi-bin/browse-edgar?action=getcurrent&type=8-K), which US companies must file after material events;
   - [Finnhub](https://finnhub.io) market news (optional, free key).
4. **Asks the AI model** about each company with a big move or new news. It returns:
   - a one-line, Trading 212-style explanation;
   - whether the news is material;
   - the likely direction and the impact (high, medium or low).
5. **Sends** big moves and high-impact news to Telegram straight away, in one message. Medium-impact news waits for the **21:40 digest**. Anything not material is dropped.
6. **Remembers** every headline it has assessed, so a story is never assessed twice, and allows one news alert per company per day.

**On Sundays** it records each alert's price 1 week, 1 month and 3 months later, so you can see whether the alerts pointed the right way.

If a run fails, you get a single Telegram message saying where it broke.

## Setup

1. **Import** `workflow.json` into n8n: *Workflows → Import from file*.
2. **Create two data tables** and select them in the data table nodes:

   **market_movers_alerts**

   | column | type | | column | type |
   |---|---|---|---|---|
   | alert_date | text | | why | text |
   | alerted_at | date | | event | text |
   | kind | text | | direction | text |
   | symbol | text | | impact | text |
   | ticker | text | | sources | text |
   | name | text | | delivered | text |
   | exchange | text | | t212_tradable | text |
   | country | text | | t212_ticker | text |
   | isin | text | | price_1w, price_1m, price_3m | number |
   | currency | text | | price_1w_on, price_1m_on, price_3m_on | text |
   | indexes | text | | return_1w_pct, return_1m_pct, return_3m_pct | number |
   | move_pct, price_at_alert, market_cap_usd_bn | number | | | |

   **market_movers_seen**: `key` (text), `symbol` (text), `seen_at` (date).
3. **Ollama**:
   - add an *Ollama* credential pointing at your server, e.g. `http://localhost:11434`;
   - choose a model in **Ollama model**. It was built with `gemma4:26b`; any instruction-following model of about 8B parameters or more should work.
   - Prefer a hosted model? Swap the Ollama node for OpenAI, Anthropic or another chat-model node.
4. **Telegram**:
   - create a bot with [@BotFather](https://t.me/BotFather) and add it as a credential on the three Telegram nodes;
   - put your chat ID in **Settings** and in **Tell me it failed**.
5. **Edit Settings** (below). Run the workflow once by hand: test runs build the message but don't send or log anything, unless `SEND_ON_MANUAL_RUN` is `true`. Then activate it.

### Settings

| setting | meaning |
|---|---|
| `INDEXES` | Index lists to cover (TradingView symbol sets). S&P 500, Nasdaq-100 and FTSE 100 are set up |
| `MOVE_PCT` | Daily move that triggers an alert (default 5%) |
| `MAJOR_MOVE_PCT` | Shown as 🚀 / 🔻 instead of 📈 / 📉 (default 10%) |
| `FURTHER_MOVE_PCT` | Extra move needed to re-alert the same share on the same day |
| `NEWS_HOURS` | Ignore headlines older than this |
| `MAX_COMPANIES_PER_RUN` | Most companies sent to the model per run (biggest moves first) |
| `MAX_PER_MESSAGE` | Stocks per Telegram message; the rest become "+N more" |
| `TELEGRAM_CHAT_ID` | Where alerts go |
| `SEC_CONTACT` | Contact email sent to the SEC, which asks automated clients to identify themselves |
| `T212_ENABLED` | Show whether each stock is tradable on Trading 212 (see below) |
| `SEND_ON_MANUAL_RUN` | Let manual test runs send and log |

### Optional add-ons

- **Finnhub market news:** get a free key at [finnhub.io](https://finnhub.io), enable **Finnhub market news**, and add a *Query Auth* credential with name `token` and your key as the value.
- **Trading 212:** create a read-only API key with the *Metadata* scope, enable **Get T212 instruments**, add a *Basic Auth* credential (key as user, secret as password) and set `T212_ENABLED: true`. Each alert then shows ✅ or ❌ for whether you can buy that stock on Trading 212. The workflow never places orders.

## Data sources and limits

- **TradingView screener:** prices, moves and index membership. It's an unofficial public endpoint (no key), so it could change without notice; the workflow retries three times and then reports the failure.
- **Google News RSS, SEC EDGAR, Finnhub:** news. Finnhub's free tier covers US companies.
- **The AI only summarises headlines.** Its verdicts can be wrong, so treat this as an awareness feed, **not financial advice**. The Sunday scorecard is there so you can judge it.

## License

MIT
