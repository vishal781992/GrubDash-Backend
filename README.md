# GrubDash Backend

Node/Express REST API for dishes and orders. Part of a backend assessment — the goal was to debug it and make sure the endpoints dont break on bad input.

---

## What the ccodebase does?

there are two resources: dishes and orders. Dishes cant be deleted, orders can. Data is all in memory there is no database.

Routes in teh codebase:
- `GET/POST /dishes`
- `GET/PUT /dishes/:dishId`
- `GET/POST /orders`
- `GET/PUT/DELETE /orders/:orderId`

---

## Debugging

First thing I did was read the test files before looking at the actual code. I wanted to know what "correct code" looked like before trying to find whats wrong.

Then I traced each request through the middleware chain manually. Most of it was fine. The one thing that caught my eye was `priceIsValidNumber` in `dishes.controller.js`:

```js
if (price <= 0 || !Number.isInteger(price)) {
```

When `price` is `undefined`, `undefined <= 0` is `false` in JS — so the condition doesnt trigger and the request passes without processeing. I thought this was the bug. But then I noticed `bodyDataHas("price")` runs before this function in the chain, so a missing price never even reaches `priceIsValidNumber`. So its not actually broken, just a bit fragile looking.

Orders side was fine. `statusIsValid` handles missing/invalid status, `orderIsPending` blocks deletes on active orders, `orderIsNotDelivered` locks delivered orders from being changed.

---

## Design Decisions

Kept each validation as its own middleware function instead of putting everything in one big handler. `bodyDataHas`, `priceIsValidNumber`, `dishExists`. each does one thing. Made it easier to reuse across create and update without copy-pasting.

Data is stored in module-level arrays. Since Node caches module exports, the same array reference is shared everywhere in the app. Any push or splice persists until the server restarts. Its fine for this scale.

Dishes have no delete route. The router registers GET and PUT on `/:dishId`, then `.all(methodNotAllowed)` catches everything else. A DELETE returns 405.

For ID matching on updates — if the request body includes an `id` and it doesnt match the route param, thats a 400. But if `id` is missing or null or empty string, it just passes through. Seemed like the right call, clients should not be forced to send an id they already put in the URL.

---

## Trade-offs
In memory storage is the obvious one. No persistence, no concurrency safety. Two requests to POST at the same time could theoretically both read the array before either one of them writes. For this project, it's fine for something real, we will need a database.

Validation stops at the first error. A request that's missing both `name` and `price` only gets told about the `name` problem. I'm not entirely sure whether this is always the right thing to do; some APIs report all errors at once, but it keeps the middleware simple and the tests pass this way.

---

## Error and Edge Case Handling

Missing fields — `bodyDataHas` does a truthy check, so `""`, `null` and `undefined` all fail.

Invalid price — `priceIsValidNumber` rejects anything that's not a +ve integer. `"17"` fails because its a string. `0` fails because it's !> 0.

ID mismatches — Only errors if `id` is present and wrong. Falsy values pass through.

Delivered orders — Once an order's status is `"delivered"`, any PUT is blocked. There's no way to change it after that.

Delete guard — Can only delete an order if it's `"pending"`. Anything else returns 400.

404 vs 405 — Bad IDs return 404. Bad method on a good route returns 405. The `notFound` middleware at the bottom of `app.js` handles anything that didn't match a route.

---

## How GET /orders Works

```js
function list(req, res) {
  res.json({ data: orders });
}
```

it just returns the entire array. No filtering or pagination. Since the array is a shared module reference, any additions or deletions that have occurred throughout the session will immediately appear here. The test pushes two orders in the `beforeEach` and asserts both return because it is the same array object.

---

## If I Had More Time

I would probably add input sanitization: currently there's no check for stuff like extremely long strings or weird unicode in field values. Also, currently validation errors are reported one at a time. I would have probably look at collecting all errors and returning those at once. And to be honest, even in memory storage would probably be one of the first things i would think to replace with something like SQLite or Postgres even in a small project.

---

## Real-World Use

"The middleware chain pattern in this code is essentially the same as we would use in any Express-based production application." The big difference would be we wouldd replace the arrays with a real DB, and add auth middleware before the route handlers.

A realistic application of this code would be an application for food delivery, where the status of an order is pending, preparing, out for delivery, delivered, etc. The guards in this application, such as can't update delivered, can't delete non pending, are essentially the same type of business logic we would implement at the API layer in a real application before anything hits the DB.

---

## Process Log

| What | Notes |
|---|---|
| Read test files first | Wanted to understand expected behavior before touching code |
| Ran tests | Passed on first run |
| Looked at dishes controller | Spent a bit of time on `priceIsValidNumber` I thought it was a bug, turned out the upstream guard covers it |
| Looked at orders controller | Status validation and delete guard were already correct |
| Checked routers | `methodNotAllowed` wired correctly on both |
| Checked error handlers | Nothing surprising, both minimal and correct |
| Wrote this | |

---

## My Contributions

Went through every file — controllers, routers, error handlers, test files, data files. The `priceIsValidNumber` thing took a bit to work out because we have to look at the full middleware chain to understand why its not actually broken. Wrote all the analysis here myself.

---

## AI Disclosure

Used gemini to help structure the README in the actual md format foreasy reading. The code reading, tracing, and analysis is my own. AI did not write or change any application code.
