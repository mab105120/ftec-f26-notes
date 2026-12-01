# Web Services, Part 1: How Software Talks Over the Web

## Why this topic, and why now

The project this semester is a personal portfolio tracker. The user deposits cash, creates named portfolios (one per investment strategy, such as "Tech growth"), adds assets such as stocks, buys them inside a portfolio, and sees each portfolio's holdings and gain or loss. You have built it in layers: a command-line menu (the interface) calls one **service module** per business area (account, portfolios, assets, transactions, holdings, prices), where the business rules and calculations live; the services call a **storage layer**, which keeps the data in a MySQL database through SQLAlchemy. Broken rules raise custom exceptions, and the interface catches them and shows a message. Last week you added automated tests.

The tracker has two limits that no amount of internal tidying can fix.

First, the only way to use it is to sit at the keyboard of the machine it runs on and pick options from a menu. Nobody else can use it, and no other program can use it either. Next semester you will build a web page in front of it, and that web page will need a way to ask the tracker to do things.

Second, its prices are fake. The user types in a "current price" by hand. Real prices live in someone else's system, run by a company whose business is market data, and the tracker has no way to ask them.

Both problems have the same answer: **web services**, which are programs that offer their functionality to other programs over the internet. The next three sessions cover them:

- **This session:** how programs talk over the web, and our tracker's first use of it: asking a market-data company for live prices.
- **Next session:** turning the tracker itself into a web service, so other programs can use it.
- **The session after:** testing a web service.

A note on timing: the assignment due on November 22 still uses manually entered prices. Live prices belong to the next milestone, where the tracker becomes a web service.

The handout has three parts:

- **Part A** explains how programs talk over the web: clients and servers, requests and responses, HTTP, JSON.
- **Part B** makes our app a client: calling a real market-data service from Python.
- **Part C** plugs live prices into the tracker without disturbing the rest of it.

The code shown is the version built in class. Your own project will use different names and structure in places; the ideas carry over unchanged.

---

# Part A: How programs talk over the web

## 1. A restaurant

Think about how a restaurant works. You sit down and read the **menu**: it lists what you can order and what you need to tell them (which dish, how you'd like it cooked). You tell the **waiter**, who writes it on an **order ticket** and takes it to the kitchen. The **kitchen** does the work: it knows the recipes, keeps the ingredients, follows the rules (no rare chicken). The waiter brings back a **plate**. If something goes wrong, you hear about it in a standard way: "we're out of that," "that's not on the menu," or, on a bad night, "there's been a problem in the kitchen."

You never go into the kitchen. You don't know where they keep the flour or how many cooks are on shift, and you don't need to. The menu is all you need. The kitchen, for its part, doesn't care who you are, only what's on the ticket.

A web service works the same way:

| Restaurant | Web service |
|---|---|
| Customer | **Client**: the program asking for something (a browser, a script, a web page) |
| Menu | The **API**: what you can ask for, and what you must include |
| Order ticket | The **request**: what you want, written in an agreed format |
| Waiter | The web framework: receives requests and routes each one to the right code |
| Kitchen | The application's own code: the business rules and calculations |
| Plate | The **response**: the result, or an explanation of why there isn't one |
| "We're out of that" / "Not on the menu" / "Kitchen problem" | Standard error codes |

Two more parts of the restaurant matter for this course.

Many restaurants take orders both at the tables and through a delivery app. Same kitchen, same recipes, two ways in. Our tracker is about to have the same arrangement: the command-line menu is the dining room, and the web service we build next session is the delivery app. If the business rules really live in the services and not in the interface, the kitchen won't need to change at all. That's the payoff of the separation of responsibilities you've practiced all semester.

And the restaurant itself is a customer. It doesn't grow its own vegetables; it orders them from a supplier, using the supplier's order form, and gets a delivery back. Our tracker doesn't produce stock prices either. It has to order them from a market-data supplier. That's Part B.

## 2. Client and server

The two roles in every exchange over the web have names. The **client** is the program that asks. The **server** is the program that answers. A server runs continuously, waiting for requests; a client connects when it needs something.

The exchange always has the same shape, called the **request/response cycle**: the client sends one request, and the server sends back one response. The client always speaks first. A server never contacts a client out of the blue; it only answers.

"Client" and "server" are roles, not kinds of computer. Your web browser is a client. The tracker will play both roles by the end of next session: a client when it asks the market-data service for a price, and a server when a web page asks it for a portfolio summary. A restaurant is both too: a server to its diners, a client of its supplier.

## 3. The order ticket: an HTTP request

For a waiter and a kitchen to work together, the ticket must be in a format both understand. Programs on the web use **HTTP** (HyperText Transfer Protocol), an agreed format for requests and responses. Every browser, every web server and every programming language speaks it, which is why a Python program can talk to a server written in Java without either side knowing or caring.

An HTTP request has four parts.

**The method** says what kind of thing you want done. The common ones:

| Method | Meaning | Tracker example |
|---|---|---|
| `GET` | Give me something; change nothing | Get a portfolio's summary |
| `POST` | Create something, or carry out an action | Create a portfolio; record a buy |
| `PUT` | Replace something with this new version | Replace a portfolio's description |
| `PATCH` | Change part of something | Change just the strategy text |
| `DELETE` | Remove something | Delete an empty portfolio |

`GET` has a special promise: it doesn't change anything. Reading a menu doesn't order food. That promise is what lets browsers, caches and other tools repeat a `GET` safely.

**The URL** says where the request goes and what it's about. Here is the one we'll use in Part B:

```
https://www.alphavantage.co/query?function=GLOBAL_QUOTE&symbol=IBM&apikey=demo
```

Read it in pieces:

| Piece | Here | Meaning |
|---|---|---|
| Scheme | `https` | HTTP, sent inside an encrypted connection |
| Host | `www.alphavantage.co` | Which server, by name |
| Path | `/query` | Which part of that server's service |
| Query string | `?function=GLOBAL_QUOTE&symbol=IBM&apikey=demo` | Extra details, as `name=value` pairs joined by `&` |

A URL can also name a **port**, a number that picks one program among several on the same machine, as in `localhost:5000`. When it's left out, the standard one for the scheme is used. You'll see ports next session.

**Headers** are labels on the ticket: information about the request rather than the request itself. `Content-Type: application/json` says "the body is JSON." `Accept` says what format you'd like back. Most of the time your tools fill these in for you.

**The body** carries data, for requests that send some. A `GET` usually has no body: everything it needs is in the URL. A `POST` that creates a portfolio would carry its name and strategy in the body. Bodies become important next session.

## 4. The plate: an HTTP response

A response has three parts, mirroring the request.

**The status code** is a three-digit number that says how it went, before you look at anything else. The first digit tells you the family:

| Family | Meaning | Restaurant version |
|---|---|---|
| `2xx` | Success | "Here's your dish." |
| `3xx` | Go somewhere else | "We've moved across the street." |
| `4xx` | The client's mistake | "That's not on the menu," "you didn't say how you want it cooked." |
| `5xx` | The server's problem | "Something went wrong in the kitchen." |

The difference between `4xx` and `5xx` matters: a `4xx` means *fix your request*, while a `5xx` means *it isn't your fault; maybe try again later*. The codes you'll meet most:

| Code | Name | Meaning |
|---|---|---|
| `200` | OK | It worked; the result is in the body |
| `201` | Created | It worked, and something new was created |
| `400` | Bad Request | The request is malformed or missing something |
| `401` | Unauthorized | You didn't prove who you are |
| `404` | Not Found | No such thing at this address |
| `429` | Too Many Requests | You're over your limit; slow down |
| `500` | Internal Server Error | The server broke while handling it |
| `503` | Service Unavailable | The server can't take requests right now |

**Headers** label the response the same way they label the request; `Content-Type` tells you what format the body is in.

**The body** is the result itself: the dish.

## 5. JSON: what's on the plate

Programs that talk over the web need a shared format for data, not just for tickets. The usual one is **JSON** (JavaScript Object Notation). Despite the name, every language reads it, and it will look familiar:

```json
{
    "Global Quote": {
        "01. symbol": "IBM",
        "05. price": "244.5300",
        "07. latest trading day": "2026-11-10"
    }
}
```

JSON has objects (`{...}`, like a Python dictionary), arrays (`[...]`, like a list), strings, numbers, `true`/`false` and `null`. When Python reads JSON, those become `dict`, `list`, `str`, `int` or `float`, `True`/`False` and `None`.

Two points matter. First, JSON is **text**. What travels over the network is characters, not Python objects; the receiving side has to *parse* the text to turn it back into a dictionary. Second, a JSON number with a decimal point becomes a Python `float`, and you know from earlier this semester that money must never be a `float`. Watch where numbers come from. (In the example above, the price arrives as the text `"244.5300"`, which turns into an exact `Decimal` cleanly. Part B uses that.)

## 6. Every order stands on its own

There is one way a web server is *not* like a good waiter. A good waiter remembers your table: what you ordered, that you're celiac, that you wanted the check split. HTTP has no memory. Each request is handled on its own, as if the server had never seen you before. This is called being **stateless**.

That means every request must carry everything needed to handle it. In the command-line tracker, the user selects a portfolio and the menu remembers it. Over HTTP, nothing is remembered between requests, so every request about a portfolio must say which portfolio it means.

Statelessness is a deliberate design choice. A busy service runs many copies of the same server. If no server remembers anything about you, any copy can handle your next request, like a restaurant where any waiter can take any table's order because the ticket says everything. That's what lets web services grow from one machine to hundreds.

## 7. The menu is a contract

**API** stands for Application Programming Interface: the set of requests a service accepts, what each one needs, what it returns, and what errors it can give. It's the menu. When a company publishes an API, it is making a promise: send this, and you'll get that.

You've met this idea twice already. In the OOP sessions, **encapsulation** meant hiding an object's insides behind methods, and **abstraction** meant using something through what it does, not how it does it. An API is the same idea between programs on different machines, owned by different companies. You don't see the supplier's warehouse, only its order form.

And earlier you saw what happens when you assume a contract instead of reading it: two NPV functions that both take a list of cash flows, one treating the first one as today and the other as one period from now. APIs have the same trap. Their documentation is the contract, and it is the first thing to read before you write any code against them.

---

# Part B: Our app as a client

## 8. The restaurant orders from its supplier

Market prices come from exchanges, and companies called **market-data vendors** collect them and sell access. The big ones serve banks and cost thousands a month. We'll use **Alpha Vantage**, a vendor with a free tier that's enough for learning.

For this part, our tracker is the restaurant placing an order. It's the client; Alpha Vantage is the server. The order: "the latest price of this ticker."

## 9. Reading the supplier's menu

Alpha Vantage's documentation lists many functions. The one we need is called `GLOBAL_QUOTE`: the latest price and a few related figures for one ticker. The documentation says the request is a `GET` to `https://www.alphavantage.co/query`, with three query-string parameters:

| Parameter | Value |
|---|---|
| `function` | `GLOBAL_QUOTE` |
| `symbol` | The ticker, such as `IBM` |
| `apikey` | Your key (section 11) |

And it shows what comes back:

```json
{
    "Global Quote": {
        "01. symbol": "IBM",
        "02. open": "244.3800",
        "03. high": "246.0000",
        "04. low": "242.7000",
        "05. price": "244.5300",
        "06. volume": "2883632",
        "07. latest trading day": "2026-11-10",
        "08. previous close": "244.4208",
        "09. change": "0.1092",
        "10. change percent": "0.0447%"
    }
}
```

Notice two things about this contract. The field names are odd (`"05. price"`, with a number and a dot), and every value is a string, including the numbers. Neither is what you'd design yourself, and neither matters: the contract is what it is, and your code follows it. The documentation's examples use the key `demo`, which works only for a few sample tickers such as IBM.

## 10. Placing an order in the browser

A browser is an HTTP client. Paste the URL from section 3 into the address bar and press Enter: the browser sends a `GET` request and shows you the JSON that comes back. That's the whole cycle, with nothing in between.

To see the parts of the exchange, open the browser's developer tools (right-click the page, choose **Inspect**, then the **Network** tab) and reload. Click the request to see its method, the full URL, the status code (`200`), and the response headers, including `Content-Type: application/json`.

The browser can only easily send `GET` requests from the address bar. For other methods, next session introduces a tool built for the job.

## 11. API keys: your account number with the supplier

The `apikey` parameter is how Alpha Vantage knows who's asking. A key identifies your account, so the vendor can count your requests, apply your plan's limits, and cut off abuse. You get a free key from Alpha Vantage's website by entering an email address.

Treat the key like a card number. Anyone who has it can use your account, and your limit, as if they were you. That means it never goes in your code. Your assignments are submitted as GitHub pull requests, and anything in a commit can be read by anyone with access to the repository, and stays in its history even after you delete it. Automated bots scan public repositories for leaked keys within minutes.

You already know the pattern from the database password. Secrets go in a `.env` file in the project folder:

```
ALPHAVANTAGE_API_KEY=your-key-here
```

`.env` is listed in `.gitignore`, so Git never commits it, and the code reads the value at run time with `python-dotenv`, the same library that reads the database settings:

```python
import os

from dotenv import load_dotenv

load_dotenv()  # copies the values in .env into os.environ
api_key = os.environ["ALPHAVANTAGE_API_KEY"]
```

## 12. Placing the order from Python

The browser was for looking. A program needs to place the order itself. **requests** is the standard Python library for being an HTTP client. Install it in the project's virtual environment and record it, like any dependency:

```
pip install requests
pip freeze > requirements.txt
```

Then, in the Python interpreter:

```python
>>> import requests
>>> params = {"function": "GLOBAL_QUOTE", "symbol": "IBM", "apikey": api_key}
>>> response = requests.get("https://www.alphavantage.co/query", params=params, timeout=10)
>>> response.status_code
200
>>> response.headers["Content-Type"]
'application/json'
>>> data = response.json()
>>> data["Global Quote"]["05. price"]
'244.5300'
```

Each line maps to Part A. `requests.get` sends a request with the `GET` method. `params` becomes the query string: you give a dictionary, and requests builds `?function=GLOBAL_QUOTE&symbol=IBM&apikey=...`, taking care of characters that aren't allowed in URLs. The `response` object holds the status code, the headers and the body. `response.json()` parses the JSON text in the body into a Python dictionary.

`timeout=10` says "give up if the server hasn't answered within 10 seconds." Without it, requests waits forever. A server that never answers is rare, but when it happens, a program without a timeout simply freezes, with no error and no message. Every request your code makes should have a timeout.

The price is the text `'244.5300'`. Converting text to `Decimal` is exact:

```python
>>> from decimal import Decimal
>>> Decimal(data["Global Quote"]["05. price"])
Decimal('244.5300')
```

> **Deeper dive (optional):** many APIs send prices as JSON numbers, not text. `response.json()` would turn those into `float`s, and by then the precision is already lost. `response.json(parse_float=Decimal)` tells the parser to build `Decimal`s directly from the text instead.

## 13. The supplier's limits

The free tier comes with limits. At the time of writing, Alpha Vantage allows about **25 requests a day and 5 a minute** per free key; check its website for the current terms. Over the limit, it refuses your requests until the period resets.

Twenty-five a day is tight once you count how the tracker uses prices. Every buy needs one price. A portfolio summary needs one price **per asset in the portfolio**, every time it's shown: a portfolio of four stocks costs four requests just to look at. Two habits follow. Don't spend a request on something you'll refuse anyway: check the cheap things first (does the portfolio exist, is the quantity positive) and fetch the price last. And remember that limits are part of an API's contract, just like its fields. Next session we'll add a cache, so the tracker remembers recent prices instead of asking for the same one twice.

## 14. When the order doesn't arrive

In the interpreter, everything worked. A program has to handle the times it doesn't, and with a network in the middle there are more ways to fail than with anything you've written so far:

| What happened | How it shows up in requests |
|---|---|
| No internet connection, or the host name is wrong | `requests.ConnectionError` |
| The server didn't answer in time | `requests.Timeout` |
| The server answered with a `4xx` or `5xx` status | Nothing, unless you ask: `response.raise_for_status()` raises `requests.HTTPError` |
| The server answered `200`, but the body isn't what you expected | Nothing at all |

The last row is the dangerous one. Over the daily limit, with a bad key, or for a ticker it doesn't recognize, Alpha Vantage still answers **`200 OK`**. The bad news is in the body instead. This is what the `demo` key sends back for a ticker it doesn't cover:

```json
{
    "Information": "The **demo** API key is for demo purposes only. Please claim your free API key at (https://www.alphavantage.co/support/#api-key) to explore our full API offerings. It takes fewer than 20 seconds."
}
```

There's no `"Global Quote"` in it. Code that only checks the status code and then reads `data["Global Quote"]["05. price"]` crashes with a `KeyError`. A status code tells you the waiter came back; it doesn't promise the right dish is on the plate. Check the contents.

All of these failures mean the same thing to the rest of the tracker: *no price right now*. So the module that talks to Alpha Vantage turns every one of them into one exception of our own, using the error hierarchy from earlier in the semester:

```python
# portfolio_tracker/errors.py
class PriceUnavailableError(TrackerError):
    """The market data source couldn't give us a price right now."""
```

Here is the whole module. It lives in its own small package, `market_data`, because talking to an outside supplier is a separate responsibility from storing our own data:

```python
# portfolio_tracker/market_data/alpha_vantage.py
import logging
import os
from decimal import Decimal

import requests
from dotenv import load_dotenv

from portfolio_tracker.errors import PriceUnavailableError

logger = logging.getLogger(__name__)

BASE_URL = "https://www.alphavantage.co/query"
TIMEOUT_SECONDS = 10  # without a timeout, a silent server makes the app wait forever


def fetch_price(ticker):
    """Ask Alpha Vantage for the latest price of one ticker."""
    load_dotenv()  # reads ALPHAVANTAGE_API_KEY from the .env file, like the database settings
    params = {
        "function": "GLOBAL_QUOTE",
        "symbol": ticker,
        "apikey": os.environ["ALPHAVANTAGE_API_KEY"],
    }
    try:
        response = requests.get(BASE_URL, params=params, timeout=TIMEOUT_SECONDS)
        response.raise_for_status()  # 4xx / 5xx -> requests.HTTPError
    except requests.RequestException as error:
        # No connection, timeout, or an error status: the supplier didn't deliver.
        # Log the error's type only: its message includes the URL, and the URL includes our key.
        logger.warning("Price request for %s failed: %s", ticker, type(error).__name__)
        raise PriceUnavailableError(f"Could not get a price for {ticker} right now") from error

    data = response.json()
    quote = data.get("Global Quote")
    if not quote:
        # A 200 can still carry bad news: over the request limit, a bad key, or an unknown ticker.
        logger.warning("No quote for %s: %s", ticker, data)
        raise PriceUnavailableError(f"No price available for {ticker}")
    return Decimal(quote["05. price"])  # the price arrives as text ("244.5300"): Decimal keeps it exact
```

A few choices in it are worth naming:

- `requests.RequestException` is the parent of `ConnectionError`, `Timeout` and `HTTPError`, so one `except` covers every way the request itself can fail. It's still specific: it catches network problems, not bugs in our own code.
- `raise ... from error` keeps the original exception attached, so the log shows both what happened and why.
- `data.get("Global Quote")` returns `None` instead of raising when the key is missing, and `if not quote` also catches an empty quote.
- The warnings go to the log, so whoever maintains the tracker can see *why* prices are missing, while the user sees a short, calm message.
- A missing `ALPHAVANTAGE_API_KEY` is *not* turned into `PriceUnavailableError`. It raises a `KeyError` and stops the program, because it isn't a passing outage: the app is set up wrong, and someone needs to fix the `.env` file. Hiding a setup mistake behind "no price right now" would leave the user waiting for something that will never recover on its own.

---

# Part C: Plugging live prices into the tracker

## 15. One door to the market

Before today, the tracker kept a dictionary of hand-entered prices, and the price service read from it. Now the price service asks Alpha Vantage instead:

```python
# portfolio_tracker/services/price_service.py
from portfolio_tracker.market_data import alpha_vantage


def get_price(ticker):
    """The latest market price. Raises PriceUnavailableError if the market can't tell us right now."""
    # The rest of the app asks here, never Alpha Vantage directly: one place to change suppliers.
    return alpha_vantage.fetch_price(ticker)
```

It looks too thin to be worth having. Its value is that it's the only door. The buy code and the holdings code ask the price service, and nothing else in the tracker knows Alpha Vantage exists. If the tracker changes vendors, one module changes. When we add a cache next session, it goes here, and every caller benefits without changing. And a test can replace this one function with a stand-in price, as you did last week.

This is the second time the tracker has swapped out a piece behind a stable boundary. The first was storage: the services kept calling the same functions while the data moved from memory into a database. Now the services keep calling `get_price` while prices move from the keyboard to the market.

The hand-entered price dictionary and the menu option for setting a price are gone. There's nothing left for the user to type.

## 16. Buying at the market price

Until now, a buy needed the user to type the price per share. In a real brokerage you don't choose your price; you get the market's. So `buy` loses its price argument and asks the price service:

```python
# portfolio_tracker/services/transaction_service.py
def buy(portfolio_name, ticker, quantity):
    # One transaction for the whole trade: the debit and the trade record succeed or fail together.
    with database.transaction() as session:
        portfolio = portfolio_service.find_portfolio(session, portfolio_name)
        asset = asset_service.find_asset(session, ticker)
        require_positive("Quantity", quantity)
        # The market sets the price now, not the user. Asked only after the checks above pass,
        # so a trade we'd refuse anyway doesn't spend one of our limited price requests.
        # No price -> PriceUnavailableError: we never record a trade at an unknown price.
        price_per_share = price_service.get_price(ticker)

        account_service.debit(session, quantity * price_per_share)
        trade = Transaction(
            portfolio=portfolio,
            asset=asset,
            side="buy",
            quantity=quantity,
            price_per_share=price_per_share,
            trade_date=date.today(),
        )
        transaction_store.add_transaction(session, trade)
    logger.info(
        "Bought %s %s at %.2f in '%s'", quantity, ticker, price_per_share, portfolio_name
    )
    return trade
```

If the price service raises `PriceUnavailableError`, the exception leaves the `with` block, the database transaction rolls back, and nothing is debited or recorded. The command-line menu already catches every `TrackerError` at the edge and prints "Sorry: ...", so the user sees *Sorry: No price available for AAPL* and the app carries on. Raise in the core, catch at the edge, exactly as before; the new error needed no new handling.

`buy` now returns the trade, so the menu can tell the user what price they got: *Bought 2 IBM at $244.53.* Selling works the same way: the price comes from the market at the moment of sale.

One simplification to know about: when the market is closed, the quote is the last closing price, and a buy goes through at that price. A real brokerage would queue the order until the market opens. We accept the difference, the same way the tracker has no fees or dividends.

## 17. The summary: one price per holding

The portfolio summary needs a current price for every holding. What should happen when one of them can't be fetched?

```python
# portfolio_tracker/services/holding_service.py
def price_or_none(ticker):
    # For a summary, one missing price shouldn't hide the whole table: that row shows "n/a".
    try:
        return price_service.get_price(ticker)
    except PriceUnavailableError as error:
        logger.warning("Showing %s without a current price: %s", ticker, error)
        return None
```

The holdings calculation calls `price_or_none(ticker)` for each holding. The holding class already handled a missing price (`None`) earlier in the semester: its market value and gain are `None`, the table shows "n/a", and the totals leave that row out with a note.

The two callers react to the same failure differently, on purpose:

| Caller | No price means | Because |
|---|---|---|
| Buy | Refuse the trade | Recording a trade at an unknown price would make the books wrong |
| Summary | Show "n/a" for that row | Quantities and costs are still true and useful; one missing figure shouldn't hide them |

The price service doesn't decide this; it reports the problem and lets each caller apply its own business rule. That's the same division of labor as raise-in-the-core, catch-at-the-edge: the code that knows *what went wrong* isn't always the code that knows *what to do about it*.

## 18. What changed, and what didn't

| Changed | Unchanged |
|---|---|
| New `market_data` package that talks to Alpha Vantage | Storage layer and database tables |
| Price service now asks the market | Account, portfolio and asset services |
| `buy` gets its price from the price service | The holding calculations (market value, gain/loss) |
| New `PriceUnavailableError` | Error handling at the edge |
| Menu: no price prompt on buy, no "set price" option | Logging setup |

Even the changes that touched the business rules were small: in `buy`, one input moved from the user to the price service. That's the measure of a well-separated design. A big change in the outside world (fake prices to live market data) lands as a small, contained change in the code.

---

## Common errors

- **`ModuleNotFoundError: No module named 'requests'`**: requests isn't installed in the active virtual environment. Activate the project's environment and `pip install requests`.
- **`KeyError: 'ALPHAVANTAGE_API_KEY'`**: the key isn't in the environment. Check that `.env` is in the project folder, that the name is spelled exactly the same, and that the program runs from the project folder.
- **`KeyError: 'Global Quote'`**: the code read the quote without checking that it was there. Print `response.json()` to see what actually came back; it's usually the over-the-limit or bad-key message.
- **Every price shows "n/a," or every buy says "No price available"**: almost always the daily limit or a wrong key. The tracker's log file has the full message from Alpha Vantage.
- **The program freezes**: a request without a `timeout`.
- **`requests.exceptions.ConnectionError`**: no internet connection, or a typo in the host name.
- **Prices like `244.530000000000001`**: a price went through `float` on its way to `Decimal`. Build the `Decimal` from the text.

## Summary

- A **web service** offers its functionality to other programs over the internet. The **client** asks; the **server** answers; every exchange is one **request** and one **response**.
- **HTTP** is the shared format. A request has a **method** (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`), a **URL** (scheme, host, path, query string), **headers**, and sometimes a **body**. A response has a **status code**, headers and a body.
- Status codes: `2xx` success, `4xx` the client's mistake, `5xx` the server's problem.
- **JSON** is the usual data format: text, parsed into dictionaries and lists. Keep money out of `float` on the way in.
- HTTP is **stateless**: every request carries everything needed to handle it.
- An **API** is a contract, like a menu. Read its documentation before writing code against it.
- **API keys** are secrets: keep them in `.env`, never in code or commits.
- With **requests**, always set a `timeout`, check the status, and check that the body contains what you expected: a `200` can still carry bad news.
- Turn every way an outside call can fail into one exception the rest of the app understands, and let each caller decide what that failure means for its own business rule.
- Keep one door to the outside service. Behind it, the supplier can change and the rest of the app doesn't notice.

## Check your understanding

1. In the restaurant analogy, what corresponds to the API, the request, and the application's business rules? Where does our tracker act as a customer rather than a restaurant?
2. Label each part of `https://www.alphavantage.co/query?function=GLOBAL_QUOTE&symbol=MSFT&apikey=demo`.
3. A request comes back with status `404`. Another comes back with `503`. Which one should you fix on your side, and which might succeed if you simply try again later?
4. Alpha Vantage answers `200 OK` when you're over your daily limit. Why is code that checks only the status code not enough, and what should it check instead?
5. A classmate put their API key directly in `alpha_vantage.py` "just for now" and committed it. What's the risk, and does deleting the line in the next commit fix it?
6. Why does a buy refuse the trade when no price is available, while the summary shows "n/a"? Who makes that decision: the price service or its callers?
7. The tracker could call Alpha Vantage directly from the holdings code and the buy code. Give two reasons to route every price request through the price service instead.
8. A portfolio holds six stocks. Under the free tier's limits, what happens the first time you view its summary, and what would you do about it?

## Glossary

- **API (Application Programming Interface):** the set of requests a service accepts and what it returns; the service's published contract.
- **API key:** a secret string that identifies your account to a service.
- **Client:** the program that sends a request.
- **Header:** a labeled piece of information about a request or response, such as `Content-Type`.
- **HTTP:** the format for requests and responses on the web. **HTTPS** is HTTP inside an encrypted connection.
- **JSON:** a text format for structured data, made of objects, arrays, strings, numbers, booleans and null.
- **Method:** the kind of action a request asks for (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`).
- **Query string:** the `?name=value&...` part of a URL, carrying extra details.
- **Rate limit:** the maximum number of requests a service accepts in a period.
- **Request/response cycle:** one request from the client, one response from the server.
- **requests:** the standard Python library for sending HTTP requests.
- **Server:** the program that waits for requests and answers them.
- **Stateless:** each request is handled on its own, with no memory of earlier ones.
- **Status code:** the three-digit number at the start of a response that says how the request went.
- **Timeout:** how long a client waits for an answer before giving up.
- **Web service:** a program that offers its functionality to other programs over the internet.
