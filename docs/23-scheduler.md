# Event scheduler: deterministic, loosely timed simulation (draft)

How several active parts of a simulated system (a test bench, MCU firmware, later QEMU and Renode)
share virtual time with the chip models, deterministically. Builds on the time-aware models
([04-decisions.md](04-decisions.md), "Time in the models") and the board simulation
([21-pins-and-nets.md](21-pins-and-nets.md)). Status: proposal; steps 1 and 3 of §7 are implemented
in weft-parts (unreleased), see §8 and §9.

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
- SPI (2026-12-05): `Cx::spi_transfer` and `Cx::spi` (embedded-hal `SpiDevice`), see docs/21
  §10. Handover benchmark: §8.1. External initiators: §9.

### 8.1 Handover benchmark (2026-12-05)

Order step 2. weft-parts `tests/handover.rs`, run with `just bench`.

| Workload | Handovers per simulated s | Wall µs per handover | Simulated s per wall s |
|---|---|---|---|
| Two initiators, only 1 µs delays (the baton alone) | 2,000,000 | 7.4 | 0.07 |
| `ads1x1x` polling single-shot conversions + a bench toggling LDAC every 1 ms, quantum 0 | 3,121 | 11 | 29 |
| the same, quantum 10 µs or 100 µs | 3,121 | 10 to 12 | 28 to 31 |
| the same, quantum 1 ms | 1,204 | 17 | 49 |
| the same, quantum 10 ms | 188 | 33 | 161 |
| External initiator over TCP (localhost), a `sync` every 1 µs | 1,000,050 | 42 per request | 0.02 |

- **A handover costs about 7 µs**: two OS thread switches through a mutex and condition
  variable. A firmware-like workload needs about 3,000 per simulated second and runs about 30
  times faster than real time; most of the wall time is the models and the driver, not the baton.
- **A quantum helps only above the transaction time.** An I2C transfer at 100 kHz takes about
  480 µs, and each one synchronises, so quanta of 10 and 100 µs change nothing; 1 ms halves the
  handovers, 10 ms cuts them to 6 %. The price is the lateness of §3.4.
- **An external round trip is about 42 µs** (TCP on localhost plus one handover), so an external
  simulator should sync per transaction or at the hub's `next` (§9.4), never per instruction.
- **Found by the benchmark:** with §9.4's same-time yield every `sync` cost two handovers; it now
  yields only when another initiator or a model is due at that very time (one per sync again).
- Not done: a faster baton (spinning, or running initiators as stackful coroutines on one
  thread). At 3,000 handovers per simulated second it is not the bottleneck.

Methodology: release build, the fastest of five runs per row (wall clock, `std::time::Instant`
around `run_until`); handovers are the scheduler trace's `run` entries; Intel Core i5-8350U
(4 cores, 8 threads, 1.7 GHz), Linux 7.3, other load on the machine (load average about 5), so
wall figures vary by about 20 % between runs; the counts are exact and checked by the test. The
HAT netlist with its ADS1115 at 0.5 V on AIN0 at the default 128 samples per second.

## 9. External initiators (2026-12-05)

Order step 3: another simulator joins a run as an initiator. Implemented in weft-parts
(`Scheduler::spawn_external`, module `sim::external`, requirement PRT-017).

### 9.1 Decisions (proposed)

- **One bridge initiator per external simulator.** `spawn_external(name, stream)` spawns an
  ordinary initiator whose body reads requests from the stream and performs them through `Cx`.
  The scheduler core is unchanged: ordering, quantum and edge waits are the rules of §3, so an
  external simulator and an in-process initiator doing the same see the same times (tested).
- **Any byte stream.** TCP, a Unix socket or a child's stdin/stdout; the caller connects it.
  A hanging simulator is the transport's business (a read timeout on the socket).
- **Text lines, versioned.** `hello 1 <name>` first; then request/reply, one at a time, each
  request carrying the simulator's time `t` in absolute nanoseconds, never going backwards. A QEMU
  plugin, a Renode C# peripheral and a Python script can all speak it, and a session log reads by
  eye. Binary framing can come with a measured need (§7 step 2); the socket round trip, not the
  parsing, will dominate.
- **Requests:** `sync <t>` (reached `t`, nothing happened; the reply names the earliest time
  anything else can change a net, see §9.4), `i2c <t> <bus> <addr> w<hex>|r<n>...`
  (Linux `i2c_msg` list; reply with the end time and the read bytes, or `nack`; a trailing `+`
  leaves the transfer open and an uppercase `W`/`R` continues the open message, for controllers
  that hand over one byte at a time, §9.6),
  `spi <t> <bus> <cs> w<hex>|r<n>|x<hex>|d<ns>... [+]` (a trailing `+` keeps the chip selected,
  so a transaction can come one byte per request, §9.5), `drive`, `net`,
  `watch`, `wait <t> <net> rising|falling|any [timeout]` (the sleeping MCU: resumes at the edge or
  timeout, exactly), `bye <t>`.
- **Lookahead is the external simulator's.** It decides how far it runs between requests; with
  quantum `q` the hub lets it run `q` ahead of global time without handing over (§3.4). The
  `hello` reply says `q`. For I2C at 400 kHz a byte is about 22 µs, the natural lookahead
  (docs/04); a firmware that only talks I2C can sync once per transaction.
- **Watched nets are delivered by simulated time.** Before every reply the hub sends
  `event <at> <net> <state>` for changes of watched nets that are after the `watch` and not later
  than the reply's time, ordered by time. Found while testing: with a quantum another initiator
  can make a change at 5 ms before the external simulator, at 0 ms, even watches; ordering by when
  changes were recorded lost it, and sending it at once would tell the simulator its future. Now
  it is held until the simulator's time reaches it, so events are late by up to `q`, never early.
- **Failures stop the run.** Bad syntax, time going backwards, an unknown net or bus, or the
  stream closing before `bye` (a crashed simulator) get `err <message>` where the stream still
  works and end the run with `RunError::External { initiator, message }`: a co-simulation that
  silently loses a party gives wrong results.

### 9.2 Tests

A scripted fake simulator on a real TCP socket, next to the HAT's chip models: an EEPROM write,
its read-back after the write cycle, the ADS1115 comparator setup and an ALERT wait give exactly
the times of the same steps as an in-process initiator; a `nack` from an absent address; watched
edges before the reply in time order, with quantum 0 and with an 8 ms quantum (one sync late,
original times); changes made ahead of time held until due; the same session gives the same trace
over six runs; a backwards time, a wrong protocol version, an unknown net and a disconnect each
stop the run with the initiator's name.

### 9.3 Renode (2026-12-05)

The first real external simulator, in weft-parts `cosim/renode` (`just cosim`, CI job `cosim`):

- **Peripheral** `WeftHubI2C` (in `WeftHub.cs`), loaded into Renode 1.17.0 at run time: one instance per chip
  address on the emulated controller (`adc: Weft.WeftHubI2C @ i2c1 0x48`), all sharing one
  connection. Writes are collected and sent with the following read as one combined transfer
  (repeated start), or alone at the stop.
- **Time:** each request carries the CPU's exact virtual time (`cpu.SyncTime()`, then the
  machine's elapsed virtual time, nanosecond resolution). After the transfer the CPU skips the
  bus time the hub reports (`SkipTime`), as it would wait polling a real controller; so a busy
  bit polled in firmware clears after the model's real conversion time.
- **Firmware** (Rust, STM32F746 as Renode's `stm32f746.repl`): a small driver for the STM32 "v2"
  I2C controller under the off-the-shelf `eeprom24x` and `ads1x1x` crates, the same drivers the
  native tests use. It writes and reads back an EEPROM page with a 6 ms delay in between, then
  takes an ADC single-shot reading by polling the busy bit, and prints the results on USART1.
- **Result:** EEPROM `aabbccdd` back, ADC 8000 (0.5 V at ±2.048 V) after 17 polls. On the hub
  clock the read-back starts exactly 6 ms after the write's 650 µs, and the polls span the
  conversion (about 7.7 ms at 128 samples per second). Three runs give identical sessions apart
  from the final `bye`, which comes when the test quits Renode in wall-clock time.
- **Found on the way:** a lazily evaluated request list in the peripheral dropped the register
  pointer before every read, so the ADC's config read as "busy" forever. The session log the test
  writes (`target/tmp/weft-cosim/session.log`) showed it at once.
- **Limits of Renode's I2C interface:** a peripheral cannot refuse a byte, so the hub's NACK does
  not reach the firmware (logged; reads return 0xff) and the firmware waits out the EEPROM write
  cycle instead of acknowledge polling; transfer boundaries are what the controller model passes
  (whole transfers on the STM32 "v2" controller, not on every controller model).

### 9.4 Pins and interrupts (2026-12-05)

The MCU's pins on the board's nets, both ways, in the same Renode test:

- **Peripheral** `WeftHubNet` joins one pin to one net. As an input it watches the net and drives
  a GPIO line into a port pin (ALERT/RDY to PA0, so the firmware takes it through SYSCFG, EXTI and
  the NVIC); as an output (push-pull or open drain) it turns the port's line into `drive`
  requests (PB0 to EEPROM_WP).
- **Edges at their own time.** Events only travel with replies, and a firmware asleep in WFI
  sends nothing. So with input nets the peripheral keeps a Renode timer that syncs with the hub,
  and the hub's `sync` reply names `next`: the earliest time anything else can change a net, a
  model changing state on its own (an ADC conversion ending) or another initiator resuming
  (after a delay or at a wait's timeout; one waiting for an edge without timeout can only react
  to such a change). With quantum zero a `sync` also lets the initiators due at its time run
  first, and the peripheral syncs right after each of its own transfers and drives, so a
  reaction at the same nanosecond is heard too. The timer fires at `next`: every edge reaches
  the pin at its exact time, this is conservative lookahead in the Chandy–Misra–Bryant sense
  with the hub computing the bound. `syncPeriod` (100 µs) is only the longest gap between syncs;
  it matters with a hub quantum, where `next` can lie behind the simulator (§3.4). `watch`
  answers with the net's full name and its level.
- **Firmware:** with WP driven high the EEPROM acknowledges a page write and keeps its data;
  then the ADC's ALERT/RDY serves as conversion-ready, and the firmware sleeps in WFI between
  reads of A1 until the pin falls.
- **Result:** WP protects (`aabbccdd` kept); ADC 16000 (1.0 V) after two interrupts. An
  in-process probe pulsing ALERT at 8.4 and 8.5 ms is heard by Renode with syncs at exactly those
  times. On the hub
  clock both ALERT falls are conversion ends, and the firmware's next bus use is at the same
  nanosecond: Renode charges no virtual time for the interrupt entry and the few instructions
  before the access. The sessions of three runs are byte-identical up to the end of the
  firmware; only the number of idle syncs before the test quits Renode differs.
- **Found on the way**, each by reading the session log:
  - `ads1x1x` 0.3.0 `use_alert_rdy_pin_as_ready` turns the comparator queue on only when it is
    on already, so from power-up ALERT/RDY stays high-impedance (upstream issue #36, fix in
    PR #37, open). The model kept the pin floating as the datasheet says, and the firmware slept
    forever. Workaround: set the queue first.
  - The same driver writes its cached config, start bit included, on every setting change, so
    configuring the pin starts a conversion. The interrupt then marks that conversion's end, not
    the one the firmware asked for. Firmware has to read, and sleep again while the driver
    blocks.
  - Renode's `stm32f746.repl` connects timer inputs to port pins at its end, and a later
    connection of a pin replaces the earlier one: PA0 to PA3, PA5 to PA11, PA15 and most of
    port B lose their SYSCFG and EXTI route, so no edge on them interrupts. The test's platform
    restores PA0's route next to its timers.
  - Renode's reset at start clears the port's lines behind a GPIO set while the platform is built;
    the first change then is no edge. The peripheral sets the starting level once the machine
    runs, and again after every reset.
  - Calling `cpu.SyncTime()` from inside the timer's handler stalls the emulation; the timer's
    own firing time is exact anyway.
  - Renode does not dispose peripherals registered at `none`, so the session now ends (`bye`)
    when the machine is disposed.
- **Limit:** a GPIO line carries a level, not the pin's mode, so an output net follows the pin
  from reset, while the MCU still has it as an input (WP is driven low at 0, which its pull-down
  does anyway).

### 9.5 SPI from Renode (2026-12-05)

- **Peripheral** `WeftHubSPI` on Renode's STM32 SPI controller, selecting the chip on one net.
  Renode's STM32 SPI model hands over one byte at a time and never ends a frame, so the peripheral
  takes the chip select from the firmware's GPIO pin (PA4): each byte is one `spi ... x<byte> +`
  request, and the pin's rise releases the chip on the hub. The CPU skips each byte's 8 µs.
- **Firmware:** a small polled driver for the STM32 SPI controller as embedded-hal `SpiDevice`,
  under the `eeprom25aa02e48` crate: the EUI-48, a page write, the write cycle as a 6 ms delay,
  the read-back. The board is the HAT with a 25AA02E48 added (`tests/fixtures/hat_spi.net`).
- **Result:** EUI-48 `0004a3123456` and the page back; the model holds the page and counted one
  write cycle; 25 requests (21 bytes and 4 releases), bytes 8 µs apart on the hub clock. A round
  trip per byte costs about 42 µs of wall time (§8.1), fine for configuration traffic, slow for a
  flash image.

### 9.6 The CM5 twin's first step: Linux in QEMU (2026-12-06)

Superseded the same day by §9.7, which runs on the BCM2712 with RP1; kept for the record.

The direction of docs/04 (QEMU on TCG with `-icount`, low-speed controllers forwarded to the hub)
on the closest machine QEMU has: `raspi4b`, the BCM2711 of the CM4. No QEMU models the CM5's
BCM2712 (the out-of-tree `raspi5b` in [09-prior-art.md](09-prior-art.md) is the next candidate),
and the CM5's I2C sits in RP1, which nobody models yet. weft-parts `cosim/qemu`, `just twin` in
`nix develop .#twin`:

- **QEMU device** `weft-hub-i2c` (`cosim/qemu/weft_hub_i2c.c`, added to QEMU 11.1.2 by the flake,
  aarch64 system emulation only): an I2C target per chip address on the BSC1 controller (the
  40-pin header's bus), all sharing one connection. QEMU's I2C target interface hands over one
  event at a time (start, byte, stop), so each is one request on an open transfer; the hub's I2C
  got open transfers for it (`+`, `W`/`R`), which also lets byte-wise Renode controllers forward
  NACKs later.
- **Deterministic:** the device sends QEMU's virtual clock and blocks the vCPU until the hub
  answers; with `-icount shift=0,sleep=off` virtual time is the instruction count, and an idle
  guest jumps to its next timer. Asynchronous transports (vhost-user, virtio-serial) were
  rejected: the guest idles while waiting and its clock jumps by a wall-clock-dependent amount.
  Three runs give byte-identical sessions (202 lines, nanosecond times); only the `bye` differs,
  sent when the test quits QEMU.
- **Guest:** the stock NixOS aarch64 kernel (6.18) with its `i2c-bcm2835`, `at24` and
  `ti-ads1015` modules, the CM4 IO board device tree with I2C1 enabled and the blocks QEMU's
  raspi4b lacks disabled (display pipeline, HDMI with its DDC buses and the always-on interrupt
  controller, V3D, XHCI: probing them aborts the kernel), and a small static Rust `/init` that
  declares the chips through `new_device`, writes and reads back an EEPROM page through the at24
  sysfs file and reads the ADC through IIO.
- **Result:** EEPROM `aabbccdd`, ADC 8000; boot to result in about 11 s of wall time (1.6 s of
  guest time). The at24 driver polls the write cycle: the hub NACKed its address 4 times until
  the 5 ms after the write's stop, which Renode's I2C interface could not show (§9.3).
- **Limits:** QEMU's controllers finish a transfer at once, so the bus time exists only on the
  hub's clock (the next request starts no earlier than the last transfer's end); QEMU's BCM2835
  I2C model ends every message with a stop (no repeated start); no SPI or GPIO forwarding yet; no
  CI job, because CI would build QEMU (about 25 minutes) on every run.

### 9.7 The CM5 twin on the BCM2712 with RP1 (2026-12-06)

The CM5's own chips: the Raspberry Pi OS kernel for the BCM2712 and its stock drivers, through
RP1, against the hub's chip models. weft-parts `cosim/qemu`, `just twin` in `nix develop .#twin`.

- **SoC:** the out-of-tree `raspi5b` machine (hatter6822/rpi5_machine, GPL-2.0, pinned commit;
  [09-prior-art.md](09-prior-art.md)) on QEMU 11.1.2: its patch series and new files, minus a
  backport 11.1.2 already has and its tests and documentation, which do not apply to 11.1.2.
  It models the BCM2712 with its three PCIe root complexes and the MIP MSI controllers, and starts
  PCIe2 as the firmware leaves it. The firmware's CM5 IO board tree boots on it (the machine
  writes its own model name, "Raspberry Pi 5 Model B", into the tree).
- **RP1** (`cosim/qemu/rp1.c`, `rp1_gpio.c`, written from the Raspberry Pi kernel's drivers and
  device tree, rpi-6.18.y): a PCIe endpoint behind PCIe2 (1de4:0001, revision 2, 61 MSI-X
  vectors; BAR1 the 4 MiB peripheral window at PCI address 0, BAR2 the shared SRAM). Inside:
  SYSINFO (chip ID 0x20001927), a clocks register file whose PLLs lock, the `MSIX_CFG` interrupt
  block (enable, level acknowledge), I2C0 to I2C6 (QEMU's own `designware-i2c`), SPI0 to SPI8 (a
  new DesignWare APB SSI model, `dw_apb_ssi.c`; QEMU has none), and GPIO with IO_BANK, SYS_RIO and
  PADS (function select, overrides, edge and level events, the bank interrupts). The rest
  (Ethernet, USB, DMA, UARTs, PIO, video) reads as zero and is disabled in the guest's tree. Not
  checked against silicon: values the drivers do not reveal (FIFO depths, reset values, unused
  status bits) are guesses, marked in the code, to check on a CM5.
- **Bridges to the hub**, one connection: `weft-hub-i2c` per address on an RP1 I2C bus;
  `weft-hub-spi` per chip select on an RP1 SPI bus, its chip select an RP1 pin (the kernel drives
  SPI0's chip selects as GPIOs), each byte a request on a held transaction (`x<byte> +`), released
  when chip select rises; `weft-hub-gpio` joins RP1 pins to nets: a pin's drive becomes `drive`,
  the net comes back through `watch`. While anything is watched, the connection syncs at the
  hub's next-change hint (§9.4) with a timer on the virtual clock, so an edge reaches the pin at
  its own time.
- **Guest:** Raspberry Pi OS's kernel (6.18.50-v8-16k+, from a pinned firmware release, the same
  file rpi5_machine tests with), its modules for the tested drivers, the firmware's
  `bcm2712-rpi-cm5-cm5io.dtb` with an overlay that puts the test HAT on the 40-pin header (I2C1:
  24LC32A with WP on GPIO 17, ADS1115 with ALERT/RDY on GPIO 4 as a falling-edge interrupt; SPI0:
  25AA02E48 on chip select 0; LDAC on GPIO 27), and a static Rust `/init`.
- **What runs**, all stock drivers: `at24` writes and reads back a page over the DesignWare I2C
  driver, driving WP low for the write and polling the write cycle (4 NACKs); `ti-ads1015` reads
  8000 and reports three threshold events, each an ALERT edge through RP1's GPIO interrupt, RP1's
  MSI-X, the MIP and the GIC; `at25` reads the EUI-48 (`0004a3123456`) and writes four bytes over
  the DesignWare SPI driver; the GPIO character device toggles LDAC. The test checks the session
  with the hub: WP low before the write and high after, LDAC high, low, high, and each ALERT edge
  followed by the handler's I2C read of the conversion register: 7.9, 7.9 and 11.6 µs (guest time,
  instructions at 1 ns each).
- **Met a kernel bug:** since "eeprom: at25: convert to spi-mem API" (Linux 6.17, still so in
  mainline), `at25_wait_ready` passes `read_poll_timeout` `false, USEC_PER_MSEC, USEC_PER_MSEC *
  EE_TIMEOUT` where sleep, timeout and sleep-before-read belong: it polls without sleeping and
  gives up after 1 ms, inside the EEPROM's write cycle (5 ms at most). The write reports
  `ETIMEDOUT` though the data arrives; the twin records exactly that (`spi_write=timeout`, then the
  read-back after the cycle). Already known: "eeprom: at25: fix read_poll_timeout argument order"
  (Markus Breitenberger, 2026-08-26, tested on an M95512W), not applied as of 2026-12-06; once the
  Raspberry Pi kernel has it, the twin's expected `spi_write=timeout` becomes `ok`.
- **Deterministic:** besides `-icount shift=0,sleep=off`, QEMU's guest randomness has a fixed
  seed (`-seed`: the KASLR and RNG seeds raspi5b puts in the tree, the RNG200), the firmware's
  real-time clock a fixed base on the virtual clock (`-rtc base=...,clock=vm`), and the guest
  powers off when done instead of the test quitting QEMU at a wall-clock moment. The test runs
  the twin twice and compares the sessions with the hub, to the nanosecond (1 567 lines).
- **Cost:** 7 to 9 s of wall time per run (2.4 s of guest time); `just twin` with its two runs
  takes about 28 s. The patched QEMU builds in about 12 minutes with Nix on 4 cores; its closure
  (139 MiB) is cached in CI under a key made of the flake, its lock and the QEMU sources, so it
  is built only when one of those changes (weft-parts job `twin`).
- **Method:** times are the hub's simulated nanoseconds from the session log (`target/tmp/
  weft-twin/session.log`): the ALERT latency is the time of the hub's `event ... /ALERT low` line
  to the next I2C request to 0x48; wall times are single runs on the development machine (Intel
  Core i5-8350U, 4 cores, release QEMU, debug test binary).
- **Limits:** QEMU's controllers finish at once, so bus time exists only on the hub's clock; pins
  driven by I2C and SPI functions are not routed through the pin model (their controllers reach
  the targets on QEMU buses); RP1's UARTs, PWM, Ethernet and USB are not modelled; RP1 and the
  board model's values unverified until a CM5 is at hand.

### 9.8 Not yet

- The checks against a real CM5: register values RP1's model guessed, the same test on the
  hardware with the HAT (same session, real times).
- RP1's UARTs (PL011, QEMU has them) and the HAT's UART; Ethernet and USB if a test needs them;
  a Remote Port adapter if QEMU's upstream series lands.
- UART, SPI and CAN requests (the interface table in docs/21).
- Several external simulators synchronising with each other only through the hub works by
  construction (each is an initiator), but is not tested with two processes yet.
