# RiskDesk

A simple position size calculator and trade journal for forex and CFD traders. Version 1.0.0.

## What it does
- **Risk by %** or **Risk by money**: set your risk as a percentage of your balance, or as a fixed amount such as 150.
- Enter your stop loss and take profit in **pips** and get the lot size, money at risk and reward-to-risk ratio.
- Choose from a list of forex pairs, metals, oil, indices and crypto, and from 27 account currencies.
- **Journal**: add the trade, then close it with Hit SL, Hit TP or Close. Closed trades are locked and can't be edited or deleted in the app.
- Stats: net profit, net pips, win rate, average R, profit factor and a profit curve. Export to CSV.

## Screenshots

01. Empty calculator, Risk by %

![Empty calculator, Risk by %](screenshots/01-empty-calculator-risk-by-percent.png)

02. Prompt asking for a stop loss

![Prompt asking for a stop loss](screenshots/02-enter-stop-loss-prompt.png)

03. Account currency dropdown

![Account currency dropdown](screenshots/03-account-currency-dropdown.png)

04. Risk by % result with an empty journal

![Risk by % result with an empty journal](screenshots/04-risk-by-percent-result-empty-journal.png)

05. Position size result and Add to journal button

![Position size result and Add to journal button](screenshots/05-position-size-result-add-to-journal.png)

06. Open trade in the journal

![Open trade in the journal](screenshots/06-open-trade-in-journal.png)

07. Tap again to lock a trade

![Tap again to lock a trade](screenshots/07-tap-again-to-lock.png)

08. Locked trade, Risk by %

![Locked trade, Risk by %](screenshots/08-locked-trade-risk-by-percent.png)

09. Risk by money page, empty prompt

![Risk by money page, empty prompt](screenshots/09-risk-by-money-empty-prompt.png)

10. Risk by money, locked trade

![Risk by money, locked trade](screenshots/10-risk-by-money-locked-trade.png)

11. Risk by money, open trade with Hit SL, Hit TP and Close

![Risk by money, open trade with Hit SL, Hit TP and Close](screenshots/11-risk-by-money-open-trade-buttons.png)

12. Warning when risk is over 2% of the balance

![Warning when risk is over 2% of the balance](screenshots/12-risk-by-money-over-2-percent-warning.png)

13. Risk by money, two locked trades

![Risk by money, two locked trades](screenshots/13-risk-by-money-two-locked-trades.png)

14. Risk by money, three trades and profit curve

![Risk by money, three trades and profit curve](screenshots/14-risk-by-money-three-trades-profit-curve.png)

15. Risk by money, journal and results

![Risk by money, journal and results](screenshots/15-risk-by-money-journal-and-results.png)

## Run it locally
Open `index.html` in a browser. There is nothing to install or build.

## Deploy to Azure Static Web Apps
1. Push this repo to GitHub.
2. In the Azure portal, create a **Static Web App** and sign in to GitHub.
3. Choose this repo and the `main` branch. Build preset: **Custom**. App location: `/`. Leave the API and output locations empty.
4. Azure adds the GitHub Actions workflow for you. Every push to `main` redeploys the site.

## Limits
- The journal is saved in the user's own browser, so a determined person can still edit or clear it with developer tools.
- Pip values filled in automatically are estimates for pairs that don't end in USD, and for metals, oil, indices and crypto. Check the exact value with your broker.
- This is a calculator, not financial advice.
