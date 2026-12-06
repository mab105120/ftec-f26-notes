# Assignment 3 — Portfolio Tracker: Web Service

**Due:** Sunday 12/20/26, 11:59 PM Central Time
**Weight:** 20% of the course grade
**Submitted as:** a pull request in the same GitHub repository you used for Assignments 1 and 2

## Objective

This semester you are building one application in stages: a **personal investment portfolio tracker**. The user deposits cash, organizes investments into named portfolios, buys and sells assets inside a portfolio, and tracks gains and losses. In Assignment 1 you built it as a command-line application. In Assignment 2 you gave it a MySQL database and automated tests.

In this milestone the tracker becomes a **web service**. You replace the command line with a **Flask** API: other programs (Postman now, a web page you build later) send it HTTP requests and get JSON back. You also replace manually entered prices with **live market prices** from Alpha Vantage. Finally, you write **automated tests for your API** with Flask's test client, so every endpoint's promised behavior is checked on every run.

The point of this milestone is the same as the last one, one layer further out. The interface changes completely and the prices now come from an outside supplier, but your business rules barely change. Your tests prove it.

## What changes for the user

The tracker's "user" is now any program that sends it requests. Three things change from Assignment 2:

- **Prices are live.** There is no "set current price" any more, and the user no longer types a price when trading. A buy or sell happens at the asset's current market price, fetched from Alpha Vantage. The portfolio view uses current market prices too.
- **The server doesn't remember who's asking.** A web service is stateless: each request stands on its own. There is no "selected portfolio" on the server. Every request that concerns a portfolio names that portfolio itself. Choosing a portfolio is now the client's job.
- **Every answer is JSON with a status code.** Success and refusal alike come back as JSON, with a status code that tells the client what happened.

Everything else from Assignments 1 and 2 still applies: the calculation rules (average cost, unrealized and realized gain, positions per portfolio, one shared cash balance that can never go negative), data that survives a restart, and every operation being all-or-nothing.

## Features

Your API must let a client do each of the following. You design the endpoint for each one: its method, its URL, what it accepts, and what it returns.

### Account
- **See the cash balance.**
- **Deposit funds.** The amount must be greater than zero. There are no withdrawals.

### Assets
- **Add an asset** with a ticker and a name. A ticker that already exists is refused.
- **List assets**: every asset's ticker and name.

### Portfolios
- **Create a portfolio** with a name and an investment-strategy description. A name that already exists is refused.
- **List portfolios**: every portfolio's name and strategy.
- **Delete a portfolio.** Refused while the portfolio still holds any shares. Once all its positions have been sold, deletion is allowed. Its trade history and realized gains are removed with it, and the cash balance doesn't change.
- **View a portfolio's summary**: for each asset held, the quantity, average cost, current price, market value, and unrealized gain/loss. Then the portfolio's totals: market value, unrealized gain/loss, and realized gain/loss. If a current price can't be fetched, the summary is still returned. The missing price is marked as unavailable, and the client can tell which assets the totals leave out.

### Trading
- **Buy** an asset in a named portfolio, giving the ticker and quantity. The portfolio and ticker must exist, and the quantity must be greater than zero. The trade happens at the current market price. A buy that costs more than the cash balance is refused. A successful buy reduces cash by quantity × price.
- **Sell** an asset from a named portfolio, giving the ticker and quantity. The quantity must be greater than zero and no more than the shares held **in that portfolio**. The trade happens at the current market price. A successful sell increases cash by quantity × price.
- **If no market price can be fetched** (the supplier is down, slow, over its limit, or doesn't know the ticker), the trade is refused and nothing changes. Check every rule you can *before* fetching the price, so a trade you would refuse anyway never uses up a request.

### Robustness
No request can crash the server or get an unhelpful answer: not a malformed body, not a missing field, not an unknown URL, not a broken rule, not a supplier outage. Every refusal comes back as JSON with a plain-language explanation and the right status code. If the server can't reach the database when it starts, it says so in plain language and exits cleanly, with the details written to the log.

## How your code must be built

Most of the grade comes from this section. Each practice below was covered in class; the goal is to show that you understand why it exists.

**API design**
- URLs name things (nouns). HTTP methods say what to do with them (verbs). No verbs in URLs.
- A `GET` request never changes data.
- The API is stateless. Nothing about a particular client is remembered between requests, and every request that concerns a portfolio names it in the URL.
- Amounts of money, share quantities, and prices travel as text in JSON, never as JSON numbers, so they are never floats on either side.
- Every error response has the same shape, so a client can read all errors with one piece of code.

**Structure**
- The web interface is its own area of your package, next to the other areas from Assignment 1 (domain objects, services, errors, storage). It has its own small entry point that starts the server.
- Routes are grouped into Flask blueprints, one per business area, mirroring your services. The app is put together by an app factory: one function that builds the app, registers the blueprints, and registers the error handlers.
- A route only reads the request, calls the services, and turns the result into a response. It contains no business rules and no database code.
- To check your structure, ask yourself: *did my business rules have to change to put them on the web?* Apart from the new price source, they shouldn't.

**Validation**
- Every request body is checked by a pydantic model before it reaches your services. A bad body is refused with a list of every problem, by field, so the client can fix them all at once.
- Read the request body so that numbers go straight from text to `Decimal`, never through a float.
- The services still enforce every business rule, even those the form already checks. The form is a check at the door, and the rules still belong to the business.

**Errors and status codes**
- Choose each status code by asking *who has to fix this?* Problems with the client's request (something that doesn't exist, a duplicate, a broken rule, an invalid body) get a 4xx code. A failure on your side or your supplier's gets a 5xx code.
- As in Assignment 1, raise errors where the rule lives and catch them at the edge. Here the edge is your Flask error handlers, registered on the app in one place. No route catches business errors itself.
- An unknown URL or wrong method gets the same JSON error shape as every other refusal, not an HTML page.
- An unexpected error gets a 500 with a calm, general message. The full traceback goes to the log. Nothing about your code's internals ever reaches the client.
- Debug mode is off in the version you submit.

**Live prices**
- All price requests go through one part of your code: one door to the supplier. Nothing else calls Alpha Vantage.
- Every request to the supplier has a timeout.
- Every way a price request can fail becomes one business error of your own. That includes a `200` response whose body doesn't contain a price. Your API answers that error with a status code that tells the client the problem isn't theirs.
- The API key lives in `.env`, which is **not committed**, next to your database settings. Update your example settings file to include it, with a placeholder value. The key never appears in your code or your logs.

**Logging**
- Each refused request is logged with its method, path, and status code. Each unexpected error is logged with its full traceback.
- A missing or failed price is logged with enough detail to tell why, without the API key.

**Automated tests**
- Your Assignment 2 tests still run and pass, updated for live prices. They still test the business rules through your service modules.
- **Add API tests** that use Flask's test client: they send requests to the app built by your factory, with no server running. Like your other tests, they never touch your real database: every test starts from a fresh, empty in-memory database.
- **Tests never call Alpha Vantage.** The price source is replaced with a stand-in that each test controls, including one that has no price to give. Your tests run without an API key and without MySQL. They give the same result every time, in any order.
- For **every endpoint**:
  - at least one success test that checks **both** the status code **and** the JSON body.
  - a test for **each kind of refusal** the endpoint can give (not found, duplicate, a broken rule, an invalid body, no price available). Each checks the status code and the error body.
- A refusal test also checks that **nothing changed**. Because the API is stateless, check this by sending another request (for example, ask for the cash balance after a refused buy).
- Shared setup lives in fixtures. Each test checks one behavior and is named as a sentence about what the API promises.
- A test that would still pass if the code were wrong doesn't count. When grading, your code will be broken on purpose to see whether your tests notice.

**Carried over from Assignments 1 and 2.** Everything in the earlier "How your code must be built" sections still applies:
- a package run with `python -m`
- a virtual environment and a complete `requirements.txt` (now including Flask and pydantic)
- lowercase module names
- a custom error hierarchy
- services per business area
- a storage layer that alone talks to the database
- all-or-nothing operations
- no secrets committed
- logging configured once and written to a file
- readable code
- small, meaningful commits

The new interface doesn't excuse a regression in any of these.

## Bonus: a price cache (up to 5 extra points)

A cache is optional. Every summary and every trade costs a request against Alpha Vantage's small daily limit. For extra points, cache prices so that a ticker fetched a few minutes ago isn't fetched again. To earn the bonus:

- The cache lives in your one door to the supplier, so every part of the app benefits from it and nothing else changes.
- How long a price stays cached is a named setting in your code, with a comment explaining the trade-off you chose between fresh prices and saved requests.
- Failures are never cached: after a failed fetch, the next request tries the supplier again.
- Your tests stay independent. A price cached in one test never affects another, and your tests still pass in any order.

## Submission

1. Merge your Assignment 2 pull request into `main` first, so this pull request shows only the Assignment 3 changes.
2. Create a new feature branch from `main` for this assignment and do your work there.
3. Open a pull request from your branch into `main` with a short description of what it contains. **Do not merge it.**
4. Submit the pull request link on Teams by the deadline.

## How you'll be graded

| Area | Weight | What's assessed |
| --- | --- | --- |
| Features and the API contract | 25% | Every feature works through the API, rules are enforced, and the calculations are correct; nouns-and-verbs URLs, stateless requests, money as text, consistent status codes and error shape |
| Structure, validation, and error handling | 25% | A separate web area with blueprints and an app factory; no rules in routes; every body validated by pydantic; errors raised in the core and turned into status codes in one place; no internals leaked |
| Live prices and configuration | 10% | One door to the supplier, timeouts, every failure (including the 200 with bad news) handled, the key kept out of the code |
| Automated tests | 30% | API tests for every endpoint's success and refusals, checking status and body and that refusals change nothing; the price source replaced and no real database; updated service tests still pass; tests catch deliberately broken code |
| Readability, setup, and Git | 10% | Earlier practices kept; meaningful commit history and PR description |

**Bonus:** a price cache that meets the requirements in the bonus section above earns up to 5 extra points on this assignment.

**Late work:** there is no grace period. Work submitted up to two weeks after the deadline loses 20%; work submitted later than that loses 30%.

## Out of scope

There is no web page or other user interface; a client like Postman is enough to try your API. There is no authentication, no multiple users, and no deployment: the server runs on your own machine only. There are no new features beyond those listed above: no account-wide overview and no trade-history endpoint. You don't need to keep the command-line interface, or test it if you do, and your tests don't need to run against MySQL or the real Alpha Vantage. When the market is closed, the latest price Alpha Vantage gives is the trade price; you don't need to queue orders. As before, there are no withdrawals, fees, dividends, short selling, or multiple currencies.

## AI and collaboration

- **You may not use AI tools to write your code, and that includes your test code.** You *may*, and are encouraged to, use AI as a teacher: ask it to explain a concept (routes, status codes, validation, caching, the test client) or to help you understand an error message. Later you'll build software *with* AI agents. An agent will happily write a Flask API that works in a demo and gets the status codes, validation, and failure handling wrong. You can only catch that if you understand the fundamentals well enough to have written it yourself.
- You may discuss concepts and approaches with classmates out loud. You may not copy code, look at another student's repository or pull request, or share your solution. Submissions with suspiciously similar code will be reviewed.
