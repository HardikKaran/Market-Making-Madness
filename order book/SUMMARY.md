# Tier 1 Order-Book Matching Engine — Build Summary

Implements **Tier 1** of [`ORDER_BOOK_TIER1.md`](../ORDER_BOOK_TIER1.md): the matching
engine, cancel, fill reporting, and the market-data surface needed to get bots
trading against a single instrument's book.

**Status: complete, builds clean (g++ 13 / C++20, `-Wall -Wextra -Wpedantic`),
ASan/UBSan-clean. 134/134 unit checks pass. A bot connects and trades end-to-end.**

---

## Explain it to the team (plain English)

**What we built: a tiny stock exchange for one tradable thing.** Bots send in buy
and sell orders; our code stores them, matches buyers with sellers, and reports who
traded with whom. That's it.

### The core idea: an order book is two sorted queues

Imagine two lines of people:

- **Bids** — everyone who wants to *buy*, sorted with the **highest** price they'll
  pay at the front.
- **Asks** — everyone who wants to *sell*, sorted with the **lowest** price they'll
  accept at the front.

The front of each line is the **best price**. A trade happens when a new buyer is
willing to pay at least what the best seller is asking (or vice-versa) — they
"cross." We match at the price of the order that was *already resting* in the book
(the "maker" gets their price; the newcomer "taker" crosses to it).

Within the same price, it's **first-come-first-served** — whoever queued earliest
gets filled first ("price-time priority").

### The pieces, one line each

| Piece | In one sentence |
|-------|-----------------|
| `Order` | One buy/sell request: who, side, price, quantity, timestamp. |
| `PriceLevel` | The queue of orders all sitting at one price (a FIFO line). |
| `OrderPool` | A reusable pile of `Order` slots so we don't constantly ask the OS for memory. |
| `OrderBook` | The bids + asks for one instrument, and the matching logic. |
| `Trade` | "X shares changed hands at price P between maker M and taker T." |
| `ExecutionReport` | The personalised "you got filled" receipt sent to each bot. |
| `FillDispatcher` | Turns each trade into two receipts (one per side) and tracks positions. |
| `InstrumentRegistry` | Holds one `OrderBook` per instrument (one book per option). |
| `Gateway` (demo) | The front door bots talk to; stamps IDs/timestamps and routes orders. |
| `Participant` | The bot interface: gets market data + fill receipts, sends orders. |

### What happens when a bot sends an order (the whole flow)

1. A bot sends an order to the **Gateway** (bots never touch the book directly).
2. The Gateway stamps a unique **ID** and a **timestamp**, then hands it to the
   **OrderBook**.
3. The book tries to **match** it against the opposite side:
   - Crosses an existing order? → record a **Trade**, reduce both quantities.
   - Anything left over and it's a normal limit order? → it **rests** in the book,
     waiting for someone to trade with it later.
   - Leftover on an "immediate" (IOC) order? → thrown away (it only takes what's
     available right now).
4. Each **Trade** goes to the **FillDispatcher**, which sends a **receipt** to both
   the buyer and the seller and updates their running position (how long/short they
   are).
5. Bots can also **cancel** a resting order by its ID.

### Two things we were careful about (worth saying out loud)

- **Memory is conserved.** Every order slot we take from the pool eventually comes
  back — nothing leaks, nothing gets freed twice. We test this and run with leak
  detectors on, so we trust it.
- **It's deterministic.** Same inputs always produce the exact same trades. That's
  what lets us compare two strategies fairly (A/B testing) — any difference is the
  strategy, not random luck.

### How this connects to the Python side

The Python quoting engine is the "brain" that decides prices; this C++ code is the
"exchange" it trades on. The hand-off points already line up one-to-one
(`MarketSnapshot` ≈ Python's `BookTop`, our order requests ≈ their `Quote`), so we
can plug them together later without rewriting either side.

---

## How to run

```bash
cd "order book"
make test    # unit + smoke tests (ASan/UBSan)
make demo    # bot-connectivity demo (ASan/UBSan)
make all     # both
make clean
```

### Test results

```
134/134 checks passed
ALL TESTS PASSED
```

### Bot connectivity demo

A market-making bot and a liquidity-taking bot **connect to the gateway** and
trade through the full path `Participant → Gateway → OrderBook → FillDispatcher →
Participant`:

```
Participant 1 connected.
Participant 2 connected.

-- Maker posts a two-sided quote --
MakerBot 1 quoted  bid 5@100  /  ask 5@101
Book top: bid 5@100  ask 5@101

-- Taker lifts 3 of the offer --
TakerBot 2 lifting 3@101 (IOC)
MakerBot 1 filled SELL 3@101  [MAKER]  pos=-3
TakerBot 2 filled BUY 3@101  [TAKER]  pos=3

-- Maker cancels its residual ask --
MakerBot 1 cancel-ack id=2  ok=true

-- Results --
  [ok]   maker is short 3 after being lifted
  [ok]   taker is long 3 after lifting
  [ok]   dispatcher position book agrees
  [ok]   maker's ask residual was cancelled
  [ok]   maker's bid is still resting
  [ok]   book shows bid-only after the trade

BOT CONNECTED AND TRADED OK
```

This exercises the real seam: registration, market-data fan-out, order emission to
the gateway, price-time matching, maker/taker execution reports, and running
positions. The DES kernel and 25 msg/s token-bucket gateway are **not** built (out
of Tier 1 scope) — the demo's `Gateway` is a minimal synchronous stand-in for the
id/timestamp stamping (§8) and routing (§11.2) so the participant seam is testable.

---

## Files

| File | What it is |
|------|------------|
| [`order_book.hpp`](order_book.hpp) | `PriceLevel::unlink`/`pop_front` (§7.1); `Trade`, `Liquidity`, `ExecutionReport` (§7.2–7.3); the `OrderBook` class + the templated `match_against` matcher (§9) |
| [`order_book.cpp`](order_book.cpp) | `OrderPool` arena/free-list; `OrderBook::submit`/`cancel`/`rest`/`level_for_insert`; read-only surface |
| [`instrument_registry.hpp`](instrument_registry.hpp) | One `OrderBook` per `InstrumentId`, sharing one pool (§11.1) |
| [`fill_dispatcher.hpp`](fill_dispatcher.hpp) | One `Trade` → two `ExecutionReport`s; stamps liquidity flag, fee, running position (§11.4) |
| [`participant.hpp`](participant.hpp) | `Participant` interface + `MarketSnapshot`/`OrderRequest` (§11.5) |
| [`tests/test_order_book.cpp`](tests/test_order_book.cpp) | 14 unit/smoke tests, 134 assertions |
| [`demo/connect_demo.cpp`](demo/connect_demo.cpp) | Two bots connecting + trading end-to-end |
| [`Makefile`](Makefile) | Build + run, sanitizers on |

---

## Acceptance invariants (§13) — all verified by tests

| Invariant | Where |
|-----------|-------|
| **Conservation** — pool returns to baseline, no leaks/double-frees | `test_full_cross`, `test_ioc_*`, `test_cancel`, `test_conservation_mixed` + ASan leak detector |
| **Level invariant** — `total_qty == Σ qty_open`, `order_count == node count` after every mutation | `check_level_invariant` called throughout |
| **Price-time priority** — earliest `ts_accept` fills first | `test_fifo_priority_within_level` |
| **Trade price == maker's resting price**; `qty` ≤ both sides' open | every matching test |
| **IOC leaves nothing resting**; Limit remainder rests + is cancellable | `test_ioc_residual_discarded`, `test_taker_remainder_rests` |
| **Determinism** — identical scripts → identical trade tape | `test_determinism` |

Also tested: multi-level sweep, partial maker remainder rests, Market/FOK rejected,
cancel of head/middle/last-on-level/unknown id, and the end-to-end maker/taker
dispatch with correct liquidity flags + positions.

---

## Design notes & divergence from the pre-existing header

The previous `OrderBook` in `order_book.hpp` was a **declaration-only shell** (no
`.cpp` defined it, no tests referenced it) whose design conflicted with the spec's
**locked** decisions (§4). Those are design-decision clashes, not name clashes, so
they were resolved in favour of the locked decisions:

- **Owned pool → external `OrderPool&`.** §8 requires the gateway/kernel to
  allocate + stamp the `Order` *before* `submit`, so the pool must be shared. The
  `InstrumentRegistry` now owns the single shared pool.
- **`add_resting(const Order&)` (copy-in) → `submit(Order*)`** which takes pointer
  ownership per the §6 lifecycle rule.
- **Removed `modify()`** — locked decision #5: amend = cancel-replace, "the book
  needs no `amend()` method."
- **Kept** the harmless pre-existing read-only accessors (`best_bid/ask_level`,
  `volume_at` as an alias of the spec's `qty_at`, `level_count`, `find`).

> If a teammate was building against `add_resting`/`modify`, flag it — but nothing
> implemented or tested them, so this is the clean path to the spec.

---

## Deferred (Tier 2) — `// TODO(tier2):` hooks left in place

- Market & FOK matching (currently rejected at `submit`)
- Self-trade prevention (the `owner` hook in `match_against`)
- In-place amend / priority-preserving size-down
- Maker/taker fee schedule (`FillDispatcher::default_fee_model` is flat 0)
- The DES kernel, the 25 msg/s token-bucket gateway, latency instrumentation
- The C++ ↔ Python quoting-engine adapter. The seams already line up 1:1:
  `MarketSnapshot ↔ BookTop`, `OrderRequest ↔ Quote/HedgeOrder`,
  `ExecutionReport ↔ fill callbacks`.
