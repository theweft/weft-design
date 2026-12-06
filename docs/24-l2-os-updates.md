# L2: OS updates with SWUpdate (draft)

The first L2 step: weft-agent installs signed operating system images on Yocto A/B devices through
SWUpdate, activates them behind gates, and confirms or rolls back after the reboot. Builds on the
L1 agent ([20-agent.md](20-agent.md) §4, §5), activation gates ([08-apps.md](08-apps.md)) and
persistence ([11-time-and-persistence.md](11-time-and-persistence.md)). Status: proposal,
2026-12-04; order step 1 implemented (§8). bootc and Podman follow behind the same interface (§3.1).

## 1. Where L1 stops

- `Install{component, artifact}` reaches the executor with a digest only. There is no artifact
  store: the `on_install` hook must find the bytes itself.
- Success means "the hook exited 0". Nothing follows the device through the reboot, so an update
  that boots but is broken is never noticed, and nothing rolls back.
- No activation gates: the hook activates whenever it likes.
- A failed install is reported but not fed back to the verifier, so it is decided again on every
  round (docs/08, "Gaps in weft-verifier" 3).

## 2. What L2 step 1 adds

1. A **content-addressed artifact store** the executor installs from.
2. An **install state machine** per component that survives power cuts and reboots.
3. An **SWUpdate backend** for A/B images.
4. **Activation gates** (first set) and the reboot.
5. **Health check, confirm or roll back** after the reboot, with the bootloader as the last line.
6. **Failed installs as device facts**, so the verifier stops choosing them.

## 3. Decisions (proposed)

### 3.1 Backends are compiled into the executor, behind Cargo features

Resolves the open point in 20-agent.md §4. The executor already is the privileged boundary; a
separate privileged helper per backend would add a second IPC and a second process to harden for
no gain. A device image builds only the backends it needs (`backend-swupdate`, later
`backend-bootc`, `backend-podman`). Third-party backends as separate processes stay with the plugin
interface (G10).

```rust
trait OsBackend {
    /// Writes the artifact to the inactive slot, without arming it. Returns once durable.
    fn install(&mut self, artifact: &Path) -> Result<(), String>;
    /// Arms the written slot for the next boot (at activation, after the gate).
    fn arm(&mut self) -> Result<(), String>;
    /// What the bootloader says: Idle | Pending (armed) | Testing | FellBack.
    fn boot_state(&self) -> Result<BootState, String>;
    /// Makes the running slot permanent / gives it up (the next boot falls back).
    fn confirm(&mut self) -> Result<(), ExecError>;
    fn reject(&mut self) -> Result<(), ExecError>;
}
```

Activation (gate, then reboot) is not part of the backend: gates and `systemctl reboot` are the
same for every A/B backend.

**Writing and arming are separate** (found while building the simulation, 2026-12-04). If the
install also armed the new slot, as `SWUpdate` does by default when `sw-description` sets the
bootloader variables, any power cut while the update waits for its gate would boot it, and the
gate would be bypassed (SYS-051). The `SWUpdate` backend therefore must not switch slots during
`install`; `arm` sets the bootloader variables afterwards. How to configure that in
`sw-description` is checked in the VM image (§6).

### 3.2 Artifact store

- `<state>/artifacts/sha256/<hex>`, written atomically (temp file, fsync, rename, fsync the
  directory: the L1 `write_atomic` discipline). The transport fills it; for offline devices the
  inbox gets an `artifacts/` directory next to the documents (USB stick).
- The digest is checked when the file enters the store **and again by the executor while it
  streams the file to the backend**, so a file changed in between is not installed.
- Garbage collection keeps the artifacts of the running and the staged state, nothing else.
- Size limit per artifact from local configuration. **Free space is checked before staging**: an
  artifact that does not fit fails the install with "not enough space to stage", reported like
  any other failure, instead of filling the disk.

### 3.3 Install state machine

One record per component in the executor's `FileStore`. **Every transition is saved before the
action it announces** (SYS-007):

```
 Staged ──► Installing ──► Installed ──(gate open)──► Activating ──(reboot)──► Testing
                │                                                                │
                └──► Failed (reported, device fact)          health ok ──► Confirmed
                                                              health bad ─► Rejected ──(reboot)──► RolledBack
```

| A power cut in | On restart |
|---|---|
| Installing | Install again from the start (SWUpdate writes the inactive slot only; idempotent) |
| Installed | Still the old slot (not armed): wait for the gate again |
| Activating, before arming | Boot state `Idle`: arm, reboot |
| Activating, after arming | The power cut was the reboot: the bootloader boots the new slot (`Testing`) |
| Testing | Health check again; the bootloader's boot counter limits how often |
| Testing, after confirming | Boot state `Idle`: `Confirmed` |
| Rejected (before the reboot) | Reject again, reboot |

The full table, including what the bootloader may report in each phase, is in weft-agent
`crates/weft-executor/src/os_update.rs`.

### 3.4 SWUpdate as a one-shot process, not through its IPC

The executor runs `swupdate -i <artifact> -k <public key> -e <selection>` and waits for it.

- **No C ABI coupling.** The daemon's IPC is a native C `struct` with a union (`ipc_message`),
  with no wire format specification; its encoding still changes (2026-12: an endianness fix).
  Reimplementing it in Rust would break silently; linking the LGPL-2.1 client library needs C in
  the executor.
- **Works with a stock Yocto build** (meta-swupdate); no daemon needs to run.
- Progress reporting (the daemon's progress socket) can come later; one-shot exit status is enough
  for the state machine.
- Baseline: SWUpdate <!--f:ext.swupdate_baseline-->2026.05.2<!--/f-->.

**Known limitation: the whole image is staged first.** A device needs free space for one image
beside its A/B slots. Streaming (no staged copy) is left for later, with the path already found:

- One-shot mode can stream: in 2026.05.2, `-i` opens the path and only calls sequential `read()`
  (`core/install_from_file.c`), so `swupdate -i /dev/stdin` fed through a pipe should work
  (read in the source, not yet tested). Internally one-shot mode is the daemon with a built-in
  client, so it must not run beside `swupdate.service`.
- Streaming means root SWUpdate parses bytes before weft's whole-file digest is known. To keep
  "only verified bytes reach a privileged parser", the deployment would pin a **chunk manifest**
  (SHA-256 per fixed-size chunk) and the executor would check each chunk before forwarding it,
  which also gives resumable and multi-source downloads.
- It needs a data path from the transport to the executor (a pipe's file descriptor over the
  socket), which does not exist yet.

Trigger: the first target device that cannot stage an image. The daemon IPC stays out either way;
a device that already runs `swupdate.service` would get a backend on SWUpdate's own client library.

**Two signatures, on purpose.** weft's signed deployment pins the `.swu` digest; SWUpdate checks its
own signed `sw-description` (`CONFIG_SIGNED_IMAGES`) with a key built into the image. A compromised
weft key alone cannot install an image the vendor did not sign, and vice versa. Development images
may turn SWUpdate's check off; production profiles require it.

**Provisioning and rotation** (decided 2026-12-06, closes §6). The image build installs SWUpdate's
verification material read-only in the root filesystem; weft never distributes or changes it.
Routing it through weft delegations or configuration was rejected: then a compromised weft
deployer key could replace the very check that is meant to be independent of weft. It is a CMS
**CA certificate**, not a bare public key: the build pipeline signs bundles with short-lived
signing certificates under the CA and rotates them freely; a new CA arrives inside an image that
the old chain signed, and the device verifies the next bundle with whatever CA its running slot
carries. The CA's private key stays offline. The executor refuses OS updates without the
certificate (`--swupdate-key`) unless it is started explicitly with `--swupdate-unsigned` for
development (AGT-027); the test image builds SWUpdate with only CMS enabled
(`CONFIG_SIGALG_CMS`, RSA off) and a test PKI (weft-yocto `scripts/make-test-pki`).

**Flags and the U-Boot contract** (implemented 2026-12-04, weft-agent `weft-executor::swupdate`).
`-m` (`--no-state-marker`) keeps SWUpdate from setting the update state; weft arms the slot itself.
The install marker (`-M` would turn it off) stays on. **A weft image's `sw-description` must not
switch slots** (no `bootenv` entry for the slot variable). The U-Boot environment carries
`weft_slot` (`a`/`b`), `ustate` and U-Boot's boot counter (`upgrade_available`, `bootcount`,
`bootlimit`). Arming sets `weft_slot`, `ustate=1`, `upgrade_available=1`, `bootcount=0` in one
`fw_setenv -s` write; the board's boot script turns `ustate=1` into `2` on the first boot, and its
`altbootcmd` switches back and sets `ustate=3`. Confirm clears the three; reject sets `bootcount`
to `bootlimit`. Free space comes from POSIX `df -Pk` (no `unsafe` `statvfs`, no new dependency).

**Slot selection.** The executor reads the running slot (from the bootloader or the kernel command
line, per configuration) and passes the matching `-e` selection for the other one
(`stable,copy2` when running from A), so the image is never written to the running slot.

**Lua and shell in images:** off by default (07-minimal-tcb.md §3); an image that needs a handler
outside the built-in set is a profile decision.

### 3.5 Activation gates, first set

Evaluated in the executor (08-apps.md), on the signed policy in the deployment document.
Decided 2026-12-06: the policy is an optional `activation` field of the deployment, a list of
alternatives (any one opens the gate), each a map naming its `gate`:
`[{gate: "window", from: 120, to: 240}, {gate: "no_inhibitors"}]` (minutes after midnight UTC;
`from > to` crosses midnight). No field: activate at once, as before. weft-verifier checks only
this shape (1 to 8 alternatives, names of at most 64 bytes, VER-029) and passes the policy,
unchanged, with `Install`; it never evaluates gates, so a new gate kind needs no verifier change.
The executor evaluates it (AGT-025); a gate it does not know, or with bad fields, never opens.
The same artifact with different policies from different issuers at the top priority is a
`DeploymentTie`. Considered and not taken: gates only in the device's local configuration
(simpler, but the deployer could not tell an urgent patch from a routine one, and it would not be
signed), and a separate signed policy document per component (timing without re-signing
deployments, but a second version stream, precedence rules between the two, and "why did it not
activate" spread over two documents). Deferred: a right for "activate immediately" (meaningless
while a missing field means "immediately"; it matters once sites can require gates), device
state and approval gates, and local limits that narrow the signed policy.

| Gate | L2 step 1 |
|---|---|
| Immediately | yes (default) |
| Time window (UTC) | yes |
| App veto | yes: systemd inhibitor locks (`shutdown` or `sleep` blockers via logind), as apps already use them |
| Device state (battery, idle) | later: needs a local device-state source |
| Approval (technician, user) | later |

An open gate leads to `Activating`, then `systemctl reboot`. Emergency override is an explicit
right in the policy (08-apps.md).

### 3.6 Health check, confirm, roll back

After the reboot the executor finds a component in `Activating` and asks the backend for the boot
state.

- `Testing`: run the health check, at most <!--f:agent.health_check_timeout-->5 min<!--/f-->:
  1. weft itself works: the decider starts and verifies its stored documents;
  2. the units the profile lists are `active` (`systemctl is-active`);
  3. an optional local health command (trusted configuration, like L1 hooks).
- All pass: `confirm` (SWUpdate's update state `ok`, boot counter cleared) → `Confirmed`.
- One fails or the time runs out: `reject` (state `failed`), reboot; the bootloader boots the old
  slot → `RolledBack`.
- **The bootloader is the last line.** When the new slot hangs before weft runs, nothing in user
  space can help: the hardware watchdog and the boot counter (`bootcount`/`bootlimit` in U-Boot,
  the equivalent in EFI Boot Guard) fall back on their own. weft only has to notice afterwards
  (boot state `Ok` on the old slot while the record says `Activating` or `Testing` →
  `RolledBack`).

SWUpdate keeps the update state in a bootloader variable (`ustate`: 0 ok, 1 installed, 2 testing,
3 failed). weft reads and writes it through the bootloader's own tool (`fw_printenv`/`fw_setenv`
from libubootenv, `bg_printenv`/`bg_setenv` for EFI Boot Guard), chosen in the configuration.

### 3.7 weft's state lives outside the slots

On an A/B device the root filesystem changes with every slot switch. The verifier state (its
anti-rollback marks), the executor's update record and the artifact store must therefore live on
a partition both slots share (`/data` in the test image), or a slot switch would reset the
anti-rollback marks and let an older signed deployment be replayed (SYS-013). Found while building
the test image (2026-12-04); the test image moves the state there with systemd drop-ins.

### 3.8 Failed installs stop being retried

Decided 2026-12-06, differently from this proposal: in the decider, not the verifier. Holding back
an authorized install is a liveness question; it can never let anything unauthorized in, so it
does not belong in the trusted core. `Install` names the deployment documents it comes from; when
the executor reports an install as failed for good (`Failed`, `RolledBack`), the decider keeps
those digests (persisted with what is installed) and does not hand the install over again while
it comes only from them. Any newer deployment document, even of the same artifact, is tried:
re-signing with a higher version is the explicit retry. Failures the next round may get past (a
closed gate, a missing artifact) are retried (AGT-026).

## 4. Testing

- **Simulation (turmoil, as for L1):** the state machine with a fake backend and fake bootloader;
  power cuts at every transition and inside every backend call; checks: never confirmed without a
  passing health check, never a reboot without an open gate, never stuck.
- **VM end to end** (decided 2026-12-04: `qemuriscv64` with U-Boot, not `qemux86-64` with EFI Boot
  Guard, so the bootloader contract and the CPU architecture match the PolarFire Disco Kit and one
  adapter suffices). Repository weft-yocto: layer `meta-weft`, Yocto 6.0 (wrynose) and meta-swupdate
  pinned by commit in a kas file, built in `kas-container`. The image boots OpenSBI → U-Boot →
  `boot.scr` → slot; a second disk labelled `weft-inbox` is the USB stick with a signed deployment
  and the `.swu`. A harness reads the serial console and kills QEMU for power cuts (a VM crash) and
  as the board's watchdog (QEMU's RISC-V machine has none that U-Boot arms). Scenarios: good,
  failing health check, hanging image, power cuts at random points. The L1 NixOS VM test stays
  for L1.
- **Hardware:** PolarFire SoC Discovery Kit (U-Boot, RISC-V) first; the CM5 dev kit second
  (Raspberry Pi's own `tryboot` A/B or U-Boot; to decide when we get there).

## 5. Requirements (proposed)

System (weft-design `requirements/system.sdoc`, Draft since 2026-12-04):

- **SYS-050 Updates fall back on their own:** an operating system update that does not pass its
  health check, or does not boot, shall leave the device running the previous version without
  outside help.
- **SYS-051 Activation is gated** (Active since 2026-12-06, §8.3): an update shall take effect (reboot, slot switch, restart) only
  when its signed activation policy allows it.

weft-agent (component): artifact store with double digest check; persisted install state machine;
SWUpdate backend; gates (time window, inhibitor locks); health check and confirm/reject; failed
installs as device facts.

## 6. Open questions

- The exact SWUpdate configuration for the update state on each bootloader (check in the VM image
  first): whether SWUpdate or the bootloader script sets `testing` on the first boot.
- ~~Who provisions SWUpdate's public key and how it is rotated~~: the image build, as a CA
  certificate (§3.4, decided 2026-12-06).
- Whether the health check should report to the transport (a "boot OK" message) before confirming.
- Delta updates (SWUpdate delta, zchunk) and link-aware transfers (12-case-study.md) are later.

## 7. Order

1. Artifact store and state machine with a fake backend, in the turmoil simulation.
2. SWUpdate backend and bootloader adapters; Yocto VM image with A/B; end-to-end test with real
   crashes.
3. ~~Gates (time window, inhibitor locks) and failed installs not retried~~ done 2026-12-06 (§8.2,
   VM scenarios §8.3).
4. PolarFire Disco Kit on real hardware: image and harness ready (§8.3); the runs need the board
   on the bench.

## 8. Implemented (2026-12-04)

Order step 1, in weft-agent's new `weft-executor` crate (requirements AGT-020 to AGT-022,
satisfying SYS-006, SYS-007 and the Draft SYS-050, SYS-051):

- `artifacts::ArtifactStore`: `<dir>/sha256-<hex>`, atomic writes, digest checked on the way in
  and again before use (a damaged file is removed), size limit, free-space check before writing
  (`FreeSpace` trait; the real `statvfs` implementation comes with step 2), `retain`.
- `os_update::OsUpdater`: the phases of §3.3 saved with the decider's checksummed `FileStore`,
  `resume` after every boot, `install` idempotent; an artifact that failed or was rolled back is
  refused. Backend trait `OsBackend` (`install`, `arm`, `boot_state`, `confirm`, `reject`) and
  `Host` (`reboot`, `health_check`). Activation has no gates yet (always open).
- Simulation (`tests/power_cuts.rs`, turmoil's filesystem): a fake backend and a fake U-Boot-style
  bootloader (update state, boot counter, limit 3) keep their state in files; one to three power
  cuts at random filesystem operations per run, 200 seeds per case. A good image always ends
  confirmed and running; an image failing its health check, or hanging before weft runs, always
  ends rolled back on the old image; nothing is confirmed without a passing health check; no run
  gets stuck. Deliberately broken variants are caught (confirming without the health check, not
  saving `Activating`, treating an unarmed slot as confirmed, saving `Confirmed` before the
  bootloader is told).
- Found while building it: writing and arming must be separate steps (§3.1).
- Then (same day): the `SWUpdate` backend and the U-Boot environment adapter (§3.4), tested with
  fake `swupdate`/`fw_printenv`/`fw_setenv` executables and U-Boot's boot-counter logic between
  reboots (AGT-023); free space from `df -Pk`.
- Then the executor wiring: `weft-agent`'s executor runs the OS component through `OsUpdater`
  (artifacts staged from the stick by digest, reboot and health check through systemd; health
  timeout <!--f:agent.health_check_timeout-->5 min<!--/f-->, enforced by the agent itself), resumes before serving and reports "rebooting into
  the new slot" to the decider (AGT-024). Static RISC-V device binary (`just device-binary`).

### 8.1 VM end to end (2026-12-05)

Order step 2 on `qemuriscv64` (weft-yocto, §4): OpenSBI → U-Boot → `boot.scr` → slot, SWUpdate
<!--f:ext.swupdate_baseline-->2026.05.2<!--/f--> in one-shot mode, the U-Boot environment in `uboot.env` on the boot partition, weft's
state on `/data`. All scenarios pass:

| Scenario | Boots | Outcome |
|---|---|---|
| good update | 2 | version 2 on slot b, confirmed |
| update failing its health check | 3 | rejected, U-Boot falls back to slot a, reported as rolled back |
| image hanging before systemd | 5 | 3 watchdog resets, boot counter exhausted, back on slot a, rolled back |
| power cuts, seeds 1, 2, 3 (3 cuts each) | 5 each | version 2 on slot b, confirmed |

The cuts landed in early boot, during decide/install on version 1, during the first boot of slot
b and after the confirmation; none hit the short window between writing and arming, which the
simulation covers. Each run is a fresh copy of the version 1 disk; the harness kills QEMU (a VM
crash) for power cuts and as the watchdog.

Found on the way, all fixed:

- `fw_setenv -s` takes `name=value` lines and silently skips anything else: the adapter wrote
  `name value`, nothing changed, and the device re-armed and rebooted in a loop. The adapter now
  reads every variable back after writing and fails on a mismatch.
- wic writes mount points only into the disk image's root filesystem, not into the `.ext4` an
  update installs: version 2 booted without `/uboot` and `/data`. Every image now writes the
  shared mounts into its own fstab, and the weft units refuse to start unless `/data` (and for
  the executor `/uboot`) is a mount point: an empty state on the root filesystem would forget the
  anti-rollback marks (§3.7).
- BusyBox in the image has no `timeout`: the health command exited 127 and a good image was rolled
  back. The deadline is enforced in Rust now.
- The test stick's mount gave up after 10 s while udev was still slow to label it; the mount now
  waits without a limit (it never blocks boot).

Not yet: streaming file I/O in the store, SWUpdate key provisioning (§6), hardware (step 4).

### 8.2 Gates and failed installs (2026-12-06)

Order step 3, across the three repositories:

- **weft-verifier** (VER-029): the optional `activation` field (§3.5), checked for shape and
  passed through; `Install` also lists its deployment documents' digests.
- **weft-cli** (CLI-006): `weft deploy --window 22:30-04:00 --when-not-inhibited` signs a policy;
  `weft check` shows it on documents and actions. Bad windows are refused before signing.
- **weft-agent**: the executor's `gates` module (AGT-025) opens a `window` on the system clock
  (closed while the clock reads before 2026, i.e. unset) and `no_inhibitors` on logind's
  `ListInhibitors` (block-mode locks on shutdown, through `busctl`). The OS updater's `Installed`
  phase is the waiting state: the slot is written but not armed, so a power cut or an unrelated
  reboot cannot boot it; the instruction reports "waiting for activation: <why>" and the next
  round checks again. Install hooks get the policy as `WEFT_ACTIVATION` (JSON) to honour. The
  decider holds back installs that failed for good (§3.8, AGT-026); the executor protocol gained
  the policy in install requests and a "failed for good" response.
- **Tests:** the power-cut simulation gained a gated update (an app holds an inhibitor lock for 1
  to 5 checks, power cuts at random, 200 seeds): the slot is never armed before the gate opens,
  and the update then completes; ignoring the gate in the updater makes it fail on the first
  seed. Unit tests cover windows across midnight, unknown time, unknown and malformed gates,
  logind's reply format, the executor with a closed gate (image written, slot not armed, no
  reboot) and a refused install reported as permanent, and the decider holding a failed install
  across a restart until a newer deployment arrives.

The VM scenarios followed the same day (§8.3).

### 8.3 Gate scenarios, removal, grants, streaming, Disco Kit preparation (2026-12-06)

**VM scenarios** (weft-yocto `tests/e2e.py`, same image and harness as §8.1). The signed
deployment carries the policy; the harness watches the device's report on the console:

| Scenario | Boots | Outcome |
|---|---|---|
| good update | 2 | version 2 on slot b, confirmed |
| closed window (opens 4 min after the stick is read) | 2 | reported "outside the window" and never armed while waiting; slot b only after the window opened, then confirmed |
| inhibitor lock (a test batch service holds a shutdown lock for 4 min) | 2 | reported "inhibited by weft test batch"; never armed while waiting; then updated and confirmed |
| update failing its health check, kept on the stick | 3 | rolled back, then held: not installed again for 90 s of watching |
| bundle signed under a foreign CA | 1 | SWUpdate refused it, failed for good, held; slot b never booted |
| regressions: failing health check, hanging image, 3 power cuts | 3, 5, 5 | as in §8.1 (rolled back; 3 watchdog resets then rolled back; confirmed on slot b) |

SYS-051 is Active.

**SWUpdate signatures in the test image.** SWUpdate is built with CMS only; the image carries a
test CA at `/etc/swupdate/ca.pem` and the executor requires it (§3.4, AGT-027). Found on the way:
SWUpdate checks the signer certificate's purpose and defaults to S/MIME (`emailProtection`); a
code-signing certificate fails with "unsuitable certificate purpose", the install failed for good
and the decider held it (correctly). The image sets `cert-purpose = "codeSigning"` in
`/etc/swupdate.cfg`; build pipelines must issue signing certificates with the purpose they set.

**weft-verifier 0.0.4** closes the two remaining gaps of 08-apps.md: permission grants (VER-030,
opaque strings covered by the signer's `grantable` patterns, intersected along delegations,
handed to install hooks as `WEFT_GRANTS`) and removal (VER-031, `absent: true` deployments give
`Remove`; the executor runs a remove hook, the OS component refuses for good). weft-cli 0.0.2
signs both (`weft deploy --grant`, `--absent`, `weft delegate --grantable`; CLI-007).

**Streaming artifact I/O.** The store hashes and writes artifacts in 64 KiB pieces
(`ArtifactStore::put_from`, `verify`); staging from the stick streams the file instead of reading
it into memory, and the double digest check (on the way in, before use) stays. A device needs RAM
for neither copy; it still needs disk for one staged image (streaming into SWUpdate stays as
described in §3.4).

**PolarFire Disco Kit (order step 4), prepared, not yet run.** weft-yocto `kas/mpfs-disco-kit.yml`
adds Microchip's BSP layer (meta-mchp, pinned by commit): the same A/B layout and U-Boot contract,
the kernel as a FIT image in each slot, the U-Boot environment in `uboot.env` on the boot
partition, U-Boot with the boot counter. `scripts/make-sd-image` adds a `weft-inbox` partition so
one SD card is both disk and stick; `tests/hw.py` reads the board's serial console and runs the
same scenarios, asking the person at the bench to pull the USB-C cable for power cuts (a real
power loss). The image builds (Microchip's kernel 6.18, U-Boot 2026.07) and was checked
offline: the SD card layout (boot, HSS payload, root A, root B, data), `boot.scr` with the A/B
contract, U-Boot with the boot counter and its environment in `uboot.env`, the FIT image and the
CA in the root filesystem, and the bundle's CMS signature and target partitions
(`mmcblk0p3`/`p4`). Not yet run on the board: flashing the SD card, the scenarios and the power
cuts need someone at the bench.

### 8.4 Streaming into SWUpdate, removal and grants end to end (2026-12-06)

- **Streaming tested.** With `--swupdate-stream` the executor pipes the verified bundle into
  `swupdate -i /dev/stdin` (the copy runs alongside SWUpdate; a SWUpdate that stops early reports
  its own error). The test image turns it on, so all eight VM scenarios of §8.1 and §8.3 ran
  through the pipe and passed: one-shot mode reads standard input as §3.4 expected. What is left
  for installs without a staged copy is the chunk manifest and the data path from the transport
  (§3.4).
- **Removal and grants through the hooks**, in weft-agent's NixOS VM test (`tests/vm/l1.nix`):
  an update deployed with grants reaches the install hook with `WEFT_GRANTS`, and an absent
  deployment runs the remove hook exactly once.
- **Apps** (Podman, docs/08) and **network sync** (Zenoh, docs/20 §5) followed the same day.
