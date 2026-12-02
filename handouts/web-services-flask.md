# Web Services, Part 2: The Tracker as a Server

## Why this topic

The course project is a personal portfolio tracker. The user deposits cash, creates named portfolios (one per investment strategy, such as "Tech growth"), adds assets such as stocks, buys them inside a portfolio, and sees each portfolio's holdings and gain or loss. It is built in layers: a command-line menu (the interface) calls one **service module** per business area (account, portfolios, assets, transactions, holdings, prices), where the business rules and calculations live; the services call a **storage layer**, which keeps the data in a MySQL database. Broken rules raise custom exceptions that all inherit from one base class, `TrackerError`, and the interface catches them at the edge and shows a message.

This handout builds on the basics of web services. A **client** sends a **request** (a method such as `GET` or `POST`, a URL, headers, sometimes a body); a **server** sends back a **response** (a status code, headers, a body). Data travels as **JSON**, which is text. HTTP is **stateless**: each request stands on its own. An **API** is the menu: a contract that says what you can ask for and what comes back. The tracker is already a client: its price service asks a market-data company, Alpha Vantage, for live prices, and turns every way that can fail into one exception, `PriceUnavailableError`.

So far the tracker has been a **customer**. This handout makes it the **restaurant**: a server that other programs can send orders to. In a later course you'll build a web page in front of it, and that page will be its first real customer. It is also the basis of Assignment 3: the tracker's features, offered as a web service.

The handout has four parts:

- **Part A** builds a small sample web server, to see what a web framework does.
- **Part B** designs the tracker's API and builds its first endpoints.
- **Part C** handles what can go wrong: errors become status codes, and incoming data gets checked before it reaches the business rules.
- **Part D** adds a price cache and steps back to see what changed in the app as a whole.

The code shown is the version built in class. Your own project will use different names and structure in places; the ideas carry over unchanged.

---

# Part A: A web server

## 1. From client to server

The restaurant analogy maps onto a web service like this:

| Restaurant | Web service |
|---|---|
| Waiter | The web framework (**Flask**) |
| Kitchen | The app's own code: the services, unchanged |
| Menu | The API, which we design (section 3) |
| Order ticket / plate | Request / response: JSON in, JSON out |
| "We're out of that" | Error status codes: our exceptions become codes (section 6) |

The command-line menu is the tracker's dining room. The web service adds a delivery window: same kitchen, same recipes, a second way in. If the business rules really live in the services and not in the interface, adding the delivery window costs nothing in the kitchen. That's the payoff of the separation of responsibilities you've practiced throughout the course: the interface was always supposed to be replaceable, and here it is joined by a second one.

The new piece is the waiter. A **web framework** is a library that does the parts of being a server that are the same for every application: it listens for connections, reads the raw HTTP text of each request, works out which of your functions should handle this method and this path, and turns whatever that function returns into a proper HTTP response. You write only the "which dish" part. We'll use **Flask**, a small and widely used Python framework. Others you'll hear about, such as FastAPI and Django, work on the same ideas; Flask is the smallest, so every piece is visible.

## 2. A sample web server

Before touching the tracker, here is a complete web server with two endpoints. Install Flask in the project's virtual environment first:

```
pip install flask
```

```python
# first_server.py
from flask import Flask

app = Flask(__name__)

PRICES = {"IBM": "244.53", "AAPL": "231.10"}  # made-up prices, sent as text


@app.get("/hello")  # "when a GET arrives for /hello, run this function"
def hello():
    return {"message": "Hello from the kitchen"}  # a dict comes back as JSON, status 200


@app.get("/quotes/<ticker>")  # <ticker> is filled in from the URL: /quotes/IBM -> ticker="IBM"
def get_quote(ticker):
    if ticker not in PRICES:
        return {"error": f"No price for {ticker}"}, 404  # (body, status code)
    return {"ticker": ticker, "price": PRICES[ticker]}


if __name__ == "__main__":
    app.run(port=8000, debug=True)
```

Read it top to bottom.

`app = Flask(__name__)` creates the application.

`@app.get("/hello")` adds one item to the API. It says: "when a `GET` request arrives for the path `/hello`, run the function below." The `@` line is a **decorator**: it registers the function with the framework. Notice that nothing in the file ever calls `hello()`. Flask calls it, once per matching request. A function that handles one method and path like this is called a **route**, and the method-plus-path it answers is an **endpoint**.

The function returns a plain dictionary. Flask turns it into JSON, sets the status to `200 OK`, and adds the header `Content-Type: application/json`. You never write HTTP text yourself.

`/quotes/<ticker>` has a **path parameter**. The angle brackets mark a part of the URL that varies: a request for `/quotes/IBM` runs `get_quote(ticker="IBM")`. This is how a URL names *which* thing a request is about.

`return {...}, 404` returns a tuple: `(body, status code)`. The route decides the status. When it returns only a body, the status is 200.

Run it with `python first_server.py`. The first thing to notice is that the terminal doesn't come back. A server's job is to wait for requests, forever, so the program doesn't end. Press Ctrl+C to stop it, and use a second terminal for anything else while it runs.

Then, in a browser:

- `localhost:8000/hello` shows `{"message": "Hello from the kitchen"}`.
- `localhost:8000/quotes/IBM` shows the price.
- `localhost:8000/quotes/ZZZZ` shows our own error JSON, with status 404 (visible in the developer tools' Network tab).
- `localhost:8000/menu` shows a 404 too, but as an **HTML page** written by Flask, because no route matches that path. Section 6 comes back to this.

Each request also prints one line in the server's terminal, such as `"GET /quotes/IBM HTTP/1.1" 200`: the same request/response cycle the browser's Network tab shows, seen from the server's side.

Three pieces of the address and the run call need explaining:

- **`localhost`** means "this machine." Only programs on your own computer can reach a server at `localhost`; your classmates can't. That's all this course needs. Putting a server on the internet (deployment) is outside its scope.
- **The port** (`8000`) picks one program among several on the same machine, the way an extension number picks one desk in an office. We use 8000 because Macs reserve 5000, Flask's usual default, for AirPlay. If you see "Address already in use," another program already has that port, often your own server still running in another terminal.
- **`debug=True`** restarts the server whenever you save the file, and shows a detailed error page in the browser when something crashes. It is for development only. Section 6 shows why it must never be turned on for a server other people can reach.

---

# Part B: The tracker's API

## 3. Designing the API

Before writing code, design the API. If a web page wanted to use the tracker, what would it need to ask for? Starting with the features the tracker already has:

| Method | URL | Does | Success status |
|---|---|---|---|
| `GET` | `/account` | Show the cash balance | 200 |
| `GET` | `/portfolios/<name>/summary` | Show holdings, value, gain | 200 |
| `POST` | `/portfolios` | Create a portfolio | 201 |
| `POST` | `/assets` | Add an asset | 201 |
| `POST` | `/account/deposits` | Deposit cash | 200 |
| `POST` | `/portfolios/<name>/buys` | Buy at the market price | 201 |

Several design rules are at work in this table.

**URLs are nouns; methods are verbs.** The URL names a thing (the portfolios, one portfolio's buys); the method says what to do with it. So creating a portfolio is not `/createPortfolio` but `POST /portfolios`: "add one to the portfolios." Recording a buy is `POST /portfolios/Tech%20growth/buys`: "add one to this portfolio's buys." And since `GET` promises to change nothing, everything that changes data is a `POST`.

**The portfolio is named in the URL.** In the command-line tracker, the user selects a portfolio and the menu remembers it. A server is stateless: it doesn't remember who you are or what you selected between requests. So every request about a portfolio says which portfolio it means. Remembering the selection becomes the client's job: a web page would keep track of which portfolio the user is looking at and put its name in each URL. (Spaces in a URL are sent as `%20`, so "Tech growth" appears as `Tech%20growth`. Flask turns it back into a space before your function sees it.)

**The API is a contract.** An API is a promise to its clients: send this, get that. Our URLs, field names, status codes and error format are now a promise too. Once a web page depends on `cash_balance` being a field in the response to `GET /account`, renaming it breaks the page. Design carefully up front, because changing a published API later is expensive.

**The API has sections.** Look at the URLs again: they fall into account, portfolios, and assets, the same business areas as the services. That observation decides how the code is organized.

Features such as selling, deleting a portfolio and listing portfolios or assets aren't in this table. Designing their endpoints is part of your own work.

## 4. Organizing the routes: blueprints and the app factory

The sample server was one file with two routes, and that was fine. The tracker's API has six endpoints and will grow. The services are already split by business area, one module each. The routes should be split the same way, for the same reasons: each file has one job, related code sits together, and you know where to look.

Flask's tool for this is the **blueprint**: a group of routes written on its own, in its own module, without knowing about the application as a whole. Think of a product catalog where each department drafts its own pages, and the print shop binds them into one book. Each blueprint is a department's pages.

Something has to do the binding. That's the **app factory**: a function, conventionally called `create_app()`, that creates the Flask application, registers every blueprint, sets up anything else the app needs (the error handlers in section 6), and returns the finished app. It's the print shop.

The new code lives in its own package, `api`, next to the command-line menu: the web interface is a separate area of the app, so it gets its own package.

```
portfolio_tracker/
    api/
        __init__.py        create_app(): the app factory
        errors.py          exceptions -> status codes (section 6)
        schemas.py         what each request body must contain (section 8)
        routes/
            account.py     one blueprint per business area
            portfolios.py
            assets.py
    models/                Holding gains a to_dict() method (section 5)
    services/              unchanged (except a cache, section 9)
    ...
    cli.py                 the command-line menu, unchanged
    main.py                starts the command-line app, unchanged
    server.py              new: starts the web server
```

Why a function that builds the app, rather than `app = Flask(__name__)` at the top of a module as in the sample server? Three reasons:

1. There is one place that assembles everything, so you can read `create_app()` and see the whole app.
2. Nothing is built just because a module was imported.
3. A test can call `create_app()` to get a fresh app of its own, which matters when testing web services later in the course.

This structure is also what AI coding tools produce for Flask almost by default. You should recognize it and know why it's there.

## 5. The first endpoints: reading with `GET`

### The first section: account

```python
# portfolio_tracker/api/routes/account.py
from flask import Blueprint

from portfolio_tracker.services import account_service

bp = Blueprint("account", __name__)


@bp.get("/account")
def get_account():
    balance = account_service.get_cash_balance()
    return {"cash_balance": f"{balance:.2f}"}  # money goes out as text, to the cent: never a JSON number
```

The decorator is the same as in the sample server, but on the blueprint (`bp`) instead of the app. The module doesn't import or know about the app at all.

The route is a waiter: it reads the order, calls the kitchen (`account_service`), and plates the result. It contains no business rules and no database code. This is a check to apply to any web code, including code an AI agent writes for you: **if you see a business rule in a route, it's in the wrong place.** A rule in a route applies only to web requests; the command-line menu would skip it, and the two doors would disagree about what's allowed.

### The factory

```python
# portfolio_tracker/api/__init__.py
from flask import Flask

from portfolio_tracker.api import errors
from portfolio_tracker.api.routes import account, assets, portfolios


def create_app():
    app = Flask(__name__)
    # One blueprint (API section) per business area, like the services package.
    app.register_blueprint(account.bp)
    app.register_blueprint(portfolios.bp)
    app.register_blueprint(assets.bp)
    errors.register_error_handlers(app)  # section 6
    return app
```

Registering a blueprint binds its pages into the catalog. A blueprint that isn't registered doesn't exist as far as the server is concerned. A common bug is a 404 for a route that's clearly there in its file, because nobody registered the blueprint. Adding a new section is one new file plus one line here.

### The entry point

The command-line app starts from `main.py`, which sets up logging, creates the database tables and runs the menu. The server gets its own entry point that does the same setup and then starts Flask:

```python
# portfolio_tracker/server.py
import logging

from portfolio_tracker import database
from portfolio_tracker.api import create_app

# Imported so create_tables() knows every table, as in main.py.
from portfolio_tracker.models import account, asset, portfolio, transaction  # noqa: F401

PORT = 8000  # on a Mac, port 5000 is often taken by AirPlay Receiver


def main():
    logging.basicConfig(
        filename="tracker.log",
        level=logging.INFO,
        format="%(asctime)s %(levelname)s %(name)s: %(message)s",
    )
    # Flask's request lines ("GET /account 200") also go to the terminal, so we can watch them.
    logging.getLogger("werkzeug").addHandler(logging.StreamHandler())
    database.create_tables()
    # debug=True: restarts when the code changes, shows tracebacks. Never on a real server.
    create_app().run(port=PORT, debug=True)


if __name__ == "__main__":
    main()
```

The `werkzeug` line needs a word. Werkzeug is the library underneath Flask that prints the one-line-per-request messages. `basicConfig` sends all log messages to the file, so without this line those request lines would disappear into `tracker.log`; with it, they also show in the terminal.

Two entry points, one kitchen: `main.py` opens the dining room, `server.py` opens the delivery window. Run the server with `python -m portfolio_tracker.server` and open `localhost:8000/account` in a browser:

```json
{"cash_balance": "1000.00"}
```

### The summary

A route can only return data Flask knows how to turn into JSON, such as dictionaries, lists and strings. The holding service returns `Holding` objects, so each one needs to describe itself as a dictionary. That's a job for the class itself: a `to_dict()` method, next to the data it describes.

```python
# portfolio_tracker/models/holding.py
class Holding:
    ...

    def to_dict(self):
        return {
            "ticker": self.asset.ticker,
            "quantity": str(self.quantity),
            "average_cost": str(self.average_cost),
            "current_price": None if self.current_price is None else str(self.current_price),
            "market_value": None if self.market_value is None else f"{self.market_value:.2f}",
            "unrealized_gain": None if self.unrealized_gain is None else f"{self.unrealized_gain:.2f}",
        }
```

Numbers go out as text, as on the account endpoint. `None` becomes JSON `null`, which here means "no price right now."

The second section, `routes/portfolios.py`, starts with the summary route:

```python
# portfolio_tracker/api/routes/portfolios.py
bp = Blueprint("portfolios", __name__)


@bp.get("/portfolios/<name>/summary")
def get_summary(name):
    holdings = holding_service.get_holdings(name)
    priced = [h for h in holdings if h.current_price is not None]
    return {
        "portfolio": name,
        "holdings": [h.to_dict() for h in holdings],
        # Totals cover priced holdings only; the client can see which ones are missing.
        "market_value": f"{sum(h.market_value for h in priced):.2f}",
        "unrealized_gain": f"{sum(h.unrealized_gain for h in priced):.2f}",
        "missing_prices": [h.asset.ticker for h in holdings if h.current_price is None],
    }
```

A request for `localhost:8000/portfolios/Tech%20growth/summary` returns something like this (figures are illustrative):

```json
{
  "holdings": [
    {
      "average_cost": "244.53",
      "current_price": "250.1000",
      "market_value": "500.20",
      "quantity": "2.0000",
      "ticker": "IBM",
      "unrealized_gain": "11.14"
    }
  ],
  "market_value": "500.20",
  "missing_prices": [],
  "portfolio": "Tech growth",
  "unrealized_gain": "11.14"
}
```

Compare this with the command-line summary. The menu printed a formatted table with colors and a note under it. The API returns **data** and lets the client decide how to show it. The services produce the same `Holding` objects in both cases; only the plating differs. Where the menu printed a sentence ("Totals exclude holdings without a current price"), the API gives the fact, `missing_prices`, and lets the web page decide what to say.

The keys come back in alphabetical order. That's Flask's default, and it doesn't matter: the order of keys in a JSON object carries no meaning, and clients look fields up by name.

> **Deeper dive (optional):** a blueprint can take a URL prefix, as in `Blueprint("portfolios", __name__, url_prefix="/portfolios")`, so its routes can be written as `/<name>/summary`. We spell out full paths so each route shows its whole URL at a glance. The trade-off is a little repetition for readability.

---

# Part C: When things go wrong, and what comes in

## 6. Errors become status codes

### The problem

Ask for the summary of a portfolio that doesn't exist: `localhost:8000/portfolios/Nope/summary`. The holding service raises `NotFoundError`, as it always has. In the command-line app, the menu caught it at the edge and printed "Sorry: No portfolio named 'Nope'." Here nothing catches it, so Flask treats it as a crash: status **500**, and because debug mode is on, a detailed error page showing our source code and the full traceback.

Two things are wrong. The status is from the wrong family: the client asked for something that doesn't exist, which is the client's mistake (4xx), not a failure in our server (5xx). And our code is on display to whoever sent the request. Worse, debug mode's error page includes a console that lets the viewer run Python code on the server's machine. On a server other people can reach, `debug=True` hands a stranger the keys. It stays on only while you develop on your own machine.

### Raise in the core, catch at the edge

The fix is the rule you've used since error handling was introduced: the core raises, the edge catches. The command-line app's edge was a `try`/`except TrackerError` around the menu. The web app's edge is an **error handler**: a function that Flask calls when a route raises a particular kind of exception. Whatever the handler returns becomes the response.

What status should each exception become? Ask **"who has to fix this?"**

| Exception | Status | Why |
|---|---|---|
| `NotFoundError` | **404** Not Found | The client named something that isn't there |
| `DuplicateError` | **409** Conflict | The request clashes with what already exists (a portfolio with that name) |
| `PriceUnavailableError` | **503** Service Unavailable | Our supplier failed; the client did nothing wrong and can try again later |
| Any other `TrackerError` | **400** Bad Request | A business rule refused the request (not enough cash, for example) |
| Anything else | **500** Internal Server Error | A bug. Ours to fix |

The 503 row reflects a familiar principle: the code that knows *what went wrong* isn't always the code that knows *what to do about it*. The price service only says "no price." The web edge decides that, in HTTP terms, this means "our supplier is down; it's not your fault; try later."

The handlers get their own module:

```python
# portfolio_tracker/api/errors.py
import logging

from flask import request
from pydantic import ValidationError
from werkzeug.exceptions import HTTPException

from portfolio_tracker.errors import (
    DuplicateError,
    NotFoundError,
    PriceUnavailableError,
    TrackerError,
)

logger = logging.getLogger(__name__)

# The services raise the same errors as before; only this edge decides what they mean in HTTP.
STATUS_CODES = {
    NotFoundError: 404,  # Not Found
    DuplicateError: 409,  # Conflict: clashes with what's already there
    PriceUnavailableError: 503,  # Service Unavailable: our supplier failed, not the client
}


def rule_broken(error):
    status = STATUS_CODES.get(type(error), 400)  # any other business rule: the client's request
    logger.warning("Rejected %s %s (%s): %s", request.method, request.path, status, error)
    return {"error": str(error)}, status


def invalid_request(error):
    ...  # section 8


def http_error(error):
    # Flask's own refusals (unknown URL -> 404, wrong method -> 405): JSON like everything else.
    return {"error": error.description}, error.code


def unexpected_error(error):
    # A bug, not a rule: log the full traceback, tell the client nothing about our insides.
    logger.exception("Unexpected error on %s %s", request.method, request.path)
    return {"error": "Something unexpected went wrong"}, 500


def register_error_handlers(app):
    # Flask picks the most specific handler for each exception.
    app.register_error_handler(TrackerError, rule_broken)
    app.register_error_handler(ValidationError, invalid_request)
    app.register_error_handler(HTTPException, http_error)
    app.register_error_handler(Exception, unexpected_error)
```

Request the missing portfolio again: `404` with `{"error": "No portfolio named 'Nope'"}`, and a warning line in `tracker.log`. **The service didn't change.** It still raises the same exception it always did. It never knew it was being used over the web.

When an exception is raised, Flask picks the **most specific** handler that matches. A `NotFoundError` is also an `Exception`, but since it's a `TrackerError`, `rule_broken` handles it, not the catch-all. This is the same inheritance idea that let the command-line app catch every `TrackerError` with one `except`.

The handlers are registered **on the app**, inside `create_app()`, not on a blueprint. A blueprint can have its own error handlers, but they only see that blueprint's routes. A request for a URL that matches no route belongs to no blueprint, so its 404 would slip past them and come back as HTML. The factory is the one place that sees the whole app. Registering handlers on one blueprint is a mistake AI tools make often; check for it.

## 7. Sending data: `POST` and Postman

A browser's address bar sends `GET` requests. Creating a portfolio needs a `POST` with a JSON body, so we need a tool that can send any request. **Postman** is a widely used one (use the desktop app; the web version can't reach `localhost` without extra setup). Choose the method `POST`, enter the URL `localhost:8000/portfolios`, set the body to raw JSON, and send:

```json
{"name": "Dividend income", "strategy": "Steady payers"}
```

Here is a first, naive version of the route:

```python
@bp.post("/portfolios")
def create_portfolio():
    data = request.get_json()
    portfolio_service.create_portfolio(data["name"], data["strategy"])
    return {"name": data["name"], "strategy": data["strategy"]}, 201
```

`request` is Flask's object for the request currently being handled; `request.get_json()` parses the body into a dictionary. Send the request above: `201`. Send it again: `409`, because the name is taken. The `DuplicateError` handler from section 6 already works for `POST` routes.

Now send a body without `"name"`. `data["name"]` raises a `KeyError`, which isn't a `TrackerError`, so the catch-all returns **500**, "Something unexpected went wrong." The client made the mistake, but the response blames the server and gives no hint what to fix. Then send `{"name": 42, "strategy": ""}`. Depending on the database, that might even be stored.

The lesson: **a request body is untrusted.** Our future web page will send sensible data, but a server on a network answers any program that can reach it, and any program can send any text. Every body must be checked before the business rules see it.

## 8. Validating requests with pydantic

Think of a bank's wire transfer form. It has required boxes, each box expects a certain format (an account number, an amount), and the teller rejects an incomplete or badly filled form at the counter, before it reaches the back office. A good teller also tells you every box you got wrong at once, not one at a time.

**pydantic** is a Python library for exactly this. You describe the valid form as a class, and pydantic checks incoming data against it. Install it in the virtual environment (`pip install pydantic`) and record both new dependencies in `requirements.txt` with `pip freeze`.

```python
# portfolio_tracker/api/schemas.py
from decimal import Decimal

from pydantic import BaseModel, Field

# The length limits match the database columns, so a request the
# form accepts is one the database can store.


class NewPortfolio(BaseModel):
    name: str = Field(min_length=1, max_length=100)
    strategy: str = Field(max_length=255)


class NewAsset(BaseModel):
    ticker: str = Field(min_length=1, max_length=10)
    name: str = Field(min_length=1, max_length=100)


class Deposit(BaseModel):
    amount: Decimal = Field(gt=0, decimal_places=2)  # cash: whole cents only


class BuyOrder(BaseModel):
    ticker: str = Field(min_length=1, max_length=10)
    quantity: Decimal = Field(gt=0, decimal_places=4)  # fractional shares, as in the database
```

Earlier in the course you learned that a class is a description, like a blank form. Here that's literal. Each attribute is a box on the form. Its type hint (`str`, `Decimal`) becomes a check: is this value of that type, or convertible to it? `Field(...)` adds rules: `min_length=1` rejects an empty name, `gt=0` means "greater than zero," and `decimal_places=2` rejects fractions of a cent. A field without a default value is required.

The route now validates before doing anything else:

```python
@bp.post("/portfolios")
def create_portfolio():
    new = NewPortfolio.model_validate_json(request.get_data())
    portfolio_service.create_portfolio(new.name, new.strategy)
    return {"name": new.name, "strategy": new.strategy}, 201  # 201 Created
```

`request.get_data()` is the raw body text, and `model_validate_json` reads it directly. That has two benefits over parsing it first with `get_json()`. Invalid JSON, a missing field and a bad value all become the same exception, pydantic's `ValidationError`, so there is one kind of failure to handle. And numbers go straight from text to `Decimal`, without passing through `float` on the way: `get_json()` would turn `1000.10` into a float before pydantic ever saw it. If validation passes, `new` is a `NewPortfolio` object, and `new.name` is guaranteed to be a non-empty string of at most 100 characters.

The handler for `ValidationError` (the one left out of section 6) turns pydantic's list of errors into a 400 response:

```python
def invalid_request(error):
    # Every problem at once, by field: the client can fix them all in one go.
    problems = [
        {"field": ".".join(str(part) for part in problem["loc"]), "problem": problem["msg"]}
        for problem in error.errors()
    ]
    logger.warning("Invalid request %s %s: %s", request.method, request.path, problems)
    return {"error": "Invalid request", "problems": problems}, 400
```

Send the body without `name` again:

```json
{
  "error": "Invalid request",
  "problems": [{"field": "name", "problem": "Field required"}]
}
```

The client's mistake is now reported as one, with a clear explanation for each field, and the request never reaches the services. The `error` key is still there, so this response has the same basic shape as every other refusal; `problems` adds the details.

### The rest of the API

The remaining `POST` endpoints (deposit, add an asset, buy) follow the same pattern: validate the body against its schema, call the matching service, and return the result. Assets are a separate business area, so they get their own blueprint, registered with one line in `create_app()`.

---

# Part D: Speed, and the whole picture

## 9. The price cache

Count the price requests. Every summary costs one request per asset in the portfolio. A web page that refreshes the summary every few seconds would use up the free tier's roughly 25 daily requests within minutes. And Alpha Vantage's free quote doesn't change from one second to the next anyway.

Think of a trading desk's morning price sheet. You don't call the broker every time someone asks for a price; you read the sheet, and reprint it when it gets too old. A **cache** is that sheet: a stored copy of recent answers, used instead of asking again.

```python
# portfolio_tracker/services/price_service.py
import logging
import time

from portfolio_tracker.market_data import alpha_vantage

logger = logging.getLogger(__name__)

CACHE_SECONDS = 300  # how stale a price we accept, to save our limited requests (~25/day)

_cache = {}  # ticker -> (price, when we fetched it)


def get_price(ticker):
    """The latest market price. Raises PriceUnavailableError if the market can't tell us right now."""
    cached = _cache.get(ticker)
    if cached is not None:
        price, fetched_at = cached
        if time.monotonic() - fetched_at < CACHE_SECONDS:
            logger.info("Price for %s from cache", ticker)
            return price

    price = alpha_vantage.fetch_price(ticker)  # raises on failure, so failures are never cached
    _cache[ticker] = (price, time.monotonic())
    return price
```

The cache is a dictionary from ticker to a pair: the price and the time it was fetched. If a price is there and younger than `CACHE_SECONDS`, it's returned without a request. Otherwise the function asks Alpha Vantage and stores the answer with the current time. `time.monotonic()` is a clock that only moves forward, unaffected by someone changing the computer's clock, which makes it the right tool for measuring "how long ago." The leading underscore in `_cache` marks it as internal to this module.

When the tracker first fetched live prices, the price service was a single line that passed the call through to Alpha Vantage. Its value was that it's the only door to the market, and so the one place a cache would go. Buys, summaries, the command-line menu and the web API all get the cache, and none of them changed.

View the same summary twice: the second time, `tracker.log` shows `Price for IBM from cache`, and no request is spent.

Doesn't a cache contradict "servers are stateless"? No. Stateless means the server doesn't remember **you** between requests: your selection, your previous order. The cache is the kitchen's pantry. Every customer gets the same answer with it or without it, just faster.

## 10. One app, two interfaces

With the server running, start the command-line app in a second terminal (`python -m portfolio_tracker.main`) and view the summary of "Dividend income." The portfolio, the cash and the trade created through Postman are all there, because both programs use the same services and the same database. The two programs can run at the same time.

Here is everything that changed to give the tracker a whole new interface:

| Changed | Didn't change |
|---|---|
| New `api` package: factory, three blueprints, error handlers, schemas | The services (except the cache in the price service) |
| New `server.py` entry point | The storage layer, the database setup |
| `Holding` gains `to_dict()` | The market-data module, the exceptions |
| Price service: the cache | The command-line menu and `main.py` |
| `requirements.txt`: Flask and pydantic | |

The business rules didn't move. This is the third time in the project that a large piece of the outside world changed behind a stable boundary: first the storage moved from memory to a database, then prices moved from the keyboard to the market, and now a web interface joined the command-line one. Each time, the change stayed contained.

The structure is also the same at every layer. The services have one module per business area, and so do the routes. Adding a feature, such as selling, means a function in the matching service and a route in the matching blueprint.

## 11. What to check in an API someone else wrote

The point of this course is to give you the judgment to evaluate software, including software an AI agent writes for you. A web API involves many small decisions that look fine at a glance and cause problems later. When you review one, ask:

- **Are there business rules in the routes?** Routes should validate, call a service, and format the result. Rules in a route are skipped by every other door.
- **Is the code organized by area, or are all routes in one file?** A single file of routes grows into something no one can navigate.
- **Are the error handlers registered on the app?** Handlers on a blueprint miss unknown URLs and other blueprints' routes.
- **Does a client mistake ever return 500?** Missing fields, bad values and unknown names should be 4xx, and say what to fix.
- **Do error responses leak internals?** Tracebacks, SQL, file paths and exception class names belong in the log, not the response.
- **Is every error the same shape?** A client should be able to read every refusal the same way.
- **Is money ever a float?** On the way in (parsing the body) and on the way out (JSON numbers).
- **Is `debug=True` left on?**
- **Is every request body validated before use?**
- **Does every status code have a reason?** 404 vs. 400 vs. 409 vs. 503 should follow a rule you can state.

---

## Summary

- A **web framework** (Flask) does the work every server needs: listening, reading requests, routing each one to a function, and building the response. You write the routes; the services stay unchanged.
- A **route** maps one method and path to a function. **Path parameters** (`<name>`) carry which thing the request is about. Return a dict for JSON, or `(body, status)` to choose the status.
- Organize routes into **blueprints**, one per business area, mirroring the services. An **app factory** (`create_app()`) assembles them, along with the error handlers.
- **API design:** URLs are nouns, methods are verbs; the client names the portfolio in every request because the server is stateless. The API, including its error format, is a contract.
- Routes are waiters: validate, call a service, return the result. **No business rules in routes.**
- Objects describe themselves as dictionaries with a `to_dict()` method. Send money as **text**, never as a JSON number.
- **Raise in the core, catch at the edge:** error handlers on the app turn exceptions into status codes, chosen by asking "who has to fix this?" Every error has the same shape. Unexpected errors are logged in full and reported to the client without details.
- **`debug=True`** is for your own machine only.
- **Request bodies are untrusted.** Describe each valid body as a **pydantic** model, validate with `model_validate_json`, and return 400 listing every problem.
- A **cache** in the price service saves requests, at the cost of freshness.
- The whole change added a new interface without moving the business rules: the payoff of separating responsibilities.

## Glossary

- **App factory:** a function (`create_app()`) that builds and returns a fully assembled application.
- **Blueprint:** a group of related routes defined in its own module and registered on the app.
- **Cache:** a stored copy of recent answers, used instead of asking again, until it's too old.
- **Debug mode:** a development setting that reloads the server on save and shows detailed error pages. Never on a server others can reach.
- **Decorator:** the `@...` line above a function; here, it registers the function as a route.
- **Endpoint:** one method-and-path combination the API accepts, such as `POST /portfolios`.
- **Error handler:** a function Flask calls when a route raises a given exception; its return value becomes the response.
- **Flask:** a small Python web framework.
- **localhost:** the address of your own machine; unreachable from other computers.
- **Path parameter:** a variable part of a URL path, such as `<name>` in `/portfolios/<name>/summary`.
- **Port:** a number that picks one program among several on the same machine.
- **Postman:** a tool for sending HTTP requests of any method, with any body, and inspecting the response.
- **pydantic:** a Python library that validates data against a class describing its valid shape.
- **Route:** a function that handles requests for one endpoint.
- **Validation:** checking that incoming data has the required fields, types and ranges before using it.
- **Web framework:** a library that handles the common work of being a web server, so you write only what's specific to your application.
