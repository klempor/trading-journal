# Trading Journal

A trading journal for swing traders that runs entirely in your browser. Plan a setup, score it before you buy, size the position by your own risk, and see later what actually worked.

It is one HTML file. There is nothing to install, no account needed and no server.

![Dashboard with demo data](docs/dashboard.png)

*All screenshots use invented tickers and trades.*

## Features

- **Trade Planner** – score every setup from 0 to 100 before you take it, with must-pass rules that can reject it.
- **Stop suggestions** – each strategy has its own stop rule, based on ATR and weekly lows. Enter your own stop and the journal tells you whether it fits the rule, and by how much it is off.
- **Position sizing** – suggests a size from your risk per trade and shows the money actually at risk.
- **Auto-fill** – calculates the parameters of long setups from daily price history and shows how it got each value.
- **Watchlist and alerts** – shows setups close to their entry, and warns when an open trade reaches its stop or target.
- **Trades Log** – records entries, exits, fees, R-multiples and execution quality.
- **Dashboard** – win rate, expectancy, drawdown, portfolio heat, which parameters helped, and a comparison with the S&P 500.
- **Diary** – a daily note next to that day's trades, and all your lessons in one searchable list.
- **Your own strategies** – build them from a library of indicators, then share them with a text code or a file.
- **Google sync** (optional) – keeps trades, diary, settings and API keys the same on all your devices, through your own Google Drive.
- **Phone and computer** – on a phone, all screens are in a bar at the bottom and tables turn into cards.
- **Backup** – JSON backup and restore, plus Excel export and import.

## Quick start

**Use it online:** open **[klempor.github.io/trading-journal](https://klempor.github.io/trading-journal/)** and continue from step 3. Google sync works only there.

**Or use your own file:**

1. Download [`index.html`](index.html), or use **Code → Download ZIP**.
2. Put it in a permanent folder and open it in your browser. See [Your data](#your-data) for why the folder matters.
3. Press the gear at the top to open **Settings**, and enter your risk per trade, as a fixed amount or as a percentage of your account.
4. Optional: add the free API keys below.
5. Press **N** to plan your first setup.

## API keys

The journal works without keys, but then you enter prices and ratings yourself. Both services have a free plan.

| Service | What it adds |
|---|---|
| [Twelve Data](https://twelvedata.com/register) (recommended) | Auto-fill, stop suggestions, S&P 500 comparison, peak price of closed trades, and current prices |
| [Finnhub](https://finnhub.io/register) | Live prices, company names and earnings warnings |

Paste each key under **Settings → Market prices** and press **Test**.

## How it works

![New Setup form with demo data](docs/new-setup.png)

1. **Plan.** Choose a ticker and a strategy, then enter your entry price. The stop and size are suggested, and you can change both.
2. **Score.** Parameters are filled in from the price history, or you rate them yourself. Check them against the chart, because auto-fill only estimates.
3. **Buy.** Press **Bought** to move the setup to the Trades Log.
4. **Close and review.** Record the exit and a lesson. The Dashboard then shows which strategies and parameters paid off.

The score combines up to three groups: Context, Confluence and Predictive. The weights depend on the strategy, and you can edit them.

![Trade Planner with demo data](docs/planner.png)

![Strategies screen with demo data](docs/strategies.png)

### Built-in strategies

| Type | Idea | Suggested stop |
|---|---|---|
| Breakout Retest | Price returns to a resistance it broke | 1 weekly ATR, or just under a weekly low inside that distance |
| Support Retest | Price returns to a support that held | Same as above |
| Ziv Method | Retest of a weekly zone in a weekly uptrend | Same as above |
| Gap Pullback | First small pullback after a strong gap up on heavy volume | 2 daily ATR |
| Weekly Support Trend | Weekly support in a stock with rising weekly lows | 4 daily ATR |
| Sharp Dip in Uptrend | Fast drop while price stays above its 200-day average | 4 daily ATR |

The last three show historical hit rates in the app. Their ratings were tuned on the same data they were tested on, so **treat those numbers as unproven**. The Ziv Method is an independent interpretation and is not affiliated with or endorsed by anyone.

## Your data

- Trades, notes, settings and API keys are saved in **your browser's local storage**. There is no server that receives them.
- The data belongs to one browser and one file location. **If you move or rename the file, or switch browser, the journal may look empty.** Clearing site data deletes it.
- With **Google sync** on, a copy is also kept in a private app folder in your own Google Drive, including your API keys. The journal cannot see your other files.
- **Back up regularly** with **Download backup** under **Settings → Sync & backup**, and restore it with **Choose file** in the same place. API keys are not included in backups.
- The browser contacts Finnhub and Twelve Data directly, with your key and the tickers you look up. With Google sync on, it also contacts Google. Fonts, charts and Excel support load from Google Fonts and cdnjs, so those need an internet connection.

## Google sync

Sync works when the journal is opened from a website, not from a local file. Press **Connect Google account** under **Settings → Sync & backup** on each device.

- While you are signed in, changes upload a few seconds after you make them, and changes from other devices arrive when you open or return to the journal and every two minutes.
- Changes from two devices are merged trade by trade and field by field. If the same field changed on both, the newer value wins. Diary text from both is kept.
- On a new device you connect once. Your trades, settings and API keys are downloaded and stay in that browser.
- Google sign-in lasts about an hour. After that the journal keeps working without asking for anything. Only when you have changes that are not backed up, a bar at the top offers **Back up now**, which signs you in again and syncs.
- While you are signed out, the journal can't know about changes from your other devices. Click the cloud icon to fetch them.
- To delete the copy, open Google Drive on a computer → **Settings → Manage apps**, and use **Options** next to the app to disconnect it. Google then deletes its private folder.

If you host your own copy, create an OAuth client ID (type **Web application**) with the Google Drive API enabled, add your site's address as an authorized JavaScript origin, and replace `GCID` in `index.html` with your own. If you leave `GCID` empty, sync is hidden.

## Keyboard shortcuts

| Key | Action |
|---|---|
| `1`–`6` | Switch tabs |
| `N` | New setup |
| `L` | Log a trade directly |
| `/` | Search |
| `R` | Refresh prices |
| `T` | Change theme |
| `?` | Show shortcuts |

## Development

All the HTML, CSS and JavaScript is in `index.html`, with no build step. Edit the file and refresh the browser.

## Disclaimer

This is a personal record-keeping tool, not financial advice. Scores, stops and sizes are calculations, not recommendations. Market data can be late or wrong, so check prices with your broker before you trade.

## Privacy

See the [Privacy Policy](https://klempor.github.io/trading-journal/privacy.html) and [Terms of Service](https://klempor.github.io/trading-journal/terms.html).

## License

[MIT](LICENSE)
