# Stock Portfolio AR

An iOS app for tracking a stock portfolio, with an augmented reality view that shows each holding as a 3D bar. Built with SwiftUI, SwiftData, Swift Charts, RealityKit, and ARKit. Prices come from the [Alpha Vantage](https://www.alphavantage.co) API.

## Features

- **Portfolio:** name a portfolio on first launch. The main screen shows totals and each stock's shares, value, and gain/loss. Pull to refresh prices; swipe to delete a stock. The top-right menu opens Add Stock, Dashboard, and View in AR.
- **Add Stock:** search matches a built-in list of 10 tickers (AAPL, GOOGL, MSFT, TSLA, AMZN, META, NVDA, NFLX, AMD, INTC) by symbol or name. Pick one, then enter shares and a purchase date.
- **Stock detail:** price chart with 1D, 1W, 1M, 3M, 1Y, and ALL (5 years) ranges; touch it to see a point's price and change since the start of the range. Below it: shares, value, average cost, gain/loss, Sell Shares, and the transaction history (swipe to delete a transaction).
- **Dashboard:** total value, cost, and gain/loss; best and worst performer; each stock's share of the portfolio's value.
- **AR view:** point the camera at a horizontal surface to place one bar per stock, labeled with its ticker. Height is the stock's share of portfolio value; green is a gain, red a loss, gray flat. Tap a bar for a haptic tap and a panel with its chart and stats (it closes after 10 seconds).

Buys, sells, and chart points are priced at the daily close on that date, or the nearest earlier close within 10 days, or else the current price.

## Requirements

- Xcode 16.2 or later. The project targets iOS 18.2 (iPhone and iPad) and uses the Swift 5 language mode.
- An Alpha Vantage API key ([free key](https://www.alphavantage.co/support/#api-key)).
- For the AR view, a physical device that supports ARKit world tracking.

## Setup

1. Clone the repo and open `StockPortfolioAR.xcodeproj`.
2. In `StockPortfolioAR/Services/StockAPIService.swift`, set `apiKey` on line 4 (it ships as an empty string). Keep your key out of commits.
3. To run on a device, pick your own team (and a unique bundle identifier if needed) under Signing & Capabilities.
4. Build and run the `StockPortfolioAR` scheme.

Command-line simulator build:

```sh
xcodebuild -project StockPortfolioAR.xcodeproj -scheme StockPortfolioAR -sdk iphonesimulator CODE_SIGNING_ALLOWED=NO build
```

Unit tests in `StockPortfolioARTests` cover the stock and portfolio math, transactions, and API error messages. Run them with Product > Test (Cmd+U).

## Project layout

```
StockPortfolioAR.xcodeproj
StockPortfolioAR/               App target
├── StockPortfolioARApp.swift   App entry and first-run portfolio setup
├── Models/                     SwiftData models (Portfolio, Stock, Transaction) and chart types
├── View/                       Portfolio list, stock detail, add, sell, dashboard, chart
├── ViewModels/                 StockChartViewModel, plus an unused PortfolioViewModel
├── Services/                   StockAPIService (Alpha Vantage requests)
└── Utilities/                  Formatting extensions
AR/                             AR screen, ARView wrapper, session coordinator, view model (also in the app target)
StockPortfolioARTests/          Unit tests
StockPortfolioARUITests/        UI test target (empty)
```

## Limitations

- Only one portfolio is supported.
- Charts are built from daily closes with a separate API request per point, so there is no intraday detail (the 1D chart still reloads every 30 seconds). Points that fail to load, for example after the API rate limit is hit, are filled with simulated prices.

## License

MIT. See [LICENSE](LICENSE).

## Author

Dylan Vo, computer science student at Northeastern University (concentration in artificial intelligence). [LinkedIn](https://linkedin.com/in/dylan-vo-20k)
