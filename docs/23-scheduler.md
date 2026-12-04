# Event scheduler: deterministic, loosely timed simulation (draft)

How several active parts of a simulated system (a test bench, MCU firmware, later QEMU and Renode)
share virtual time with the chip models, deterministically. Builds on the time-aware models
([04-decisions.md](04-decisions.md), "Time in the models") and the board simulation
([21-pins-and-nets.md](21-pins-and-nets.md)). Status: proposal; the first step (§7) is implemented
in weft-parts (unreleased), see §8.

## 1. What exists and what is missing

The models already have the transaction-level modelling (TLM-2.0) loosely timed shape: a caller
hands each transaction a timestamp (`advance(now)`), and `next_event()` says when a model changes
state on its own. `BoardSim::run_until` is a minimal scheduler: one caller, polling the earliest
`next_event()` of all buses.

Missing:

- **More than one active party.** A test bench and an MCU driver, or two MCUs on one bus, each
  have their own thread of control and their own idea of "now".
- **Waiting on a net.** Firmware sleeps until ALERT/RDY falls; today a test has to compute the
  model's event time and step to it.
- **Deterministic order.** Two things due at the same time must happen in the same order on every
  run and every machine.
- **A speed knob.** Synchronising at every transaction is exact but costs a context switch each;
  loosely timed simulation lets an initiator run ahead by a quantum.

## 2. Terms (from TLM-2.0)

| Term | Here |
|---|---|
| Target | A passive model: answers transactions, has `next_event()`. All of weft-parts' chip models. |
| Initiator | An active party with its own control flow: a test bench, an embedded-hal driver, firmware, later an external simulator. Issues transactions, waits for time or for net edges. |
| Global time | The scheduler's time: everything before it has happened. |
| Local time | An initiator's own time; never behind global time, at most one quantum ahead. |
| Quantum | How far an initiator may run ahead of global time before it must yield (temporal decoupling). |

## 3. Decisions (proposed)

### 3.1 Own small core in weft-parts, not NeXosim

The scheduler is about 400 lines on top of what the models already do (`advance`, `next_event`,
net settling), so it lives in `weft_parts::sim::sched` with no new dependency. NeXosim (Rust,
MIT OR Apache-2.0, <!--f:ext.nexosim_version-->v1.0.0<!--/f--> 2026-02, active as of 2026-12-04) was evaluated:

- it brings its own model shape (async methods connected by ports) and its own time type, so every
  weft model would need an adapter, and the I2C bus and net settling would be written twice;
- <!--f:ext.nexosim_dependencies-->about 23<!--/f--> dependencies against weft-parts' 3;
- it schedules events between its own models; coupling external simulators with lookahead (the
  later hub) is not what it is built for.

It stays the reference for the API (its `step_until`, same-time ordering, real-time mode) and a
candidate again if the hub grows into a general discrete-event simulator.

### 3.2 Initiators are threads that hand over a baton

Each initiator is a plain closure on its own OS thread, but **only one thread runs at a time**:
the scheduler hands the baton to the initiator whose event is earliest and waits until it hands
the baton back (a transaction it must synchronise for, a wait, or the end). This is SystemC's
`SC_THREAD` model.

- **Blocking code runs unchanged.** An embedded-hal driver calls `i2c.write()` and
  `delay.delay_ms()`; both block until the scheduler resumes it. So existing MCU drivers (and later
  firmware logic) run as initiators without being rewritten as state machines or async.
- **Deterministic** although threads are involved: the operating system never decides who runs
  next, the scheduler does, and it never runs two initiators at once.
- Not async: embedded-hal-async drivers would need an executor and the blocking ones would not run.
  A later async front end can sit on the same scheduler.

Cost: one thread handover (a few microseconds) per synchronisation. With a quantum (§3.4) most
transactions need none.

### 3.3 Order of events at the same time

The queue is ordered by `(time, kind, sequence number)`:

1. **Model events first**: the state a chip reaches at `t` (a finished conversion, a pin change)
   is visible to everyone who acts at `t`.
2. **Then initiators**, in the order they were scheduled (first in, first out).

Sequence numbers are assigned when an event is queued, so the order depends only on the
simulation, never on thread timing. The same inputs give the same trace; a test checks this.

### 3.4 Loosely timed: the quantum

- **Quantum <!--f:sim.sched_default_quantum-->0<!--/f--> (default): synchronised.** Before every transaction and every net access an
  initiator syncs (global time catches up with its local time, everything due earlier runs first).
  Exact causal order; the right default for tests.
- **Quantum q > 0: loosely timed.** Delays only move the initiator's local time; it yields when it
  is more than q ahead, when it waits for an edge, or at the end. Transactions run at once at the
  local time, as in TLM-2.0 `b_transport` with a time annotation. Models see time that is monotonic
  per bus (the bus starts a transfer no earlier than the previous one ended), but an event another
  initiator causes inside the window may be seen up to q late. Edges are stamped with the local
  time of whoever caused them, so the edge log is not sorted inside one quantum.

### 3.5 Time comes from the running context

Buses and the board take their time from a clock. Under the scheduler that clock is the time of
whoever runs now (the initiator's local time, or the event time while a model event is handled),
and a transfer no longer moves a shared clock forward: the bus reports when it is busy until, and
the initiator's local time moves there. The `VirtualClock` path (one caller, no scheduler) stays as
it is.

### 3.6 Waiting on nets

An initiator can wait for an edge (rising, falling, any) on a net, with an optional timeout. After
every settle the scheduler checks the new edges against the waiters and queues them at the edge's
time. Edges inside a transfer still appear at the transfer's end (21-pins-and-nets.md §10); that
limit stays until a transfer can be split at byte boundaries.

### 3.7 Not deadlock, but "nothing left to do"

`run_until(t)` returns when global time reaches `t` or the queue is empty. Initiators still
waiting (on an edge that never comes) are reported by name and what they wait for, not hung on.
A panicking initiator stops the run and the panic is re-raised in the caller with the
initiator's name.

## 4. API sketch

```rust
let mut sched = Scheduler::new(board_sim);         // takes the BoardSim
sched.set_quantum(Duration::ZERO);
sched.spawn("adc-reader", |cx| {
    cx.transfer("SDA", 0x48, &mut [Message::Write(&[0x01, 0x44, 0x80])])?;
    let t = cx.wait_edge("ALERT", Edge::Falling, Some(Duration::from_millis(20)));
    // embedded-hal: cx.i2c("SDA") implements I2c, cx implements DelayNs
    let mut adc = Ads1x1x::new_ads1115(cx.i2c("SDA"), TargetAddr::default());
    ...
});
sched.run_until(SimTime::from_nanos(50_000_000))?;  // Err: a panic, with the initiator's name
sched.trace();                                      // every scheduling decision, for determinism checks
```

## 5. Relation to the later tiers

- **weft-sim (in-guest, real time)** is unchanged: the hypervisor owns time there.
- **The CM5 twin hub** (04-decisions.md) is this scheduler with external initiators: an external
  simulator (QEMU with `-icount`, Renode) is an initiator whose quantum is its lookahead (about
  22 µs per I2C byte at 400 kHz), synchronised over a socket instead of a baton. The ordering and
  quantum rules above are the ones the hub needs; only the transport differs.

## 6. Requirements (proposed, weft-parts)

- **PRT-013 Deterministic scheduling:** same inputs, same trace; model events before initiators at
  equal times, then first in, first out.
- **PRT-014 Blocking initiators:** initiators are blocking code (embedded-hal `I2c` and `DelayNs`);
  only one runs at a time.
- **PRT-015 Quantum:** with quantum 0 every transaction is in global order; with q > 0 no
  initiator runs more than q ahead of global time.
- **PRT-016 Waiting on nets:** an initiator waiting on an edge resumes at the edge's time, or at
  its timeout; initiators still waiting at the end are reported.

## 7. Order

1. Scheduler core with initiators, model events, edge waits and a trace (quantum 0). Tests: two
   initiators on one bus, ALERT wait with the exact conversion time, an embedded-hal driver
   (`ads1x1x`) as an initiator, the same trace over repeated runs.
2. Quantum q > 0 and a benchmark of handovers per simulated second.
3. External initiators over a socket (the hub's transport), first with a scripted fake simulator.

## 8. Implemented (2026-12-04)

In weft-parts (`weft_parts::sim::Scheduler`, requirements PRT-013 to PRT-016, unreleased):

- `Scheduler::new` builds the `BoardSim` with a context clock; `spawn` adds an initiator;
  `run_until`, `trace`, `waiting`, `all_done`, `with_board`, `set_quantum`.
- `Cx`: `now`, `delay`, `transfer`, `drive`, `net`, `with_board`, `wait_edge` (rising, falling,
  any; optional timeout); `DelayNs`, and `Cx::i2c` as embedded-hal `I2c`.
- Tests on the HAT netlist: a wait resumes at the exact conversion end; a timeout ends exactly;
  model events before initiators at equal times; first in, first out; two initiators sharing the
  bus (EEPROM acknowledge polling and an ALERT wait) give the same trace over 11 runs; the
  `ads1x1x` driver runs unchanged as an initiator; a quantum of 1 ms cuts 101 handovers to about
  10; a panic stops the run with the initiator's name; waiting initiators are listed and their
  threads end when the scheduler is dropped.
- Not yet: external initiators (§7 step 3), a handover benchmark, SPI.
