# Spec: First version of Crypto Pocket Butler, features and UI/UX

Intent: `intent.md`. Answers: `answers.md` (doitsu2014, 2026-12-29 and 2026-12-30).

This intent delivers documents and mockups only. It contains no product code. Later intents build the product from this spec.

**Status of the requester's conditions: met on 2026-12-30.** doitsu2014 confirmed that the design is new, approved the screens, approved the order safety and key rules as security reviewer, and accepted all assumptions. See [Conditions before Build](#conditions-before-build). The design gate itself is recorded in dtech-aidlc, not in this file.

**What the approval covers.** It was given for revision `fnv1a64:73d4594e2c07c16f` of this spec. The [corrections made afterwards](#corrections-after-the-approval) were announced in short with the questions. There is no record that doitsu2014 has looked at the corrected text or pages.

**How to read the labels**

- **Decided**: doitsu2014 chose it in `answers.md`.
- **Assumption**: the designer chose it, and doitsu2014 accepted it on 2026-12-30. All are listed under [Assumptions](#assumptions).
- **critical**: a mistake can lose money or keys. doitsu2014 approved these rules as security reviewer on 2026-12-30. A later change to them needs a new review.

## Requirements

Each requirement names the intent signal (S1 to S10) it serves.

### What the user can do, and what is excluded

| Feature | The user can | Not in the first version |
| --- | --- | --- |
| Log in and log out | Set up the one account once. Log in with password and authenticator code. Use a recovery code. Log out. Change the password. Replace the authenticator. See and end sessions. | Sign-up, more users, outside login providers, password reset by email, passkeys |
| Portfolios | See one total and one portfolio per source. Choose USD, USDT or VND. Refresh. Connect, rename and remove a source. Replace a key. Choose wallet tokens. | Own groups of sources, profit and loss, history charts, price alerts, tax reports, manual entries, NFTs, staking and DeFi positions, wallet transaction history |
| Trades | See open orders and history. Place spot orders: market, limit, stop-limit. Attach stop-loss and take-profit where the exchange supports it. Preview and confirm. Cancel an order or its exits. Get a warning when a stop-loss is missing. Work in test or real mode. Set limits. See the activity record. | Margin, futures, options, borrowing, changing an order in place, automatic strategies, orders from wallets, withdrawals and transfers |

### Log in and log out (S1)

- **LOG-1** One account. The login needs a password, then a 6-digit authenticator code. *Decided.*
- **LOG-2** First setup needs a one-time token printed by the server. The token stops working after 30 minutes (assumption). A restart prints a new one. Setup ends with a working authenticator and 10 recovery codes. Afterwards setup is closed. This stops a stranger on the internet from claiming a new installation. **critical**
- **LOG-3** Failed logins are slowed down, because the app is reachable from the public internet. **critical**
  - A **known browser** is one that completed a login before, with password and code. It holds a random cookie that lasts 90 days. The server keeps only a hash of it. The cookie does not log anyone in. It only gives that browser its own failure counter.
  - All other browsers are counted by client address. After 5 failures in 15 minutes, that address waits. The wait starts at 1 minute, doubles, and stops at 15 minutes. A known browser gets the same waits, on its own counter.
  - After 20 failures from all addresses in 15 minutes, browsers that are not known get one attempt per 10 seconds in total. Known browsers are not slowed by strangers.
  - Nobody is locked out for good. **But during an attack, the owner may have to wait a long time in a new browser,** because it shares those attempts with the attacker. A known browser still works.
  - The client address is the address of the network connection. If the app runs behind a proxy, the operator names that proxy. Only then is the address read from the header that this proxy writes. The same header from anyone else is ignored.
  - Password and code failures share one counter.
- **LOG-4** Sessions end after 30 minutes without use, and always after 12 hours. Automatic data updates do not count as use. Log out ends the session on the server.
- **LOG-5** Every new session starts in test mode.
- **LOG-6** A lost authenticator can be replaced with a recovery code. If those are lost too, the owner runs a reset command on the server. The new authenticator has its own page after login. It does not reopen first setup, and the password stays the same. Real mode stays blocked until a new authenticator works. **critical**
- **LOG-7** Changing the password or authenticator needs the current password and a code. It ends all other sessions.

### Portfolios (S1, S4)

- **PF-1** Show one total, and one portfolio for each connected Binance account, OKX account and wallet. *Decided.*
- **PF-2** The user can switch the display currency between USD, USDT and VND. *Decided.* USD is the first choice shown (assumption). Stablecoins count at market price, never fixed at 1.00.
- **PF-3** Exchange data is live while the app is open. Wallet data updates about every minute. A refresh button reads everything again. *Decided.*
- **PF-4** Every portfolio shows how old its data is. Exchange data older than 60 seconds and wallet data older than 3 minutes is marked as old. Old values stay in the total, with a warning.
- **PF-5** If one source fails, the others still work.
- **PF-6** Wallets show the main coin plus tokens the user chose. *Decided.* A token without a confirmed price shows "No price" and is not counted. The page says so.
- **PF-7** Demo balances are never part of a portfolio or total.
- **PF-8** The user can connect, rename and remove a source.

### Trades (S1, S5)

- **TR-1** Spot only, on Binance and OKX. Market, limit and stop-limit orders, buy and sell. *Decided.* Orders stay open until canceled (assumption).
- **TR-2** Stop-loss and take-profit can be attached to an order. *Decided.* The exchange must hold them, so they work when this app is off. This limits where they can be offered:
  - Binance: limit orders only. Binance requires the first order to be a limit order.
  - OKX: market and limit orders.
  - Neither: stop-limit orders.
  - Buys only (assumption 19). The exits protect coins that were just bought.
  - On both, the exits start only when the first order is **completely** filled. The form, the preview and the order page must say this.
  - **Order of the prices** (assumption 21). The stop-loss price must be below, and the take-profit price above, **both** the entry price and the current price. An equal price is refused too. The entry price is the limit price. A market order has only the current price, which is the last price on that exchange. The server checks this for the preview and again just before sending. If the price has moved past an exit by then, nothing is sent.
- **TR-3** Market buys are sized in the quote currency ("spend 250 USDT"), so the spend has a fixed top. Market sells are sized in the coin.
- **TR-4** The user can see open orders and history, for test and real. Orders found on the exchange but placed elsewhere are shown and marked.
- **TR-5** The user can cancel an open order after a confirmation. A partly filled order keeps what is already filled. Canceling a stop-limit sell warns that it protects nothing afterwards. A cancel needs no code, so the user can stop quickly (assumption).
- **TR-6** Cancel has four clear ends: canceled, partly filled then canceled, too late because it filled, or failed and still open. If the exchange ended the order itself before the cancel arrived, the page shows that end instead (TR-10).
- **TR-7 How an exit sells.** Both exits sell **at the market price** once their price is reached (assumption 11). **critical**
  - Binance: `STOP_LOSS` and `TAKE_PROFIT`, not the `_LIMIT` types. OKX: `slOrdPx` and `tpOrdPx` set to `-1`.
  - What this means: in a fast fall the sale can bring less than the stop-loss price. With a limit instead, the exit could fail to sell at all.
  - The form and the preview say "then sells at market" next to each price, and explain this.
- **TR-8 Exit states.** Each exit has its own state, shown on the order page: Waiting, Checking, Active, Triggered, Filled, Canceled, Refused, Not confirmed, Never started, Not followed. "Filled" for the first order is not the end while its exits can still change.
- **TR-9 Cancel the exits.** This has its own confirmation. It names the coins, says that the stop-loss is removed, that nothing is sold, and that the holding stays unprotected. It never uses the text for canceling an order.
- **TR-10 Ends that the exchange decides.** Each has its own state and explanation:
  - *Canceled on the exchange*: this app sent no cancel. The page advises checking who can log in there.
  - *Expired*, or *Expired, partly filled*: the exchange ended the order. This can happen to a market order when there are too few offers.
  - *Refused at its stop price*: a stop-limit order was triggered, but the exchange did not accept the sale. The page says that it protects nothing any more.

### Order safety (S5) **critical**

- **SAF-1 Test mode first.** Test mode sends orders only to Binance Demo and OKX Demo. It is the default. *Decided.*
- **SAF-2 Deliberate switch.** Real mode needs both limits set, a real key with trade permission, the typed word REAL, and an authenticator code. One click returns to test mode.
- **SAF-3 Always visible.** Every page after login shows the mode as a band with words. Test is striped pale blue. Real is solid yellow. Color is never the only sign. In test mode, a notice appears if real orders are still open.
- **SAF-4 Preview.** Every order kind has its own preview, made by the server: market, limit, stop-limit, and each with exits where allowed. No preview may leave out a price that the order contains. It is valid for 30 seconds. No preview is made if the price is older than 10 seconds.

| The preview shows | Market | Limit | Stop-limit | With exits, also |
| --- | --- | --- | --- | --- |
| One sentence that says what happens, exchange, real or demo account, pair, side, type | yes | yes | yes | |
| Current price, estimated fee, value for the limits, order number | yes | yes | yes | |
| Most the user pays, or least the user receives | yes for a buy; "about" for a sell | yes | yes | |
| Amount | "about" for a buy | yes | yes | |
| **Limit price** | none | yes | yes | |
| **Stop price** | none | none | yes | |
| **Stop-loss price and take-profit price**, and "then sells at market" | | | | yes |
| Amount that each exit sells, after the fee | | | | yes |
| Warning **"Not active until the first order is completely filled"** | | | | yes |
| Note on how it fills | the price can differ | it can fill at once, or wait and never fill | it may not fill in a fast fall | |

- **SAF-5 Ask again.** Every real order needs the authenticator code or the password again. *Decided.* The proof is valid for that one preview only. A code works once. After 5 failures the session ends.
- **SAF-6 Limits.** A maximum value per order and a maximum total per 24 hours. *Decided.* **The user gave no amounts. Both start empty, and real orders are impossible until the user sets both.** The amounts in the mockups are samples. Setting or changing a limit needs a code. The server checks limits when the order is previewed and again just before sending.
  - **Value of a buy**: the most it can cost. That is the amount to spend, or the amount of coins times the limit price.
  - **Value of a sell**: the amount of coins times the **highest** of these prices: the current best buy offer, the limit price if it has one, and the stop price if it has one (assumption 20). The limit price alone is not enough. It is the least the user receives, so the sale can bring more.
  - The server works out the value again just before sending, with the prices of that moment. That value is reserved. If it no longer fits a limit, nothing is sent.
- **SAF-7 How the 24-hour total counts.** Buys and sells both count, in USD. The full value is reserved before sending. The window is any 24 hours, not a calendar day (assumption).
  - **An order that is Sending, Open, Waiting for its stop price, Partly filled, Canceling, Result unknown or Not followed counts with its full value, however old it is.** It never drops out because of its age.
  - When the order ends, its filled part counts at its real value until 24 hours after the last fill. The rest is given back at once.
  - "Ends" means a final answer from the exchange: rejected, canceled here or on the exchange, expired, or refused at the stop price. "Not placed" also gives the value back.
  - An order closed by hand counts with its full value for 24 more hours after the statement, whatever the user stated.
  - A sell can still bring more than its reserved value, if the price rises after the last check. Then the real value counts, even if it passes the limit.
  - Attached exits do not count again. Orders placed outside this app do not count (assumption).
- **SAF-8 Send once.** One preview can create at most one order, even with double clicks, two tabs, retries or a server restart. The app never sends an order request a second time by itself.
- **SAF-9 Unknown result.** If the exchange does not answer, the order is "Result unknown". It is not shown as failed. The app asks the exchange until it knows. Until then, new real orders for the same pair on that exchange are blocked, and its value stays counted.
  - **One exception: a replacement stop-loss** (SAF-13) is allowed while the unknown order is a **buy**. It is blocked while the unknown order is a **sell**, also when that sell is an earlier replacement (assumption 25).
  - Why: a sell with no result may already cover the same coins. A second one could sell coins twice. An unknown buy cannot do that, and waiting for it would leave coins without protection for longer.
  - While it is blocked, the alert stays. The page tells the user to look at the exchange and act there if the price is falling.
- **SAF-10 Record.** Every step is recorded before it takes effect: who confirmed, how, what was sent, each answer, each fill, each cancel. The app cannot change or delete entries. If recording fails, no order is sent.
- **SAF-11 Session end.** If the session ends before confirming, nothing is sent and the form is kept in that browser tab. The new session is in test mode, so the restored form is a test order until the user switches. If it ends after confirming, the server finishes the order, and the user sees the result after login.
- **SAF-12 No stop-loss alert.** After the first order fills completely, the app asks the exchange whether both exits exist. It asks again at each start, after each reconnect, and when the exchange reports a change.
  - If an exit is refused, missing, or not confirmed within 10 seconds, a red alert says **"No stop-loss is active"** or "We cannot confirm a stop-loss", with the amount of coins. This is what was bought, less a fee that was paid in the same coin, rounded down to the exchange's step. For an order closed by hand it starts from the stated amount.
  - The same alert appears when the rest of a partly filled order is canceled, when a stop-loss sells only a part, when an exit is canceled on the exchange, when a replacement stop is canceled, and while a replacement stop has no result.
  - **Order with exits closed by hand** (assumption 24). The user chooses one of four results: filled completely, filled in part and ended, ended with nothing filled, or not there. The first two also need the amount.
    - **The amount cannot be more than the order could have bought.** The server refuses a higher one. For a limit order, the most is the amount of the order. For a market buy, it is the amount to spend, divided by the lowest price on that exchange since the order was sent. If that price cannot be read, the price of the last check before sending is used. A sell cannot have sold more than its own amount. This rule holds for every order closed by hand, with or without exits.
    - *Filled completely*: the exits become "Not confirmed" and the alert "We cannot confirm a stop-loss" appears. The statement says nothing about the exits, and they may be missing.
    - *Filled in part*: the exits are "Never started" and the alert "No stop-loss is active" appears.
    - *Nothing filled* or *not there*: the exits are "Never started". There is no alert, because no coins were bought.
    - The statement alone never shows a stop-loss as active and never closes an alert. If a replacement stop is closed by hand and nothing of it was sold, the first alert comes back.
    - **If the exchange answers later, its answer replaces the statement for the exits too.** Order completely filled: the exits are checked as after any fill, also if they were "Never started", and the alert appears if one is missing. Order still open: the exits are "Waiting" again. Order ended before it was complete: the exits are "Never started". The amount in an alert is then the exchange's amount. If nothing was bought, there is no alert.
  - If the user removes both exits on purpose (TR-9), only the order page says that no stop-loss is active.
  - For real orders, the alert stays on the order page, Trades and Portfolios, in test and real mode. It goes away when the coins are protected or sold, or when the user accepts it ("Keep without stop-loss"). For test orders it is on the order page only.
  - **What the user can do from the alert:**

    | Alert | Place a stop-limit sell (SAF-13) | Ask the exchange now | Keep without stop-loss |
    | --- | --- | --- | --- |
    | "No stop-loss is active": an exit was refused, is missing or was canceled on the exchange, the rest of the order was canceled, a stop-loss sold only a part, a replacement was canceled, or the order was closed by hand as filled in part | yes | no | yes |
    | "We cannot confirm a stop-loss": no answer about the exits, or the order was closed by hand as filled completely | no, until the exchange answers | yes | yes |
    | "We cannot confirm a stop-loss": a replacement has no result | no, blocked by SAF-9 | yes | yes |

  - "Keep without stop-loss" is how the user accepts an alert. It closes only the alert. It does not cancel or sell anything, does not unblock a pair, and the app keeps asking the exchange.
  - For a test order, the alert has the same actions except the stop-limit sell. SAF-13 is for real orders only.
- **SAF-13 Replace a missing stop-loss.** From an alert that offers it, the user can place a stop-limit sell for the unprotected coins. It needs its own preview and code. It does not count again toward the limits, if it sells no more than the unprotected amount (assumption). It is a stop-limit order, so it may not fill in a fast fall. The page says so. Before it is sent, the exchange must confirm that no exit for these coins is left. If the order was closed by hand, the unprotected amount comes from the stated amount, so it is never more than the order could have bought. SAF-9 says when an unknown order blocks it.

### Keys and secrets (S6) **critical**

- **KEY-1 Permissions.** The table below is binding. A real key is saved only after the app has checked it.

| Permission | Binance | OKX | Rule |
| --- | --- | --- | --- |
| Read | `enableReading` | `read_only` | Required |
| Spot trade | `enableSpotAndMarginTrading` | `trade` | Optional. Needed only for real orders. |
| Withdraw | `enableWithdrawals` | `withdraw` | **Refused.** The key is not saved. |
| Transfers | `enableInternalTransfer`, `permitsUniversalTransfer` | Part of `trade`, cannot be turned off | Binance: refused. OKX: shown as a warning. |
| Margin, futures, options | `enableMargin`, `enableFutures`, `enableVanillaOptions` | Part of `trade` | Binance: refused. OKX: the app never sends such orders. |
| Portfolio margin | `enablePortfolioMarginTrading` | Not a key permission | Binance: refused. |
| Trading by FIX, a second way to send orders | `enableFixApiTrade` | None | Binance: refused. The app does not use it. |
| Reading by FIX | `enableFixReadOnly` | None | Accepted with a warning. Not needed. |
| Borrowing in Spot mode | See margin | `enableSpotBorrow`, a setting of the account | A key with `trade` is refused while it is on. A read-only key is accepted with a warning. |
| Account mode in which spot orders can borrow | See margin | `acctLv`, a setting of the account: `1` Spot, `2` Futures, `3` Multi-currency margin, `4` Portfolio margin. `autoLoan` turns on automatic borrowing in modes 3 and 4. | A key with `trade` is accepted only for `1` or `2`. It is refused for `3`, `4` and any other value, **whatever `autoLoan` says**. A read-only key is accepted with a warning. |
| Fixed server address | `ipRestrict` | `ip` | Strongly advised. A warning is shown if missing. |
| **Anything the app does not know** | Any other field that is not `false` | Any other word in `perm` | **Refused.** The page names it. |

The names were read in Binance's own [client code][b-permr] and in the [OKX docs][o-docs]. `createTime` is a date, not a permission. If a field from this table is missing in the answer, the check has failed (KEY-2). These refusals are assumption 22.

**Why the account mode matters at OKX.** In Spot and Futures mode, OKX takes spot orders with `tdMode=cash`, which is not a margin mode. In the other two modes, it lists `cross`, a margin mode, for spot orders ([OKX docs][o-docs], "Place order"; the Nautilus guide has [the same table][o-td]). So the app sends **every** OKX order with `tdMode=cash`, also stop-limit orders and orders with exits, and never `cross` or `isolated`. `autoLoan` is read and recorded. It does not decide alone, because OKX lets the user change it only in modes 3 and 4, and there the key is refused anyway.

- **KEY-2** If the permission check fails or does not answer, a real key is not saved.
- **KEY-3 Protection.** Secrets are encrypted before they reach Postgres. The master key is kept outside the database and its backups.
- **KEY-4 Never shown, never logged.** After saving, only the last 4 characters of the API key, and the first and last 3 digits of the account number, are shown. Secrets, passphrases, passwords, codes and recovery codes never appear in a page, API answer, log, error or the activity record.
- **KEY-5 Replace.** The new key must pass all checks first, and must belong to the same exchange account (KEY-9). Then the old one is erased. If any check fails, the old key stays as it was. Needs a code.
- **KEY-6 Remove.** Erases the stored keys. Needs a code. Order history and activity stay. The user is told to delete the key at the exchange too.
  - If orders are still open, the page names the open real orders and the open test orders separately. It warns that removing does not cancel them, and that they cannot be canceled here afterwards.
  - Such an order becomes "Not followed". Its value stays counted until the same account is connected again and answers, or until the user closes the order by hand with a code.
  - **If a stop-loss or take-profit is active, or already selling, the source can still be removed, after a warning** (assumption 23). The page names the coins. It says that the exits stay on the exchange and can still sell, and that this app can no longer check or cancel them. The app does not cancel them, because that would take away the protection.
  - These exits become "Not followed". The order page says so. If the first order was filled, but its stop-loss was not confirmed as active before the removal, the alert of SAF-12 stays or appears. An exit that is Triggered had been confirmed as active, so it raises no alert.
  - When the same account is connected again, the app checks the exits as after a fill (SAF-12).
  - **The demo key can be removed alone.** The real key, the portfolio, real orders, their exits and the limits do not change. Open test orders and their exits become "Not followed". After that, a key of any demo account can be added.
- **KEY-7 No wallet private key.** The app **never** asks for, accepts or stores a wallet private key or seed phrase. Wallets use the public address only. Text that looks like a private key or seed phrase is rejected in the browser and is not sent.
- **KEY-8** Demo keys and real keys are stored and used separately. A demo key can never be used for a real order, or the other way round.
- **KEY-9 Bound to one account.** Both exchanges return an account number (`uid`). The app stores it with the source and with every order. A replacement key from another account is refused. An account can be connected only once, so money is never counted twice. The same rules hold for demo keys and their demo account.
  - To change to another demo account, the user removes only the demo key and adds the new one (KEY-6). The app never advises removing the whole source for this.
  - **If a demo account gives no stable number** (assumption 26), demo keys are still accepted, and the page shows "Demo account number: not available". The app then cannot tell if a new demo key is for the same account. So, unlike in KEY-10, replacing a demo key ends the following of its test orders: the page warns, and all open or unknown test orders become "Not followed". None of them becomes "Not placed" by itself.
  - This fallback is for demo keys only. A real key without an account number is not saved.
- **KEY-10 Replace or remove while an order has no result.** An order must never be called "Not placed" because the app looked in the wrong account.
  - *Replace while Sending*: the change waits until the exchange answers, at most 10 seconds.
  - *Replace while Result unknown*: allowed, with a key of the same account. The order stays unknown, its value stays counted and the pair stays blocked. The three checks start again with the new key.
  - *Remove while Sending or Result unknown*: blocked. The user waits for the result, or closes the order by hand after 15 minutes. If the key may be stolen, the page says to delete it at the exchange at once.
  - The same applies to demo keys and test orders, also when only the demo key is removed. Replacing or removing a demo key never touches a real order. If demo accounts give no stable number, KEY-9 says what happens to test orders.

### Sources, design and delivery (S2, S3, S4, S7, S8, S10)

- **SRC-1** Wallets on Ethereum, Arbitrum, Base, BNB Smart Chain and Solana. *Decided.*
- **SRC-2** The needs are checked against Nautilus 0.71.0. Each "covered" or "gap" cell has a reference. Each "not needed" cell gives the reason.
- **UX-1** Every user action has a mockup. Every drawn button leads to a page with the same order, mode and pair. Every main screen has empty, loading, error and success states.
- **UX-2** All pages work at desktop width and at 375 px, by keyboard, with readable contrast (WCAG 2.2 AA).
- **UX-3** The look is new. It uses no warm parchment, terracotta or serif display type.
- **DOC-1** The pull request adds documents, mockups and design files only.

## Design

### Shape of the system

`main` of `crypto-pocket-butler` holds only `README.md` and `.gitignore`. There is no code to fit into. The names below are **proposed** for the later build intents. The rules in Requirements are binding; the names are not.

One Rust server and one Postgres database. One React and TypeScript web app. One user, so no split into many services.

| Module (proposed) | Job |
| --- | --- |
| `web` | React and TypeScript pages. Holds no secrets and makes no safety decisions. |
| `auth` | Setup, login, throttling, sessions, codes, recovery |
| `vault` | Encrypts, decrypts and erases secrets |
| `sources` | Connect, check, replace, remove, freshness |
| `portfolio` | Balances, totals, display currency |
| `pricing` | Coin prices, USDT to USD, USD to VND |
| `orders` | Preview, limits, sending once, order states, reconciliation |
| `activity` | Append-only record |
| `gateway_real`, `gateway_demo` | Two separate Nautilus nodes. Each gets only its own keys and exchange environment. |
| `evm_reader` | Reads balances with `nautilus-blockchain` address-only readers |
| `solana_reader` | Own code. Reads Solana JSON-RPC. |

Two gateways are used so that a wrong setting cannot send a test order to a real account.

### Sources checked against Nautilus 0.71.0 (S7)

Read, not run. Crates come from crates.io. Links point to commit `4d66d0e`, which is the commit recorded in the crates. The 14 source files linked below are byte-identical to the published crates.

| Need | Binance spot | OKX spot | EVM wallets | Solana wallets |
| --- | --- | --- | --- | --- |
| Balances | **covered** [execution.rs L565][b-acc] | **covered** [client.rs L3223][o-acc] | **covered**, address only: [`get_balance`][e-nat], [`balance_of`][e-erc] | **gap**: own code. No Solana in the [`Blockchain` list][m-chain]. Use [`getBalance`][s-bal] and [`getTokenAccountsByOwner`][s-tok]. |
| Trade history | **covered**, one pair at a time [execution.rs L1998][b-fill] | **covered**, 7 days at most per sync [okx.md][o-rec] | **not needed**: balances only | **not needed**: balances only |
| Place market and limit | **covered** [L2517][b-types] | **covered** [consts.rs L353][o-types] | **not needed**: view only | **not needed**: view only |
| Place stop-limit | **covered**, as `STOP_LOSS_LIMIT` [binance.md][b-ord] | **covered**, as an algo order [consts.rs L365][o-cond] | **not needed**: view only | **not needed**: view only |
| Attach stop-loss and take-profit | **gap**: the adapter accepts only two-order OCO lists [L5034][b-oco]. Needs a separate signed call to [`orderList/otoco`][b-otoco]. | **gap** in the execution client [okx.md][o-cont]. The crate's HTTP client can send it: [`attach_algo_ords`][o-att]. | **not needed**: view only | **not needed**: view only |
| Cancel | **covered** [L2399][b-can] | **covered** [L2758][o-can] | **not needed**: view only | **not needed**: view only |
| Demo or testnet | **covered**: `Demo` and `Testnet` [binance.md][b-env] | **covered**: `DEMO`, header `x-simulated-trading` [client.rs L1540][o-demo] | **not needed**: no orders | **not needed**: no orders |
| Check key permissions | **gap**: needs a signed call to `/sapi/v1/account/apiRestrictions` [Binance client][b-perm]. Not available on demo [urls.rs L96][b-sapi]. | **covered**: `get_account_configuration` [client.rs L2426][o-perm] | **not needed**: no key | **not needed**: no key |
| Read the account number (`uid`) | **gap**: Binance [returns it][b-uid], but Nautilus skips it [parse.rs L1007][b-skip]. Needs own code. | **gap**: OKX returns it from the same call as the permissions ([OKX docs][o-docs]), but the Nautilus model has no such field [models.rs L547][o-uid]. Needs own code. The same is true for `enableSpotBorrow`. `acctLv` and `autoLoan` are in that model, but the adapter [does not check the account mode][o-mode]. | **not needed**: the address is the account | **not needed**: the address is the account |

**What was found on the Plan notes**

- *Address-only readers*: confirmed. The `rpc` and `contracts` modules need no private key. Only the trading client reads one ([execution/client.rs L6306][e-key]). This app must not use that client. Its own guide also calls it not production-ready.
- *Ed25519 only on Binance*: the README says so. The integration guide and `common/credential.rs` still accept HMAC, marked as deprecated. **This spec allows Ed25519 only.**
- *Binance Margin*: confirmed as not implemented ([product table][b-prod]). It is not needed.

**Limits to plan for**

- Binance history is read per pair. The app reads pairs of coins the user holds or traded here. Trades in other pairs can be missing. The page says so.
- OKX history syncs at most 7 days back. The app stores fills itself from the day of connection.
- OKX keys belong to one region (global, Europe, or US and Australia). The user must choose it.
- Nautilus sends `cash` for OKX spot orders only while `use_spot_margin` is off and no order overrides `td_mode` ([execution.rs L1773][o-cash]). Build must keep it so, and set `cash` itself in the separate HTTP call for orders with exits.
- OKX keys with trade permission and no fixed address expire after 14 days without use ([OKX docs][o-docs]).

### Log in

- Passwords: at least 15 characters, stored with Argon2id. Recovery codes and known-browser cookies are stored as hashes. The authenticator secret is encrypted by `vault`.
- Codes follow RFC 6238. The server remembers the last used time step, so a code works once.
- Session cookie: random, `__Host-` prefix, `Secure`, `HttpOnly`, `SameSite=Strict`. Changing requests also check the `Origin` header.
- The known-browser cookie has the same flags as the session cookie. "Log out all others" and the server reset command also make the server forget the other known browsers.
- HTTPS only, with HSTS and a content security policy that allows only the app's own files. The database and gateways are not reachable from the internet.
- A code is changed or used under a database lock, so two requests cannot use the same code.

### Keys

- **Binance**: the server makes the Ed25519 key pair. The user copies the *public* half to Binance and pastes back the API key. The private half never leaves the server, so there is nothing secret to paste (assumption).
- **OKX**: the user pastes key, secret and passphrase once, over HTTPS.
- **At rest**: authenticated encryption (AES-256-GCM or XChaCha20-Poly1305) with a new nonce for each secret. The source id and the environment (real or demo) are bound to the ciphertext, so records cannot be swapped.
- **Master key**: a file or secret mounted on the server. Never in Postgres, Git, or the database backup. If it is lost, stored keys cannot be read, and the user connects again.
- **In use**: decrypted only in the gateway that needs it, and wiped from memory where the libraries allow. Nautilus hides both key types in debug output (`common/credential.rs` in both crates). The app still filters its own and Nautilus logs.
- **Demo keys**: Binance offers no permission check for demo. Demo keys are stored with the note "not checked". They cannot reach a real account.
- **Account number**: read at connect, before a key is replaced, and at each start. If it ever differs from the stored one, the app stops using that key and shows an error. Build must prove on Binance Demo and on OKX Demo that two keys of one demo account give the same number, also on another day, and that another demo account gives a different one. If this fails for an exchange, the fallback of KEY-9 is used there.
- **Permissions are checked again** at each start and once a day. If a key gained a refused or unknown permission, or borrowing was turned on at OKX, or the OKX account mode is no longer Spot or Futures, new real orders on it stop. The user is told what to change. Canceling still works.

### Prices and display currency

- Coins: spot price on the connected exchange, against USDT.
- USDT to USD: OKX and Kraken both publish a USDT/USD market. Both answered a public request on 2026-12-29.
- USD to VND: **open technical risk.** No exchange used here gives this rate. The candidate is the public Vietcombank rate file. It answered on 2026-12-29 with a transfer rate of 25,770. Its terms of use and stability were not checked. The rate and its time are always shown. If it cannot be read for 24 hours, a warning appears and the last rate is kept. USD and USDT do not depend on it.
- Limits are always kept and checked in USD, whatever currency is shown.
- When adding a token, the user confirms its price market. The app never matches by symbol alone, because fake tokens copy symbols.

### Placing a real order **critical**

1. The browser sends the form. `orders` checks mode, key permission, price age, exchange rules, balance and limits. It stores a preview with an order number and returns it.
2. The user reads the preview and enters a code or password.
3. `orders` checks everything again. In **one database transaction** it uses up the code and the preview, reserves the value in the 24-hour total, saves the order as "Sending", and writes the activity entry. A lock on the limits row stops two orders from both fitting under the limit.
4. Only then does the gateway send the request, once.
5. The answer moves the order to its next state.

**Why the app must prevent repeats itself.** Binance accepts a repeated client order ID once the earlier order is filled ([rest-api.md][b-id]). So the exchange does not protect against sending twice. The unique preview in the database does.

**Order number.** Letters and digits only, 24 characters at most. This fits OKX (32, no hyphens) and travels unchanged through the Binance adapter, which only adds its own prefix.

### Unknown results **critical**

- An order becomes "Result unknown" when no clear answer came within 10 seconds, or when the server restarts while it is "Sending".
- The app asks the exchange by order number: quickly at first, then every minute. Nautilus also keeps such orders open by default ([`RetainUnresolved`][l-sub]). It must stay on that setting. That policy does not survive a crash, so the app's own database is the source of truth.
- **Found**: the order takes the state the exchange reports.
- **Not placed** is allowed only if all of these are true: the request carried an expiry time, that time has passed, and three checks in a row say "no such order". All three checks must use a key of the account that the order was sent to.

| Request | Carries an expiry time? | Can become "Not placed" by itself? |
| --- | --- | --- |
| Binance, all kinds | Yes, `recvWindow` | Yes |
| OKX market and limit, without exits | Only if Build sets `order_request_ttl_ms`. Nautilus leaves it off, and sends `expTime` only on the WebSocket path ([config.rs L346][o-ttl], [websocket/client.rs L2730][o-exp]). **Build must set it.** | Yes, once it is set |
| OKX market and limit, with exits | **No.** The Nautilus HTTP call does not send `expTime` ([client.rs L6698][o-place]). OKX accepts it for this endpoint, so own code could add it. | No, until own code sends it and a demo test proves it. See the [mockup](mockups/order.html#okx-unknown). |
| OKX stop-limit | **No.** It goes to the algo order endpoint ([execution.rs L444][o-route]), which is not in OKX's list for `expTime` ([OKX docs][o-docs]). | No |

- An order that cannot become "Not placed" stays unknown until the exchange shows it or the user closes it by hand.
- After 15 minutes, the user can check on the exchange and record what they saw, with a code. The four choices, and the highest amount that can be typed, are in SAF-12. That unblocks the pair. The value counts for 24 more hours. If the order is still open there, the user must cancel it on the exchange first. The app keeps asking. A later answer from the exchange replaces the statement, and an order found open counts again in full.

### Attached stop-loss and take-profit **critical**

- Both exchanges hold the exits. The app does not imitate them, because they would fail while the app is off.
- **Exits sell at market** (TR-7). The app reads the allowed order types of each pair. If a pair does not allow both market exits, exits are not offered there.
- **Amount**: a buy may pay its fee in the coin that was bought. Each exit then sells the amount after the fee, rounded down to the exchange's step.
- **Check after the fill** (SAF-12): when a Binance order fills at once, the first answer can still call the exits pending ([rest-api.md][b-oto]). So the app always asks again. On OKX the app reads the exit orders and their error reason (`failCode`).
- While the first order is partly filled, the page says "Your stop-loss is not active yet" and offers to cancel the rest.
- **After canceling the rest**, the bought part has no stop-loss. The app shows the alert and offers a replacement (SAF-13). It first asks the exchange that no exit is left. Two stops for the same coins would be wrong. If the exchange does not answer, the replacement is not sent and the alert stays.

**Proof on the demo accounts, before any build uses it.** The Binance call bypasses the Nautilus order path, and so does the OKX HTTP call. For each exchange, prove that:

1. an order with exits is placed, seen, filled and canceled correctly beside Nautilus;
2. both exits exist after the fill, sell at market, and one cancels the other;
3. canceling both exits leaves the coins and no hidden order;
4. a parent that is **partly filled and then canceled** leaves no exit, or leaves one that the app can see. OKX says only what happens when the parent is canceled "before any fill" ([OKX docs][o-docs]). For a partial fill it is unclear;
5. a refused exit is reported in a way the app can read.

If a proof fails, that exchange ships without attached exits, and the requester decides what to do. It must not be replaced quietly by an imitation. If only point 4 fails on OKX, the page must not advise a separate stop there until the leftover exit is found and canceled.

### Order states and the 24-hour total **critical**

| State shown | How it is reached | Effect on the 24-hour total | Mockup |
| --- | --- | --- | --- |
| Sending | Confirmed and saved | Full value counts | [sending](mockups/order.html#sending) |
| Open | Accepted by the exchange | Full value counts, however old | [open](mockups/order.html#real-open) |
| Waiting for stop price | A stop-limit order was accepted | Full value counts, however old | [waiting](mockups/order.html#real-stop-waiting) |
| Partly filled | Some of it filled, also directly after Sending | Full value counts | [partly filled at once](mockups/order.html#sent-partial) |
| Filled | All of it filled | Real value counts until 24 hours after the last fill | [filled](mockups/order.html#filled), [older than 24 hours](mockups/order.html#filled-sell) |
| Canceling | The user asked to cancel | Full value counts | [canceling](mockups/order.html#canceling) |
| Canceled, or Canceled, partly filled | The exchange confirmed the user's cancel | Unfilled part is given back | [canceled](mockups/order.html#canceled), [partly filled](mockups/order.html#canceled-part) |
| Canceled on Binance (or OKX) | The exchange reports a cancel that this app did not send | Unfilled part is given back | [canceled there](mockups/order.html#canceled-outside) |
| Expired, or Expired, partly filled | The exchange ended it: Binance `EXPIRED` or `EXPIRED_IN_MATCH` ([enums.md][b-enum]). OKX reports such an end as `canceled` with its own reason code. | Unfilled part is given back | [expired](mockups/order.html#expired) |
| Refused at its stop price | The stop price was reached and the exchange refused the sale. Binance reports `EXPIRED` with the reason `REJECTED` ([enums.md][b-enum]). OKX reports the algo order as `order_failed`. | Everything is given back | [refused](mockups/order.html#trigger-refused) |
| Rejected | Refused when it was sent | Everything is given back | [rejected](mockups/order.html#rejected) |
| Result unknown | No clear answer in 10 seconds, or a restart | Full value counts, however old | [unknown](mockups/order.html#unknown), [OKX order that never closes by itself](mockups/order.html#okx-unknown) |
| Not placed | All conditions under "Unknown results" are true | Everything is given back | [not placed](mockups/order.html#unknown-absent) |
| Closed by hand | The user's statement, with a code. With exits, SAF-12 decides about the alert. | Full value counts for 24 more hours | [closed](mockups/order.html#closed-by-hand), [filled, exits not confirmed](mockups/order.html#okx-closed-filled) |
| Not followed | Its source was removed while it was open. For a test order also: only the demo key was removed while it was open, or a demo key without an account number was replaced while it was open or Result unknown (KEY-9). | Full value counts, however old | [not followed](mockups/order.html#not-followed) |

### Activity record

Each entry has time, session, mode, exchange, order number, event, and details without secrets. The app's database user may add and read entries but not change or delete them. Entries are kept without a time limit (assumption).

### The new look

- **Idea**: the state of your money is a pattern. Striped means demo. Solid yellow means real. The band and the labels repeat it on every page.
- **Type**: Archivo, one sans family, wide for headings and large totals. Lined-up digits.
- **Color**: cool near-white, ink, deep blue for the main action. Green, red and brown only for meaning.
- **Layout**: hairlines and tables, few boxes, small corners. Bottom navigation on phones.
- **Preview as a sentence**: "Buy BTC on Binance for 250.00 USDT at the market price."
- **Different from Parchment Ledger**, which used a parchment background (`#f5f4ed`), terracotta (`#c96442`) and serif headings.

### Files in the pull request

All in `crypto-pocket-butler`.

| Path | Change |
| --- | --- |
| `docs/product/first-version/spec.md` | New. Copy of this file. Its links to `intent.md` and the hub's zip are replaced by plain text, because those files stay in the hub. |
| `docs/product/first-version/mockups/*.html` | New. The 12 mockup files, unchanged. |
| `docs/product/first-version/open-design/project.json` | New. Record of the Open Design project. |
| `README.md` | Add one line that links to the spec. |

The zip export stays in the hub, because it repeats the mockups. `.gitignore` on `main` hides none of these paths. The local clone in the hub is behind, so Build must fetch and branch from `origin/main`.

### User action to mockup (S2)

| User action | Requirement | Mockup |
| --- | --- | --- |
| Set up the account once | LOG-2 | [setup](mockups/setup.html#start), [token expired](mockups/setup.html#bad-token), [recovery codes](mockups/setup.html#recovery-codes) |
| Log in with password and code | LOG-1 | [password](mockups/login.html#password), [code](mockups/login.html#code) |
| Correct a wrong password | LOG-1, LOG-3 | [wrong password](mockups/login.html#wrong-password), [too many attempts](mockups/login.html#throttled) |
| Correct a wrong or expired code | LOG-1, LOG-3 | [wrong](mockups/login.html#wrong-code), [expired](mockups/login.html#expired-code) |
| Log in without the authenticator, and set up a new one | LOG-6 | [recovery](mockups/login.html#recovery), [new one needed](mockups/login.html#recovered), [add it](mockups/login.html#new-authenticator), [wrong code](mockups/login.html#new-authenticator-wrong), [works](mockups/login.html#new-authenticator-ok) |
| Log out | LOG-4 | [logged out](mockups/login.html#logged-out) |
| Change the password | LOG-7 | [change](mockups/settings.html#password) |
| Replace authenticator or recovery codes | LOG-6, LOG-7 | [manage](mockups/settings.html#authenticator), [new device](mockups/settings.html#authenticator-new), [new codes](mockups/settings.html#recovery-new) |
| See and end sessions | LOG-4 | [sessions](mockups/settings.html#sessions) |
| See the total and all portfolios | PF-1, PF-4 | [total](mockups/portfolios.html#total), [no source](mockups/portfolios.html#empty) |
| Change the display currency | PF-2 | [USDT](mockups/portfolios.html#usdt), [VND](mockups/portfolios.html#vnd), [old rate](mockups/portfolios.html#old-rate) |
| Refresh | PF-3 | [loading](mockups/portfolios.html#loading) |
| Open one portfolio | PF-1, PF-6 | [exchange](mockups/portfolio.html#binance), [wallet](mockups/portfolio.html#wallet), [Solana](mockups/portfolio.html#solana) |
| See trades of one exchange | TR-4 | [trades](mockups/portfolio.html#trades) |
| Deal with a failing or old source | PF-4, PF-5 | [total](mockups/portfolios.html#stale), [portfolio](mockups/portfolio.html#failing), [sources](mockups/sources.html#failing) |
| Connect Binance | PF-8, KEY-1, KEY-3, KEY-9 | [step 1](mockups/connect.html#binance), [step 2](mockups/connect.html#binance-key), [already connected](mockups/connect.html#duplicate) |
| Connect OKX | PF-8, KEY-1 | [form](mockups/connect.html#okx), [not accepted](mockups/connect.html#bad-key) |
| Learn that a key is refused | KEY-1, KEY-2 | [Binance can withdraw](mockups/connect.html#refused-binance), [OKX can withdraw](mockups/connect.html#refused), [Binance can do too much, or something unknown](mockups/connect.html#refused-permission), [OKX account can borrow](mockups/connect.html#refused-borrow), [not checked](mockups/connect.html#no-check) |
| Add a demo key | SAF-1, KEY-8 | [Binance](mockups/connect.html#binance-demo), [OKX](mockups/connect.html#demo) |
| Add a wallet address | SRC-1, KEY-7 | [EVM](mockups/connect.html#wallet), [Solana](mockups/connect.html#wallet-solana), [private key typed](mockups/connect.html#wallet-secret) |
| Choose tokens and their price | PF-6 | [tokens](mockups/sources.html#tokens), [confirm](mockups/sources.html#token-found) |
| Rename a source | PF-8 | [manage](mockups/sources.html#manage), [saved](mockups/sources.html#renamed) |
| Replace a key | KEY-5, KEY-9 | [Binance](mockups/sources.html#replace), [OKX](mockups/sources.html#replace-okx), [new key](mockups/sources.html#replace-key), [done](mockups/sources.html#replaced) |
| Learn that a new key is refused | KEY-5, KEY-8, KEY-9 | [another account](mockups/sources.html#replace-other), [demo key for the real account](mockups/sources.html#replace-env), [can withdraw](mockups/sources.html#replace-refused) |
| Replace a demo key | KEY-8, KEY-9 | [Binance](mockups/sources.html#replace-demo), [OKX](mockups/sources.html#replace-demo-okx), [another demo account](mockups/sources.html#replace-other-demo) |
| Replace a key while an order has no result | KEY-10 | [being sent](mockups/sources.html#replace-wait), [result unknown](mockups/sources.html#replace-unknown) |
| Remove a source | KEY-6, KEY-10 | [confirm](mockups/sources.html#remove), [done](mockups/sources.html#removed), [blocked, result unknown](mockups/sources.html#remove-blocked) |
| Remove a source while a stop-loss is active | KEY-6 | [confirm](mockups/sources.html#remove-exits), [done](mockups/sources.html#removed-exits), [exits not followed](mockups/order.html#exits-not-followed) |
| Remove only the demo key | KEY-6, KEY-9 | [Binance](mockups/sources.html#remove-demo), [done](mockups/sources.html#removed-demo), [OKX](mockups/sources.html#remove-demo-okx), [done](mockups/sources.html#removed-demo-okx) |
| Deal with an order of a removed source | KEY-6 | [not followed](mockups/order.html#not-followed), [close by hand](mockups/order.html#manual-close-removed), [closed](mockups/order.html#closed-removed) |
| Set or change limits | SAF-6, SAF-7 | [empty](mockups/settings.html#limits-empty), [change](mockups/settings.html#limits-change), [error](mockups/settings.html#limits-error), [saved](mockups/settings.html#limits) |
| Switch to real mode | SAF-2, SAF-3 | [switch](mockups/settings.html#mode-real), [not possible yet](mockups/settings.html#mode-blocked), [on](mockups/settings.html#mode-on) |
| Return to test mode | SAF-1, SAF-3 | [test mode](mockups/settings.html#mode), [real orders still open](mockups/trades.html#real-in-test) |
| See open orders and history | TR-4 | [test](mockups/trades.html#open), [real](mockups/trades.html#real), [history](mockups/trades.html#history) |
| Fill in a market buy | TR-1, TR-3 | [test](mockups/order-new.html#form), [real](mockups/order-new.html#real-form) |
| Fill in, preview and place a market sell | TR-1, TR-3, SAF-4, SAF-6 | Test: [form](mockups/order-new.html#market-sell), [preview](mockups/order-new.html#preview-market-sell), [sending](mockups/order-new.html#test-sending-market-sell), [sold](mockups/order.html#test-sold). Real: [form](mockups/order-new.html#real-market-sell), [preview](mockups/order-new.html#real-preview-market-sell), [sending](mockups/order-new.html#sending-market-sell), [sold](mockups/order.html#sold) |
| Fill in a limit order | TR-1 | [test](mockups/order-new.html#limit), [real](mockups/order-new.html#real-limit) |
| Attach stop-loss and take-profit | TR-2, TR-7 | [Binance test](mockups/order-new.html#attached), [OKX test](mockups/order-new.html#okx-attached), [real](mockups/order-new.html#real-attached) |
| Follow the exits | TR-8 | [waiting](mockups/order.html#protect-wait), [checking](mockups/order.html#exits-checking), [active](mockups/order.html#protect-on), [triggered](mockups/order.html#exits-triggered), [stop-loss sold](mockups/order.html#exits-filled), [take-profit sold](mockups/order.html#profit-filled) |
| Cancel the exits | TR-9 | [confirm](mockups/order.html#cancel-exits), [canceled](mockups/order.html#exits-canceled), [OKX test](mockups/order.html#cancel-okx-exits) |
| Learn that no stop-loss is active | SAF-12 | [refused](mockups/order.html#exits-missing), [not confirmed](mockups/order.html#exits-unknown), [rest canceled](mockups/order.html#rest-canceled), [on Trades](mockups/trades.html#no-stop-loss), [on Portfolios](mockups/portfolios.html#no-stop-loss), [accepted](mockups/order.html#exits-accepted) |
| Replace a missing stop-loss | SAF-13 | [form](mockups/order-new.html#protect), [preview](mockups/order-new.html#protect-preview), [placed](mockups/order.html#protect-placed), [for a partly filled buy](mockups/order-new.html#protect-part), [replacement canceled](mockups/order.html#canceled-protect), [replacement has no result](mockups/order.html#protect-unknown), [blocked by an unknown sell](mockups/order-new.html#protect-locked) |
| Fill in a stop-limit order | TR-1 | [test](mockups/order-new.html#stop-limit), [real](mockups/order-new.html#real-stop-limit), [waiting](mockups/order.html#stop-waiting) |
| Correct an order that breaks a rule | TR-2, SAF-4, SAF-6 | [fields](mockups/order-new.html#errors), [exit prices](mockups/order-new.html#exits-order), [per order](mockups/order-new.html#over-order), [24 hours](mockups/order-new.html#over-day), [no limits](mockups/order-new.html#no-limits) |
| Preview and place a test order | SAF-1, SAF-4 | [market](mockups/order-new.html#preview), [limit](mockups/order-new.html#preview-limit), [limit with exits](mockups/order-new.html#preview-attached), [stop-limit](mockups/order-new.html#preview-stop-limit), [OKX market with exits](mockups/order-new.html#preview-okx-attached), [sending](mockups/order-new.html#test-sending), [placed](mockups/order.html#open) |
| Preview and place a real order | SAF-4, SAF-5 | [market](mockups/order-new.html#real-preview), [limit](mockups/order-new.html#real-preview-limit), [limit with exits](mockups/order-new.html#real-preview-attached), [stop-limit](mockups/order-new.html#real-preview-stop-limit), [password instead](mockups/order-new.html#real-password), [wrong code](mockups/order-new.html#wrong-code), [expired](mockups/order-new.html#expired), [sending](mockups/order-new.html#sending), [filled](mockups/order.html#filled) |
| Understand a rejected order | TR-10, SAF-7 | [rejected](mockups/order.html#rejected) |
| Understand an order that the exchange ended | TR-10, SAF-7 | [canceled there](mockups/order.html#canceled-outside), [expired, partly filled](mockups/order.html#expired), [refused at its stop price](mockups/order.html#trigger-refused) |
| Follow an order with unknown result | SAF-9 | [unknown](mockups/order.html#unknown), [was placed](mockups/order.html#unknown-found), [was not placed](mockups/order.html#unknown-absent), [pair blocked](mockups/order-new.html#pair-locked) |
| Close an unknown order by hand | SAF-7, SAF-9 | [after 15 minutes](mockups/order.html#unknown-long), [statement](mockups/order.html#manual-close), [closed](mockups/order.html#closed-by-hand) |
| Follow and close an OKX order that can never close by itself | SAF-9, SAF-12 | [unknown](mockups/order.html#okx-unknown), [after 15 minutes](mockups/order.html#okx-unknown-long), [statement](mockups/order.html#manual-close-okx), [filled, stop-loss not confirmed](mockups/order.html#okx-closed-filled), [filled in part, no stop-loss](mockups/order.html#okx-closed-part), [not there](mockups/order.html#okx-closed-none) |
| Follow a partly filled order | TR-5 | [test](mockups/order.html#partial), [real, filled at once in part](mockups/order.html#sent-partial) |
| Cancel a real order | TR-5, TR-6 | [confirm](mockups/order.html#cancel), [canceled](mockups/order.html#canceled), [partly filled](mockups/order.html#canceled-part), [too late](mockups/order.html#cancel-late), [failed](mockups/order.html#cancel-failed), [stop-limit](mockups/order.html#cancel-stop) |
| Cancel a test order | TR-5, TR-6 | [confirm](mockups/order.html#cancel-test), [canceled](mockups/order.html#canceled-test), [the rest](mockups/order.html#cancel-test-rest), [rest canceled](mockups/order.html#canceled-test-rest), [with exits](mockups/order.html#cancel-test-exits), [stop-limit](mockups/order.html#cancel-test-stop) |
| Continue after the session ended | SAF-11 | [before sending](mockups/login.html#session-order), [after sending](mockups/login.html#session-order-sent), [form restored](mockups/order-new.html#restored) |
| Read the activity record | SAF-10 | [activity](mockups/activity.html#list) |

### Assumptions

The designer proposed these. doitsu2014 accepted all of them on 2026-12-30 ("Yes: I accept all of them"). Number 11 was also asked as its own question.

1. The numbers for sessions, waits, preview time, price age and old data, as written above.
2. The 24-hour limit is a moving window. Limits are kept in USD.
3. Canceling needs a confirmation but no code.
4. The first currency shown is USD.
5. The server makes the Binance key pair.
6. One EVM address is one portfolio, even on several networks.
7. No profit and loss or history charts in the first version.
8. Orders stay open until canceled. No other duration can be chosen.
9. The interface is in English. There is one light theme.
10. Activity is kept without a time limit.
11. **Both exits sell at the market price, on both exchanges** (TR-7). This gives up the price in order to get the sale. doitsu2014 accepted it on 2026-12-30: "Yes: sell at market".
12. Accepting a "no stop-loss" alert, and canceling exits, need no code.
13. A replacement stop-loss does not count again toward the limits (SAF-13).
14. Orders placed outside this app do not count toward the limits.
15. An order closed by hand counts for 24 more hours.
16. A source cannot be removed while one of its orders is Sending or Result unknown (KEY-10).
17. An exchange account can be connected only once (KEY-9).
18. The setup token lasts 30 minutes. A browser stays known for 90 days.
19. Stop-loss and take-profit can be attached to buys only, not to sells.
20. **A sell counts at the highest of best buy offer, limit price and stop price** (SAF-6). This can count a little more than the sale brings. The unused part is given back when the order ends.
21. An exit price equal to the entry price or the current price is refused, not only one on the wrong side (TR-2).
22. Portfolio margin, trading by FIX and every permission that the app does not know are refused. A trade key is refused while borrowing is on at OKX, or while the OKX account is in a margin account mode (KEY-1). If an exchange adds a new permission, real orders can stop until the user turns it off or the app is updated.
23. A source can be removed while its exits are active. The app warns, and does not cancel them (KEY-6).
24. An order with exits that was closed by hand as filled raises the "no stop-loss" alert (SAF-12).
25. An unknown sell blocks a replacement stop-loss for that pair. An unknown buy does not (SAF-9).
26. If a demo account gives no stable number, replacing its key stops following its open test orders (KEY-9).
27. The demo key can be removed without the real key (KEY-6).

## Diagrams

### Who does what

```mermaid
flowchart LR
  owner(["Owner"])
  stranger(["Stranger on the internet"])
  subgraph app["Crypto Pocket Butler"]
    g1["Log in and log out"]
    g2["Follow portfolios"]
    g3["Place and cancel test orders"]
    g4["Place and cancel real orders"]
    g5["Manage sources, keys and limits"]
  end
  owner --> g1
  owner --> g2
  owner --> g3
  owner -->|"after switch, limits and code"| g4
  owner --> g5
  stranger -->|"slowed down and refused"| g1
```

### Modules

```mermaid
flowchart TB
  web["web: React and TypeScript"]
  subgraph server["Rust server"]
    auth["auth"]
    sources["sources"]
    portfolio["portfolio"]
    pricing["pricing"]
    orders["orders"]
    activity["activity"]
    vault["vault"]
    gateway_real["gateway_real"]
    gateway_demo["gateway_demo"]
    evm_reader["evm_reader"]
    solana_reader["solana_reader"]
  end
  db[("Postgres")]
  master["Master key, outside the database"]
  real["Binance and OKX, real"]
  demo["Binance Demo and OKX Demo"]
  evm["EVM RPC: Ethereum, Arbitrum, Base, BNB Smart Chain"]
  sol["Solana RPC"]
  rates["USD and VND rates"]
  web -->|"HTTPS"| auth
  web --> sources
  web --> portfolio
  web --> orders
  web --> activity
  sources --> vault
  auth --> vault
  vault --> master
  portfolio --> pricing
  pricing --> rates
  portfolio --> gateway_real
  portfolio --> evm_reader
  portfolio --> solana_reader
  orders -->|"real mode"| gateway_real
  orders -->|"test mode"| gateway_demo
  orders --> pricing
  orders --> activity
  gateway_real --> vault
  gateway_demo --> vault
  gateway_real --> real
  gateway_demo --> demo
  evm_reader --> evm
  solana_reader --> sol
  auth --> db
  vault --> db
  orders --> db
  activity --> db
  portfolio --> db
```

### Placing a real order

```mermaid
sequenceDiagram
  actor Owner
  participant web
  participant orders
  participant db as Postgres
  participant gateway_real
  participant exchange as Exchange
  Owner->>web: Fill in the order
  web->>orders: Ask for a preview
  orders->>orders: Check mode, key, price age, balance, limits
  orders->>db: Save preview and order number
  orders-->>web: Preview, valid for 30 seconds
  Owner->>web: Enter code and confirm
  web->>orders: Confirm this preview
  orders->>db: One transaction: use code and preview, reserve limit, save as Sending, record activity
  orders->>gateway_real: Send once
  gateway_real->>exchange: Order with order number
  alt Clear answer
    exchange-->>gateway_real: Accepted or rejected
    gateway_real-->>orders: Result
    orders->>db: Save state and activity
  else No clear answer
    orders->>db: Save as Result unknown
    loop Until known
      orders->>gateway_real: Ask by order number
      gateway_real->>exchange: Query, never resend
    end
  end
  opt Filled, and the order has exits
    orders->>gateway_real: Do both exits exist?
    gateway_real->>exchange: Query the exits
    alt Both exist
      orders->>db: Save exits as Active
    else Refused, missing or no answer in 10 seconds
      orders->>db: Save the alert, No stop-loss is active
    end
  end
  orders-->>web: Current state and alert
```

### Order states

```mermaid
stateDiagram-v2
  [*] --> Previewed
  Previewed --> PreviewExpired: 30 seconds passed
  Previewed --> Sending: confirmed and saved
  Sending --> Open: accepted
  Sending --> WaitingForStop: stop-limit accepted
  Sending --> PartlyFilled: partly filled at once
  Sending --> Filled: filled at once
  Sending --> Rejected: refused
  Sending --> Expired: ended by the exchange, also partly filled
  Sending --> Unknown: no clear answer or restart
  WaitingForStop --> Open: stop price reached
  WaitingForStop --> RefusedAtStop: exchange refuses the sale
  Open --> PartlyFilled
  Open --> Filled
  PartlyFilled --> Filled
  WaitingForStop --> Canceling: owner cancels
  Open --> Canceling: owner cancels
  PartlyFilled --> Canceling: owner cancels the rest
  Canceling --> Canceled: confirmed
  Canceling --> Filled: too late
  Canceling --> WaitingForStop: failed, still waiting
  Canceling --> Open: failed, still open
  Canceling --> PartlyFilled: failed, still open
  WaitingForStop --> EndedByExchange
  Open --> EndedByExchange
  PartlyFilled --> EndedByExchange
  Canceling --> EndedByExchange: ended there before the cancel arrived
  state EndedByExchange <<choice>>
  EndedByExchange --> CanceledOutside: canceled on the exchange
  EndedByExchange --> Expired: expired there
  PreviewExpired --> [*]
  Rejected --> [*]
  RefusedAtStop --> [*]
  Filled --> [*]
  Canceled --> [*]
  CanceledOutside --> [*]
  Expired --> [*]
```

`Canceled`, `CanceledOutside` and `Expired` keep the part that was filled before.

### Orders without a clear answer

```mermaid
stateDiagram-v2
  [*] --> Unknown: no clear answer or restart
  Unknown --> FoundState: exchange shows the order
  Unknown --> NotPlaced: expiry passed and three checks on the same account found nothing
  Unknown --> ClosedByHand: owner statement with code
  ClosedByHand --> FoundState: exchange answers later
  [*] --> NotFollowed: source or demo key removed while open, or demo key without number replaced
  Unknown --> NotFollowed: demo key without number replaced
  NotFollowed --> FoundState: same account connected again
  NotFollowed --> ClosedByHand: owner statement with code
  NotPlaced --> [*]
  FoundState --> [*]
```

`FoundState` is the state that the exchange reports. It can be any state of the diagram above. "Demo key without number" means a demo key whose account gives no stable account number (KEY-9). Without a number, the app cannot know that the same account is connected again, so such a test order is closed by hand. While an order is `Unknown`, its source and its demo key cannot be removed (KEY-10).

### Exit states

```mermaid
stateDiagram-v2
  [*] --> Waiting: first order placed
  Waiting --> NeverStarted: first order ended before it was complete
  Waiting --> Checking: first order completely filled
  Checking --> Active: exchange lists it
  Checking --> Refused: exchange refused it or it is missing
  Checking --> NotConfirmed: no answer in 10 seconds
  NotConfirmed --> Active: found
  NotConfirmed --> Refused: refused or missing
  Waiting --> NotConfirmed: owner closed the order by hand as completely filled
  NeverStarted --> Checking: exchange later reports the order completely filled
  NeverStarted --> Waiting: exchange later reports the order open
  NotConfirmed --> Waiting: exchange later reports the order open
  NotConfirmed --> NeverStarted: exchange later reports the order ended before it was complete
  Active --> Triggered: price reached
  Triggered --> Filled: sold at market
  Triggered --> Refused: sale refused
  Active --> Canceled: owner cancels, or the other exit started
  Active --> CanceledOutside: canceled on the exchange
  Waiting --> NotFollowed: following ends
  Checking --> NotFollowed: following ends
  Active --> NotFollowed: following ends
  Triggered --> NotFollowed: following ends
  NotConfirmed --> NotFollowed: following ends
  NotFollowed --> Checking: same account connected again, first order filled
  NotFollowed --> Waiting: same account connected again, first order still open
  NotFollowed --> NotConfirmed: owner closed the order by hand as completely filled
  NotFollowed --> NeverStarted: owner closed the order by hand with another result
  NeverStarted --> [*]
  Refused --> [*]
  Filled --> [*]
  Canceled --> [*]
  CanceledOutside --> [*]
```

`NotConfirmed`, `Refused` and `CanceledOutside` raise the alert of SAF-12. `NeverStarted` raises it if part of the first order was filled. `NotFollowed` raises it, or keeps it, if the first order was filled and the stop-loss had not been confirmed before, so if it was `Checking` or `NotConfirmed`. An exit that was `Active` or `Triggered` had been confirmed. It raises no alert, and the order page says that it is not followed any more (KEY-6).

"Following ends" means one of the three cases in the row "Not followed" of the state table. `NeverStarted` is final only when the exchange itself has reported how the first order ended. After a statement by the owner, a later answer from the exchange can still lead to `Checking` or `Waiting`.

### Connecting or replacing an exchange key

```mermaid
flowchart TB
  start["Owner enters a key"] --> env{"Real or demo?"}
  env -->|"demo"| demo_ok["Test it on the demo account"]
  demo_ok --> demo_acc{"Same demo account, or a new one?"}
  demo_acc -->|"another account, or already connected"| refuse
  demo_acc -->|"yes"| demo_save["Encrypt and save as demo"]
  demo_acc -->|"demo gives no number"| demo_save
  env -->|"real"| ask["Ask the exchange for its permissions"]
  ask -->|"no answer"| refuse["Do not save"]
  ask --> acc{"Same account, or a new one?"}
  acc -->|"another account, or already connected"| refuse
  acc -->|"yes"| wd{"Is a refused or unknown permission on?"}
  wd -->|"yes"| refuse
  wd -->|"no"| rd{"Can it read?"}
  rd -->|"no"| refuse
  rd -->|"yes"| save["Encrypt and save. Show last 4 characters."]
```

## Acceptance criteria

### A. For this intent, checked before the pull request is merged

Run in the root of `crypto-pocket-butler`, on the pull request branch, with `P=docs/product/first-version`.

- **A1 (DOC-1)** `git diff --name-only origin/main...HEAD | grep -vE '^(README\.md|docs/product/first-version/(spec\.md|mockups/[a-z-]+\.html|open-design/project\.json))$'` prints nothing.
- **A2 (UX-1)** `ls $P/mockups/*.html | wc -l` prints `12`. `find $P/mockups -size +2M` and `find $P/mockups -mindepth 1 -type d` print nothing.
- **A3 (UX-1)** Given the table "User action to mockup", when each link is opened, then the page exists and the named state is shown. No row is empty. Given any drawn button that leads to an order page, then that page shows the same order, mode and pair.
- **A4 (UX-1)** Given Chrome with the network off, when all 304 states and the start page are opened, then each one renders, with no network request and no script error.
- **A5 (UX-2)** Given the same pages at 1280 px and 375 px, then no page scrolls sideways, text contrast is at least 4.5:1 (3:1 from 24 px), and every form field has a label.
- **A6 (UX-1)** `portfolios`, `portfolio`, `trades`, `sources`, `settings` and `activity` each have an empty, a loading, an error and a success state. Login, setup, connect and order pages have loading, error and success states; their first form is the empty state.
- **A11 (SAF-7)** Given the mockups with limits, when the open and unknown orders and the orders filled in the last 24 hours are added up, then the sum equals "Used now", and it is not above the sample limit. Given a real sell, then "Value for your limits" follows the rule for sells in SAF-6, and "After this order" adds exactly that value.
- **A7 (SRC-2)** Every cell of the Nautilus table says "covered", "gap" or "not needed". Each "not needed" cell gives a reason. Each "covered" or "gap" cell in an exchange or EVM column has a link that opens.
- **A8 (UX-3)** Given the mockups, when doitsu2014 looks at them, then their own recorded answer says that the design is new and not a rework of Parchment Ledger. *Evidence:* `answers.md`, design, 2026-12-30, q1: "Yes: it is new, and I approve the screens".
- **A9 (SAF, KEY)** doitsu2014 has recorded a security review of the order safety and key rules. *Evidence:* `answers.md`, design, 2026-12-30, q3: "Yes: I read them and approve them".
- **A10 (DOC-1)** `spec.md` renders on GitHub with all 7 diagrams.

### B. For the later build intents

Tests use fake exchanges unless the text says Demo. Each criterion must be tested by running it, not by reading code.

**Log in and log out**

- **B-LOG-1** Given the right password, when a right code follows, then the user is logged in. With only one of them, no page or API returns account data.
- **B-LOG-2** Given setup is finished, when anyone opens setup, even with the old token, then it is refused. Given no token, or a token older than 30 minutes, setup cannot start.
- **B-LOG-3** Each case starts fresh:
  - Given 5 failures from one address in a browser that is not known, when a sixth attempt with the right password arrives within the wait, then it is refused and the wait is shown.
  - Given 20 failures from many addresses, when the owner logs in from a known browser, then it works at once. From a new browser, only one attempt per 10 seconds is accepted in total.
  - Given a forged proxy header on a direct connection, then failures count for the real address. Given the configured proxy, then they count for the address that this proxy reports.
  - Given only the known-browser cookie, then no page or API returns account data.
- **B-LOG-4** Given 30 minutes with only automatic updates, then the next request is refused. Given a session older than 12 hours, it is refused. Given log out, when the old cookie is sent again, it is refused.
- **B-LOG-5** Given real mode, when the user logs out and in, then the mode is test.
- **B-LOG-6** Given a recovery code, when it is used, then login works once, the same code fails the second time, and real mode stays blocked until a new authenticator is confirmed on its own page. First setup stays closed. Given the server reset command, all sessions end.
- **B-LOG-7** Given two sessions, when the password is changed in one, then the other is refused.

**Portfolios**

- **B-PF-1** Given Binance, OKX and two wallets, then four portfolios are shown and the total equals their sum.
- **B-PF-2** Given USDT at 0.9994 USD and 1 USD at 25,770 VND, when the currency changes, then a 1,000 USDT balance shows 999.40 USD, 1,000.00 USDT and 25,754,538 VND.
- **B-PF-3** Given the app is open, when an exchange reports a new balance, then it appears without a reload. Wallets are read again within 75 seconds. Refresh reads all sources.
- **B-PF-4** Given an exchange silent for 61 seconds or a wallet for 181 seconds, then it is marked old with the time of the last good data.
- **B-PF-5** Given OKX fails, then Binance and wallets still update, and the total shows a warning that names OKX.
- **B-PF-6** Given an unknown token sent to the wallet, then it is not shown. Given a chosen token without a price, then "No price" is shown and the total excludes it. Given a fake token with the symbol USDC, no price is set unless the user picks one.
- **B-PF-7** Given a demo account with 10,000 USDT, then no portfolio or total changes.
- **B-PF-8** Given a source, when it is renamed or removed, then the portfolio list shows the change.
- **B-SRC-1** Given a public test address on each of the five networks, then the shown main coin balance equals the balance from a block explorer at the same time.

**Trades**

- **B-TR-1** On Binance Demo and OKX Demo, a market, a limit and a stop-limit order can each be placed, for buy and sell. The API refuses margin, futures and any other type.
- **B-TR-2** On both demo accounts, given a limit order with exits, when it fills completely, then the exchange lists both exits, also with this app stopped. When it is partly filled, then the page says they are not active. Binance market orders, all stop-limit orders and all sells do not offer exits, and the API refuses them.
  - Given a limit buy at 85,000 and a current price of 88,453, when the stop-loss is 86,000 or 85,000, or the take-profit is 87,000 or 88,453, then no preview is made and the wrong field is named. A stop-loss of 84,999.99 with a take-profit of 88,453.01 is accepted.
  - Given a limit buy at 88,500 and a current price of 88,453, then a stop-loss of 88,460 and a take-profit of 88,480 are refused.
  - Given an OKX market buy, then both prices are compared with the current price. Given a price that passes the stop-loss after the preview, then confirming is refused and nothing is sent. The API applies the same rules.
- **B-TR-3** Given a market buy of 250 USDT, then the request holds the quote amount and the filled cost is not above 250 USDT. Given a market sell of 0.0028 BTC, then the request holds that amount of coins, and the preview says "about" for the money received.
- **B-TR-4** Given an order placed on the exchange website, then it appears here, marked as placed outside this app.
- **B-TR-5** Given an open order, when cancel is clicked, then nothing is sent until it is confirmed.
- **B-TR-6** Given a cancel, when the exchange answers "canceled", "already filled", "partly filled and canceled" or nothing, then the page shows the matching one of the four ends.
- **B-TR-7** On both demo accounts, given an exit whose price is reached, then the exchange sells at market and the other exit is canceled. The sent request holds `STOP_LOSS` and `TAKE_PROFIT` on Binance, and `-1` for both order prices on OKX.
- **B-TR-8** Given a fake exchange that reports each exit state in turn, then the order page shows that state for each exit, and "Filled" of the first order hides none of them.
- **B-TR-9** Given active exits, when "Cancel both exits" is clicked, then the confirmation names the coins and says they stay unprotected. After it is confirmed, both exits are gone on the exchange and no coin is sold. Given an exit that started first, then the page says that the coins were sold.
- **B-TR-10** Given an open order, when the exchange reports a cancel that this app did not send, then "Canceled on Binance" (or OKX) is shown. Given a market order that ends as `EXPIRED` after a partial fill, then "Expired, partly filled" is shown with the bought amount and the unspent rest. Given a stop-limit order that is refused when triggered, then "Refused at its stop price" is shown. Given an order that is partly filled in the first answer, then it goes from "Sending" to "Partly filled". Given an order that is Canceling, when the exchange reports that it expired or was already canceled there, then "Expired" or "Canceled on Binance" (or OKX) is shown, and the part that was filled stays.

**Order safety, critical**

- **B-SAF-1** Given test mode, when any order is placed, then only demo hosts are contacted. A request that asks for real mode while the session is in test mode is refused by the server.
- **B-SAF-2** Given a missing limit, trade key, typed word or code, then real mode is refused each time.
- **B-SAF-3** Given each page after login, at 1280 px and 375 px, then the words for the mode are visible, also after scrolling.
- **B-SAF-4** For market, limit and stop-limit orders, for buy and sell, and for each allowed kind with exits, given a preview, then it shows every item that the SAF-4 table lists for that kind:
  - the limit price for limit and stop-limit orders, and the stop price for stop-limit orders;
  - the stop-loss price, the take-profit price, "then sells at market" and "Not active until the first order is completely filled" for orders with exits;
  - and each price equals the price in the request that is sent.
  - After 31 seconds, confirming it is refused. With a price older than 10 seconds, no preview is made.
- **B-SAF-5** Given a real order without a code, with a wrong code, with a used code, or with a proof from another preview, then nothing is sent. After 5 failures the session ends.
- **B-SAF-6** Given no limits, then the API refuses real orders. Given a limit L, an order of L is accepted and L plus 0.01 USD is refused, also when the browser checks are skipped. For sells, with a best buy offer of 100 USD and a limit of 500 USD per order:
  - a limit sell of 6 coins at 50 USD counts as 600 USD and is refused; at a limit price of 120 USD, 4 coins count as 480 USD and are accepted, and 5 coins count as 600 USD and are refused;
  - a stop-limit sell of 5 coins with stop price 90 and limit price 80 counts as 500 USD and is accepted. With a best buy offer of 100, a stop price of 99 and 6 coins, it counts as 600 USD and is refused;
  - if the best buy offer falls to 85 before sending, the sell with stop price 90 and limit price 80 counts at 90;
  - a market sell of 5 coins counts as 500 USD;
  - if the best buy offer rises to 101 after the preview of 5 coins, then confirming is refused and nothing is sent.
- **B-SAF-7** Each case starts fresh:
  - Given two orders at the same moment that each fit but together do not, then exactly one is sent.
  - Given a limit of 800 USD and an **open order of 420 USD that is 25 hours old**, when an order of 400 USD is previewed, then it is refused. The same if the old order is Partly filled, Waiting for its stop price, Result unknown or Not followed.
  - Given that old order fills now, then its value counts until 24 hours after this fill, and one second later it no longer counts.
  - Given 420 USD that ends after 180 USD are filled, by a cancel here, a cancel on the exchange or an expiry, then 240 USD are given back at once and 180 USD count for 24 hours.
  - Given an order that is rejected, refused at its stop price or "Not placed", then its whole value is given back once, and never twice.
  - Given an order closed by hand, then its value counts for 24 hours after the statement. If the exchange later shows it as open, it counts in full.
- **B-SAF-8** Given 20 confirms of one preview at the same time, then the fake exchange receives exactly 1 request. Given the server is killed after saving and before sending, or after sending and before the answer, then after restart it receives no second request.
- **B-SAF-9** Given no answer, then the state is "Result unknown", the pair is blocked, and only queries are sent. Tests cover found open, found filled, not found before expiry, not found after expiry three times, and three kinds that are never closed automatically: an OKX stop-limit order, an OKX order with exits, and an OKX order sent while `order_request_ttl_ms` is not set.
  - Given an unknown real buy, then a replacement stop-loss for the same pair is accepted, and every other new real order for it is refused. Given an unknown real sell for the pair, or an unknown earlier replacement, then the replacement is refused, also by the API, and the alert stays.
- **B-SAF-10** Given one order from preview to fill, then each step is in the record in order. Given recording fails, then nothing is sent. The app's database user cannot update or delete entries.
- **B-SAF-11** Given the session ends before confirming, then nothing is sent, and the form is restored after login without a code, in test mode. Given it ends after confirming, then the order continues and its result is shown after login.
- **B-SAF-12** Given a filled order with exits, when the exchange refuses one, does not list one, or does not answer for 10 seconds, then the alert is on the order page, Trades and Portfolios, in test and real mode. Given a partly filled order whose rest is canceled, or an exit canceled on the exchange, then the same alert appears. Given both exits are listed, then there is no alert. Given the user accepts it, or the coins are sold or protected, then it is gone and the record says why. Given a replacement stop with no result, then the alert stays.
  - Given an unknown order with exits, when the user closes it by hand as filled completely, then the exits are "Not confirmed" and the alert names the stated amount after the fee, rounded down. With a fee of 0.1 percent and a step of 0.00001 BTC, a stated 0.002826 BTC gives 0.00282 BTC. As filled in part: "Never started", with the alert; a stated 0.0012 BTC gives 0.00119 BTC. As ended with nothing filled, or not there: no alert.
  - Given that alert, when the exchange later lists both exits, then the alert is gone. Without an answer from the exchange, only the user's own choice "Keep without stop-loss" closes it. The form cannot be saved as filled without an amount.
  - Given an order with exits that was closed by hand as filled in part, as ended with nothing filled, or as not there, when the exchange later reports it completely filled, then the exits go from "Never started" to "Checking", and a missing exit raises the alert. When the exchange later reports it open, then the exits are "Waiting", also if they were "Not confirmed" before. When an order that was closed by hand as filled completely is later reported as ended after a partial fill, then the exits are "Never started" and the alert names the exchange's amount after the fee.
  - Given a limit buy of 0.0028 BTC, when it is closed by hand with 0.0028 BTC, then this is accepted. With 0.0029 BTC it is refused, also by the API. Given a market buy of 250 USDT and a lowest price of 88,000 USDT since it was sent, then 0.00284 BTC is accepted and 0.00285 BTC is refused.
  - Given each alert in the table of SAF-12, then it offers exactly the actions listed there. For a test order it never offers the stop-limit sell. Given "Keep without stop-loss" while a replacement has no result, then the alert is gone and the pair stays blocked.
- **B-SAF-13** Given an alert for an amount U, when a replacement stop-limit sell of U or less is placed, then it needs a preview and a code, and the 24-hour total does not change. The server refuses an amount above U in this form. When the replacement is canceled, then the alert is back. Given a real buy closed by hand as filled in part, then U is the stated amount after the fee. Given the exchange does not answer whether an exit is left, then the replacement is not sent.

**Keys, critical**

- **B-KEY-1** Given a real key with withdraw permission, then it is refused and the database holds no trace of it. The same for Binance transfer, margin, futures, options, portfolio margin (`enablePortfolioMarginTrading`) and FIX trading (`enableFixApiTrade`) permissions. A read-only key is accepted, and real orders with it are refused.
  - Given an OKX key with `trade` and `enableSpotBorrow` true, then it is refused. Given the same setting and a read-only key, then it is saved with a warning.
  - Given an OKX key with `trade` and `enableSpotBorrow` false, when `acctLv` is `1` or `2`, then it is accepted. When `acctLv` is `3`, `4` or an unknown value, then it is refused, with `autoLoan` true and with `autoLoan` false. A read-only key is saved with a warning. Without `acctLv` or `autoLoan` in the answer, the key is not saved.
  - Given any OKX order, real or test, of each kind and with and without exits, then the request that is sent holds `tdMode` with the value `cash`.
  - Given Binance `enableFixReadOnly` true, then the key is saved with a warning.
  - Given a Binance answer with a new field `enableSampleNewTrade` that is true, or an OKX `perm` with a new word, then the key is refused and the page names it. Given that new field is false, then the key is accepted. Given an answer without `enableWithdrawals`, then the key is not saved.
  - Given a saved key that later gains one of these, or an OKX account where borrowing is turned on or `acctLv` changes to `3` or `4`, then after the next check new real orders on it are refused, and an open order can still be canceled.
- **B-KEY-2** Given the permission check times out, then the key is not saved.
- **B-KEY-3** Given a full database dump, then no secret is found in it. With the master key missing, no secret can be read.
- **B-KEY-4** Given marked test secrets, when connect, order, failure and crash paths run at the most detailed log level, then the marks appear in no log, page, API answer or activity entry.
- **B-KEY-5** Given a bad new key, then the old one still works. Given a good one, then the old ciphertext is gone.
- **B-KEY-6** Given a removed source, then its key rows are gone and its order history remains. Given it had an open order, then the page warned before, the order is "Not followed", and its value still counts after 25 hours. Given open real and open test orders, then the page names the number of both before the removal, and both become "Not followed".
  - Given active exits, when the source is removed, then the page warned before with the amount of coins, no cancel is sent, and the exits are "Not followed" on the order page. When the same account is connected again, then the exits are checked, and a missing one raises the alert.
  - Given exits that were not confirmed at the removal, then the alert is still shown afterwards. Given an exit that was Triggered at the removal, then it is "Not followed" and no alert appears.
  - Given a source with a real and a demo key, when only the demo key is removed, then only the demo key rows are gone. The real key still works, and the portfolio, real orders, exits and limits are unchanged. Open test orders are "Not followed". A key of another demo account can then be added.
- **B-KEY-7** Given a 64-digit hex key, a Solana secret key, or 12 or 24 seed words in the address field, then no request leaves the browser. No API field accepts a wallet private key.
- **B-KEY-8** Given a demo record copied over a real one in the database, then decryption fails.
- **B-KEY-9** Given a good key of another account, when it is entered as a replacement, then it is refused and the old key still works. The same for a demo key of another demo account. Given a demo key for a real source, or a real key for a demo account, then it is refused. Given an account that is already connected, then a second source for it is refused.
  - Given a demo account that returns no number, then its key is accepted and the page says that the number is not available. When that key is replaced while a test order is open or unknown, then the page warns first, the order becomes "Not followed", and it never becomes "Not placed" by itself. Given a real account that returns no number, then the key is not saved.
- **B-KEY-10** Given an order that is Sending, when the key is replaced, then the change happens only after the answer or 10 seconds. Given an order with unknown result, when the key is replaced by one of the same account, then the order stays unknown, its value stays counted, the pair stays blocked, and three new checks are needed for "Not placed". Given an order that is Sending or unknown, then removing the source is refused, also by the API. The same for removing only the demo key, given a test order.

## Risks

| Risk | Level | What we do |
| --- | --- | --- |
| A repeated or wrong order loses money | **critical** | SAF-1 to SAF-11. doitsu2014 approved the rules on 2026-12-30. Fault tests before any real key is used. |
| A leaked key. The app is on the public internet. | **critical** | Withdrawals refused, encryption, fixed address, login throttling, code for each real order. A leaked trade key can still trade badly. |
| An OKX spot order borrows money, because the account is in a margin mode or borrowing is on | **critical** | A trade key is refused in such an account, checked again each day, and every order is sent as `tdMode=cash` (KEY-1). |
| OKX trade permission also allows moving money between the user's own OKX accounts | **critical** | Cannot be turned off at OKX. Shown to the user. The app has no function for it. A separate OKX sub-account lowers the risk. |
| Attached exits are outside the Nautilus order path | **critical** | Proof on demo first. Ship without them on that exchange if the proof fails. |
| A partly filled order has no stop-loss | **critical** | Rule of both exchanges. The form, preview and order page warn. After canceling the rest, the alert appears (SAF-12). |
| The exits are refused or missing after the fill, and the owner does not notice | **critical** | The app checks after the fill and shows a red alert. The alert is only inside the app. There is no message by phone or email in the first version. |
| An exit at market can sell far below its price in a fast fall | **critical** | Assumption 11, accepted by doitsu2014 on 2026-12-30. The form and preview say so. A limit exit could fail to sell. |
| An OKX order with exits is partly filled and then canceled. OKX does not say what happens to the exits. | **critical** | Demo proof, point 4. |
| A wrong amount is typed when an order is closed by hand, and a replacement stop then sells other coins outside the limits | **critical** | The amount cannot be more than the order could have bought (SAF-12). |
| A key of another account hides a live order, and the owner buys twice | **critical** | KEY-9 and KEY-10. |
| The owner removes a source while a stop-loss is active, and nobody watches it any more | **critical** | The page warns before, and the order page says it afterwards (KEY-6). The exits stay on the exchange. |
| Some OKX requests cannot carry an expiry time in Nautilus 0.71.0 | high | They stay unknown until OKX answers or the owner closes them by hand. |
| A stop-limit order may not fill in a fast fall | **critical** | The page says so. A stop-market order is not in scope. |
| Demo markets behave differently from real ones | high | Before the first real order: small limits set by the owner, and one watched order. |
| The owner loses the server's master key or access | high | Keys can be connected again. The reset command needs server access. Write an operator guide. |
| An attacker keeps failing logins, so the owner waits long in a new browser | medium | A known browser still works. Every order that is already on an exchange can also be canceled there. |
| VND rate source is not confirmed | medium | Open technical risk. See Prices. Build must check terms and stability, and may need another source. |
| Wallet data depends on public RPC providers | medium | Provider not chosen. Build chooses, and names what the provider can see: the addresses. |
| Solana needs own code | medium | Small reader, balances only. |
| Nautilus is still below version 1.0, so its interfaces can change. It needs Rust 1.100.1. | medium | Pin exact versions. Repeat the capability check at each upgrade. |
| Nautilus is LGPL-3.0-only | low | doitsu2014 accepted it for personal use. Check again before sharing the program with anyone. This is not legal advice. |
| Binance or OKX may not be allowed or available where the owner lives | not checked | The owner checks the terms of each exchange. |

**Data**: balances, addresses and orders of one person. No data of other people.
**Compatibility**: nothing exists on `main`, so nothing can break.
**Regulated**: no regulated part was identified. This was not checked by a lawyer.

### Conditions before Build

| Condition | Owner | State | Date | Answer in `answers.md` |
| --- | --- | --- | --- | --- |
| Look at the mockups and confirm that the design is new (A8) | doitsu2014 | **Met** | 2026-12-30 | q1: "Yes: it is new, and I approve the screens" |
| Accept that attached exits sell at market (assumption 11) | doitsu2014 | **Met** | 2026-12-30 | q2: "Yes: sell at market (recommended: the sale is most likely to happen)" |
| Approve the order safety and key rules as security reviewer (A9) | doitsu2014 | **Met** | 2026-12-30 | q3: "Yes: I read them and approve them" |
| Accept or correct the other assumptions | doitsu2014 | **Met** | 2026-12-30 | q4: "Yes: I accept all of them" |

Two things stay unproven, and the questions said so: attached exits must first be proven on the Binance and OKX demo accounts, and the source for the VND rate is not confirmed.

The limit amounts are not needed for this gate. The owner sets them in the app before the first real order.

### Corrections after the approval

The answers were given for revision `fnv1a64:73d4594e2c07c16f`. The question text announced small fixes, and said that the approval of the rules also covers the first three below unless doitsu2014 writes otherwise. They did not write otherwise.

1. **Closed by hand, then filled.** If the exchange later says that such an order was filled, its stop-loss is checked again. The diagram shows this (SAF-12, B-SAF-12).
2. **No borrowing at OKX in any account mode.** A trade key is refused in the two margin account modes too, and every OKX order is sent as `tdMode=cash` (KEY-1, B-KEY-1).
3. **Upper bound when closing by hand.** The typed amount cannot be more than the order could have bought (SAF-12, B-SAF-12). For a market buy, this spec now also says how that amount is worked out. The question did not contain that detail.
4. **Wording, sample numbers and buttons.** The amount in an alert is the amount after the fee. "Not followed" also names the demo key cases. No alert appears for an exit that was already selling when its source was removed, as KEY-6 already said. The actions of each alert are listed. Removing a source also names open test orders. Sample amounts were corrected by a few cents. B-SAF-6 says that 4 coins are accepted.

## Skills applied

- **ui-ux-design**: flows, states, accessibility, mockups.
- **Open Design 0.27.4 craft rules**, read from its installation: `anti-ai-slop`, `state-coverage`, `accessibility-baseline`, `form-validation`, `color`, `typography`.
- **Not applied**: `frontend-design` and `react-app` describe the old Parchment Ledger look. `rust-service` describes the old multi-service layout, which is no longer on `main`.

## Mockup UI/UX bằng Open Design

### Open Design mockup

**Start here:** [mockups/index.html](mockups/index.html). 12 files: the start page and 11 screens with 304 states. Each file is under 460 KB and works offline. The dark bar at the top changes the state. It is not part of the product.

**Tool:** Open Design 0.27.4, at `http://127.0.0.1:7456`.
**Project:** `crypto-pocket-butler-initial`, named "Crypto Pocket Butler: first version".
**Record:** [open-design/project.json](open-design/project.json) holds the project data and a SHA-256 for each file. The tool's own export is `open-design/crypto-pocket-butler-initial.zip` in the intent folder.

**How they were made, plainly:** the designer agent wrote the HTML. Open Design's own AI generator was **not** used, because it has no Claude login. From Open Design we used the visual direction `tech-utility`, the craft rules, the project store, the export and the artifact linter. The direction's background, surface, text and border colors are kept. Its green accent was replaced by deep blue, because green means gain here. Its system font was replaced by Archivo (SIL Open Font License 1.1), which is embedded. The requester was told about this approach before the Design answers and did not object.

| Screen | Requirements | Empty | Loading | Error | Success |
| --- | --- | --- | --- | --- | --- |
| [Log in](mockups/login.html) | LOG-1, LOG-3 to LOG-6, SAF-11 | [form](mockups/login.html#password) | [checking](mockups/login.html#checking) | [password](mockups/login.html#wrong-password), [code](mockups/login.html#wrong-code), [new authenticator](mockups/login.html#new-authenticator-wrong), [server](mockups/login.html#server-down) | [logged out](mockups/login.html#logged-out), [new authenticator](mockups/login.html#new-authenticator-ok) |
| [First setup](mockups/setup.html) | LOG-2 | [form](mockups/setup.html#start) | [checking](mockups/setup.html#checking) | [token](mockups/setup.html#bad-token) | [done](mockups/setup.html#done) |
| [Portfolios](mockups/portfolios.html) | PF-1 to PF-7, SAF-12 | [no source](mockups/portfolios.html#empty) | [loading](mockups/portfolios.html#loading) | [old source](mockups/portfolios.html#stale), [no stop-loss](mockups/portfolios.html#no-stop-loss), [all](mockups/portfolios.html#error) | [total](mockups/portfolios.html#total) |
| [One portfolio](mockups/portfolio.html) | PF-1, PF-4, PF-6, TR-4 | [no balance](mockups/portfolio.html#empty) | [loading](mockups/portfolio.html#loading) | [failing](mockups/portfolio.html#failing) | [Binance](mockups/portfolio.html#binance) |
| [Trades](mockups/trades.html) | TR-4, TR-10, SAF-3, SAF-12 | [no orders](mockups/trades.html#empty) | [loading](mockups/trades.html#loading) | [error](mockups/trades.html#error), [no stop-loss](mockups/trades.html#no-stop-loss) | [test](mockups/trades.html#open), [real](mockups/trades.html#real), [history](mockups/trades.html#history) |
| [New order](mockups/order-new.html) | TR-1 to TR-3, TR-7, SAF-1 to SAF-9, SAF-13 | [form](mockups/order-new.html#form) | [sending](mockups/order-new.html#sending) | [fields](mockups/order-new.html#errors), [limit](mockups/order-new.html#over-day), [exit prices](mockups/order-new.html#exits-order), [wrong code](mockups/order-new.html#wrong-code) | [market buy](mockups/order-new.html#real-preview), [market sell](mockups/order-new.html#real-preview-market-sell), [limit](mockups/order-new.html#real-preview-limit), [with exits](mockups/order-new.html#real-preview-attached), [stop-limit](mockups/order-new.html#real-preview-stop-limit) |
| [One order](mockups/order.html) | TR-2, TR-5 to TR-10, SAF-7, SAF-9, SAF-12, KEY-6 | not possible | [loading](mockups/order.html#loading), [checking exits](mockups/order.html#exits-checking), [canceling](mockups/order.html#canceling) | [rejected](mockups/order.html#rejected), [unknown](mockups/order.html#unknown), [OKX, never closes by itself](mockups/order.html#okx-unknown), [no stop-loss](mockups/order.html#exits-missing), [not loaded](mockups/order.html#error) | [filled](mockups/order.html#filled), [exits active](mockups/order.html#protect-on) |
| [Sources](mockups/sources.html) | PF-6, PF-8, KEY-4 to KEY-6, KEY-8 to KEY-10 | [none](mockups/sources.html#empty) | [loading](mockups/sources.html#loading), [checking a new key](mockups/sources.html#replace-check) | [failing](mockups/sources.html#failing), [list](mockups/sources.html#error), [another account](mockups/sources.html#replace-other), [blocked](mockups/sources.html#remove-blocked) | [list](mockups/sources.html#list), [replaced](mockups/sources.html#replaced), [demo key removed](mockups/sources.html#removed-demo) |
| [Connect a source](mockups/connect.html) | PF-8, SRC-1, KEY-1, KEY-2, KEY-7 to KEY-9 | [choose](mockups/connect.html#choose) | [checking](mockups/connect.html#checking) | [refused](mockups/connect.html#refused), [can do too much](mockups/connect.html#refused-permission), [already connected](mockups/connect.html#duplicate) | [connected](mockups/connect.html#success) |
| [Settings](mockups/settings.html) | LOG-4, LOG-6, LOG-7, PF-2, SAF-2, SAF-6, SAF-7 | [no limits](mockups/settings.html#overview-new) | [loading](mockups/settings.html#loading) | [error](mockups/settings.html#error) | [saved](mockups/settings.html#limits) |
| [Activity](mockups/activity.html) | SAF-10 | [nothing yet](mockups/activity.html#empty) | [loading](mockups/activity.html#loading) | [error](mockups/activity.html#error) | [list](mockups/activity.html#list) |

UX-1, UX-2, UX-3 and SAF-3 apply to every screen. KEY-3, the erasing of old keys in KEY-5, SRC-2 and DOC-1 have no screen of their own.

States per screen: Log in 17, First setup 9, Portfolios 9, One portfolio 11, Trades 11, New order 52, One order 80, Sources 61, Connect a source 27, Settings 22, Activity 5. Together 304.

**Checked by the designer:** all 304 states and the start page were rendered in headless Chrome at 1280 px and 375 px, 610 views. An automatic check found no sideways scrolling, no text under the contrast limits, no field without a label, no script error and no network request. A script also followed every link and button. Each one leads to a drawn state, or does nothing as described below. Another script added up the limits on every real order form and preview (A11). After the approval, 27 states on four pages were corrected: 7 of New order, 11 of One order, 6 of Sources and 3 of Connect a source. No state was added or removed. All checks above were run again on all pages, and the designer looked at screenshots of these 27 states at both widths; long pages were cut at the bottom. The approved version had 43 other new or changed states, which the designer had looked at in the same way. In the version before that, the designer looked at every state of New order, One order, Trades, Sources, Settings, Activity and One portfolio, and at part of the other screens. The defects found were fixed. This was not a test with a screen reader or on a real phone.

**One set of sample orders:** all order pages use the same samples. The two that count before a new real order are the open order of 419.75 USD and the filled one of 119.77 USD. Together they are 539.52 USD of the sample limit of 800.00 USD. The page for a blocked pair adds the unknown order of 249.85 USD, which makes 789.37 USD. A real sell of 0.0028 BTC counts at the best buy offer of 88,452.10 USDT, which is 247.52 USD. Its preview shows 787.04 USD after the order. The outcome pages of one order are alternatives, not events that all happened.

**Limits of the mockups:** they show pages, not a working app. Buttons whose result is not drawn do nothing. A form with an error stays on that error when "Preview order" is clicked. The refusal of a too high amount when closing by hand is not drawn; the form states the highest amount. The OKX refusal page shows the case of borrowing in Spot mode, and names the account mode as a second thing to check. Limit sells are not drawn. The form is the same as for a limit buy, and the value for the limits follows SAF-6. The page for a demo account without a number (KEY-9) is not drawn either. The unknown OKX order is drawn as a test order, because the sample OKX key can only read. A real one looks the same with the yellow band. The QR code, keys, addresses, prices, rates and limit amounts are samples.

## Affected repos

| Repo | Why | Deploy order |
| --- | --- | --- |
| crypto-pocket-butler | Receives the approved spec, the mockups and the Open Design record, by one pull request against `main` | 1 |

The files are listed under [Files in the pull request](#files-in-the-pull-request). `my-cms` and `my-aidlc` are left out: nothing in them changes.

[b-acc]: https://github.com/nautechsystems/nautilus_trader/blob/4d66d0eaa2b7fb492e3684e8d38fb411f93bec9e/crates/adapters/binance/src/spot/execution.rs#L565
[b-fill]: https://github.com/nautechsystems/nautilus_trader/blob/4d66d0eaa2b7fb492e3684e8d38fb411f93bec9e/crates/adapters/binance/src/spot/execution.rs#L1998
[b-types]: https://github.com/nautechsystems/nautilus_trader/blob/4d66d0eaa2b7fb492e3684e8d38fb411f93bec9e/crates/adapters/binance/src/spot/execution.rs#L2517
[b-can]: https://github.com/nautechsystems/nautilus_trader/blob/4d66d0eaa2b7fb492e3684e8d38fb411f93bec9e/crates/adapters/binance/src/spot/execution.rs#L2399
[b-oco]: https://github.com/nautechsystems/nautilus_trader/blob/4d66d0eaa2b7fb492e3684e8d38fb411f93bec9e/crates/adapters/binance/src/spot/execution.rs#L5034
[b-sapi]: https://github.com/nautechsystems/nautilus_trader/blob/4d66d0eaa2b7fb492e3684e8d38fb411f93bec9e/crates/adapters/binance/src/common/urls.rs#L96
[b-ord]: https://github.com/nautechsystems/nautilus_trader/blob/4d66d0eaa2b7fb492e3684e8d38fb411f93bec9e/docs/integrations/binance.md#order-types
[b-env]: https://github.com/nautechsystems/nautilus_trader/blob/4d66d0eaa2b7fb492e3684e8d38fb411f93bec9e/docs/integrations/binance.md#environments
[b-prod]: https://github.com/nautechsystems/nautilus_trader/blob/4d66d0eaa2b7fb492e3684e8d38fb411f93bec9e/docs/integrations/binance.md#product-support
[b-otoco]: https://github.com/binance/binance-spot-api-docs/blob/master/rest-api.md#new-order-list---otoco-trade
[b-id]: https://github.com/binance/binance-spot-api-docs/blob/master/rest-api.md#new-order-trade
[b-uid]: https://github.com/binance/binance-spot-api-docs/blob/master/rest-api.md#account-information-user_data
[b-skip]: https://github.com/nautechsystems/nautilus_trader/blob/4d66d0eaa2b7fb492e3684e8d38fb411f93bec9e/crates/adapters/binance/src/spot/http/parse.rs#L1007
[b-oto]: https://github.com/binance/binance-spot-api-docs/blob/master/rest-api.md#new-order-list---oto-trade
[b-enum]: https://github.com/binance/binance-spot-api-docs/blob/master/enums.md
[b-perm]: https://github.com/binance/binance-connector-python/blob/master/clients/wallet/src/binance_sdk_wallet/rest_api/api/account_api.py
[b-permr]: https://github.com/binance/binance-connector-python/blob/master/clients/wallet/src/binance_sdk_wallet/rest_api/models/get_api_key_permission_response.py
[o-acc]: https://github.com/nautechsystems/nautilus_trader/blob/4d66d0eaa2b7fb492e3684e8d38fb411f93bec9e/crates/adapters/okx/src/http/client.rs#L3223
[o-perm]: https://github.com/nautechsystems/nautilus_trader/blob/4d66d0eaa2b7fb492e3684e8d38fb411f93bec9e/crates/adapters/okx/src/http/client.rs#L2426
[o-demo]: https://github.com/nautechsystems/nautilus_trader/blob/4d66d0eaa2b7fb492e3684e8d38fb411f93bec9e/crates/adapters/okx/src/http/client.rs#L1540
[o-att]: https://github.com/nautechsystems/nautilus_trader/blob/4d66d0eaa2b7fb492e3684e8d38fb411f93bec9e/crates/adapters/okx/src/http/client.rs#L7306
[o-types]: https://github.com/nautechsystems/nautilus_trader/blob/4d66d0eaa2b7fb492e3684e8d38fb411f93bec9e/crates/adapters/okx/src/common/consts.rs#L353
[o-cond]: https://github.com/nautechsystems/nautilus_trader/blob/4d66d0eaa2b7fb492e3684e8d38fb411f93bec9e/crates/adapters/okx/src/common/consts.rs#L365
[o-can]: https://github.com/nautechsystems/nautilus_trader/blob/4d66d0eaa2b7fb492e3684e8d38fb411f93bec9e/crates/adapters/okx/src/execution.rs#L2758
[o-rec]: https://github.com/nautechsystems/nautilus_trader/blob/4d66d0eaa2b7fb492e3684e8d38fb411f93bec9e/docs/integrations/okx.md#reconciliation
[o-cont]: https://github.com/nautechsystems/nautilus_trader/blob/4d66d0eaa2b7fb492e3684e8d38fb411f93bec9e/docs/integrations/okx.md#contingent-orders
[o-ttl]: https://github.com/nautechsystems/nautilus_trader/blob/4d66d0eaa2b7fb492e3684e8d38fb411f93bec9e/crates/adapters/okx/src/config.rs#L346
[o-exp]: https://github.com/nautechsystems/nautilus_trader/blob/4d66d0eaa2b7fb492e3684e8d38fb411f93bec9e/crates/adapters/okx/src/websocket/client.rs#L2730
[o-place]: https://github.com/nautechsystems/nautilus_trader/blob/4d66d0eaa2b7fb492e3684e8d38fb411f93bec9e/crates/adapters/okx/src/http/client.rs#L6698
[o-route]: https://github.com/nautechsystems/nautilus_trader/blob/4d66d0eaa2b7fb492e3684e8d38fb411f93bec9e/crates/adapters/okx/src/execution.rs#L444
[o-uid]: https://github.com/nautechsystems/nautilus_trader/blob/4d66d0eaa2b7fb492e3684e8d38fb411f93bec9e/crates/adapters/okx/src/http/models.rs#L547
[o-td]: https://github.com/nautechsystems/nautilus_trader/blob/4d66d0eaa2b7fb492e3684e8d38fb411f93bec9e/docs/integrations/okx.md#trade-modes-and-margin-configuration
[o-mode]: https://github.com/nautechsystems/nautilus_trader/blob/4d66d0eaa2b7fb492e3684e8d38fb411f93bec9e/docs/integrations/okx.md?plain=1#L935
[o-cash]: https://github.com/nautechsystems/nautilus_trader/blob/4d66d0eaa2b7fb492e3684e8d38fb411f93bec9e/crates/adapters/okx/src/execution.rs#L1773
[o-docs]: https://www.okx.com/docs-v5/en/
[e-nat]: https://github.com/nautechsystems/nautilus_trader/blob/4d66d0eaa2b7fb492e3684e8d38fb411f93bec9e/crates/adapters/blockchain/src/rpc/http.rs#L239
[e-erc]: https://github.com/nautechsystems/nautilus_trader/blob/4d66d0eaa2b7fb492e3684e8d38fb411f93bec9e/crates/adapters/blockchain/src/contracts/erc20.rs#L286
[e-key]: https://github.com/nautechsystems/nautilus_trader/blob/4d66d0eaa2b7fb492e3684e8d38fb411f93bec9e/crates/adapters/blockchain/src/execution/client.rs#L6306
[m-chain]: https://github.com/nautechsystems/nautilus_trader/blob/4d66d0eaa2b7fb492e3684e8d38fb411f93bec9e/crates/model/src/defi/chain.rs#L61
[l-sub]: https://github.com/nautechsystems/nautilus_trader/blob/4d66d0eaa2b7fb492e3684e8d38fb411f93bec9e/crates/live/src/execution/submission.rs#L45
[s-bal]: https://solana.com/docs/rpc/http/getbalance
[s-tok]: https://solana.com/docs/rpc/http/gettokenaccountsbyowner
