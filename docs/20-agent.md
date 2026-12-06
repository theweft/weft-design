# weft-agent: the Linux device and gateway agent (draft)

Everything that runs on a Linux device or gateway around `weft-verifier`. It builds on docs/07 §2 (privilege separation), docs/11 (time and persistence), docs/13 (roles), docs/15 (transport contract) and docs/16 (transport protocols).

## 1. Three processes

The network-facing code may prove who it is, but it never decides anything:

```
 network / USB ──► [ transport ]   unprivileged, sandboxed: Zenoh/MQTT/USB/registry I/O, document sync
                        │ raw bytes (documents, artifacts by digest)
                        ▼
                   [ decider ]     no network, no privileges: weft-verifier + persisted state
                        │ typed instructions: install(hash) · apply_config(hash) · start(app)
                        ▼
                   [ executor ]    privileged, tiny: re-checks hashes, activation gates,
                                   calls SWUpdate / Podman / systemd; nothing else
```

- A bug in the transport, which has the largest attack surface, gives an attacker an unprivileged, sandboxed process that cannot forge decisions.
- The decider has no network and no privileges. Its only input is bytes, and its only output is typed instructions.
- The executor parses no untrusted formats and accepts a fixed, small command set.
- Sandboxing uses what the OS already has: separate users, systemd hardening options, seccomp, Landlock, read-only file systems.
- **Decider ↔ executor IPC (decided 2026-10-22):** length-prefixed frames of deterministic CBOR (at most 1 MiB) over a Unix socket. Two requests only: `[0, component, hash, config]` and `[1, component, artifact]`; responses `[0]` or `[1, error]`. Access through the socket's permissions (`/run/weft` root:weft 0750, socket 0660). Peer credentials (SO_PEERCRED) are not checked yet: std's API is unstable and it would need a dependency; the directory permissions are the boundary for now.
- The plugin interface (adapters, OTA backends as separate processes) is still open (G10).

## 2. Repository layout (Cargo workspace)

| Crate | Contents | Process |
|---|---|---|
| `weft-transport` | The `Transport` trait (docs/15 §5) and adapters: sim (turmoil), file/USB, later Zenoh and MQTT | transport |
| `weft-sync` | Content-addressed document store; push plus anti-entropy pull; outbox per traffic class; dedupe and sequence numbers (docs/15 §3) | transport |
| `weft-decider` | Feeds documents to `weft-verifier::step`; atomic state persistence (docs/11); instructions to the executor; reported state and conflicts | decider |
| `weft-executor` | Fixed command set; hash re-check; activation gates (docs/08); calls to SWUpdate, bootc, Podman/Quadlet, systemd, config files | executor |
| `weft-agent` (binary) | Starts and sandboxes the three processes; node roles from config (endpoint, relay, uplink, proxy, docs/13) | supervisor |
| `tests/sim` | Deterministic turmoil simulations across all crates (docs/04, test layers) | – |

Outside the agent:

- `weft-verifier`: the trusted core, a dependency.
- `weft-cli`: signing and authoring tools. Private keys of operators never live on devices.
- The backend, industry adapters (Modbus, OPC UA) and plugins: separate apps and processes.
- MCUs: no processes. M1 runs the verifier directly; M2 uses `weft-directive` (docs/18).

## 3. Authentication

| What is authenticated | Where | How |
|---|---|---|
| **Documents**: who may change what | Decider, via `weft-verifier` | COSE signatures and the delegation chain to the tenant trust anchor. The only kind that grants authority |
| **Network peers**: who may connect | Transport, and the overlay | mTLS (TLS 1.3, raw public keys), Zenoh/MQTT ACLs generated from the policy, Nebula/WireGuard certificates (docs/06, docs/16) |
| **The device**: identity for reports and onboarding | Identity key in the TPM or secure element, used by the decider | Signs reported state, conflicts and audit records |
| **Operators**: who issues documents | Operator side: `weft-cli`, HSM, later passkeys | Their keys sign documents; devices only verify |
| **On-site technicians** | Signed documents at local priority (a key on a laptop or hardware token) | Logging in to a local UI is the app's concern; only signed documents change anything |
| **Apps on the device** | Local broker or router, and the agent | Identity from Unix socket peer credentials or a per-app key; pub/sub rights from manifest grants (docs/08) |
| **Remote access** | Overlay | Time-bounded, audited grants (docs/13 §5) |

**Two device keys, both in the TPM:**

- the **identity key**, used only by the decider, signs reports;
- the **transport key**, used only for TLS handshakes, is certified by the identity key.

A compromised transport process can hold connections open but cannot forge signed reports.

**Not designed yet:** onboarding (G1): enrolling the device key and installing the trust anchors. Candidate: FDO.

## 4. OTA flow

1. **Decide (decider):** the verifier turns deployment documents into `Install{component, digest}`. Version, priority, conflicts, rollback and withholding are all checked there.
2. **Fetch (transport):** the artifact is fetched **by digest** into a staging store, from the OCI registry, a peer, the gateway's cache or a USB stick. The digest is checked, so the source needs no trust.
3. **Install (executor):**
   - check the digest again;
   - wait for the activation gate (battery, machine idle, time window);
   - call the backend:

     | Profile | Backend |
     |---|---|
     | Yocto A/B | SWUpdate |
     | Image mode | bootc / OSTree |
     | Apps | Podman / Quadlet |
     | Config files | Atomic write (docs/11) |
     | MCUs behind the device (proxy role) | mcumgr plus a `weft-directive` (docs/18) |
4. **Confirm or roll back:**
   - a health check runs after the reboot or restart, then the update is confirmed (e.g. the A/B "boot OK" flag);
   - otherwise it rolls back automatically;
   - failed installs become an input to the verifier (device facts), so the same artifact is not retried forever.
5. **Report:** the new version and any conflicts, signed with the identity key.

The executor stays small because existing tools do the heavy lifting.

**Proposed (docs/24 §3.1):** backends are compiled into the executor behind Cargo features; separate privileged helpers would add an IPC without a gain. Third-party backends stay with the plugin interface (G10).

## 5. First milestone: the turmoil simulation

Built:

- `weft-transport` with only the sim adapter;
- `weft-sync`;
- `weft-decider` with an in-memory state store.

The executor is a stub that records instructions. Process separation, Zenoh, MQTT and the real executor come later.

**Simulation:**

- **Nodes:** a cloud issuer, a gateway (uplink), three devices and a malicious relay.
- **Documents enter:** from the cloud, on a device's "USB stick", and from a technician on site.
- **Faults:** random partitions, delay, reordering and duplicates. The malicious relay tampers with, replays and drops documents.
- **Seeds:** each one reproducible; CI runs a few hundred.

**Checks:**

1. **Convergence:** after healing, all nodes hold the same documents (SYS-032).
2. **Agreement:** devices with the same labels reach identical decisions (SYS-017).
3. **Safety:** no rejected document is applied; versions and the time floor never go backwards (SYS-005, SYS-012).
4. **Untrusted path:** the malicious relay can only delay decisions, never change them (SYS-021).

**Sync summary**, the first version: a hash of the sorted digest list, followed by the full list only when the hashes differ. The simulation shows whether something smarter is needed (docs/15 §8).

### Status and findings (2026-10-20)

Built in [weft-agent](https://github.com/theweft/weft-agent): `weft-transport` (contract and turmoil adapter), `weft-sync`, `weft-decider` and the node loop. The simulation passes 400 seeds. On its first runs it found two design flaws:

1. **Unverified documents spread.**
   - **Before:** every node stored and forwarded any well-formed document, including ones signed by unknown keys, so anyone could flood the fleet.
   - **Now:** arriving documents are *pending* until the decider verifies them; only verified documents are advertised, served and forwarded (AGT-003).
   - Shareable: accepted, superseded, ignored, and rejected for rollback, revocation, expiry or equivocation.
   - Quarantined for good: malformed, bad signature, wrong tenant.
   - Pending, local only: unknown signer, unauthorized.
2. **"Revoked" without a signature check.**
   - **Before:** weft-verifier reported `Revoked` for any document that *claimed* a revoked key id, and for delegations to revoked keys it reported `Unauthorized`.
   - **Now:** `Revoked` means "validly signed by a key that is now revoked". The verifier remembers revoked keys it can verify (revoked anchors, subjects of validly signed delegations); a forged claim is `BadSignature`, an unverifiable one `UnknownSigner` (VER-012).

### L1 agent (2026-10-22)

The `weft-agent` binary runs without weft networking:

- inbox directory → document store (written before deciding) → decider (state saved before acting, `FileStore`) → executor (config files, install hook) → `report.json`;
- decider and executor run as separate processes (`weft-agent decider` / `executor`) or together (`weft-agent run`); systemd units in weft-agent `dist/systemd/`.
- tested end to end in a NixOS VM with the shipped units, USB sticks and a real power cut (weft-agent `tests/vm/l1.nix`).
- **Hook contract:** hooks run with `/bin/sh -c`, get document values only as environment variables, run at least once, and must exit successfully only once their effect is durable.

### Network sync, the third process (2026-12-06)

`weft-agent sync` is the transport process of §1, the first L3 step:

- **Zenoh** (crate `weft-zenoh`, zenoh 1.10, TCP or TLS links, peer, client or router mode) carries the existing sync protocol (`weft-sync`, docs/15 §3.2): pushes, summaries and pulls on `weft/{tenant}/sync/all` and `weft/{tenant}/sync/to/{node}`.
- **Files, not a socket, between sync and decider.** Received documents go to a network inbox (`/var/lib/weft/net-inbox`, one file per digest, written atomically) that the decider scans like a USB stick (`--inbox`, now repeatable). The sync process learns from `report.json` (new field `shareable`) which documents verified, and only those are advertised, served and forwarded; quarantined ones are dropped. It reads the decider's document store but cannot write it. So the sync process holds no keys, parses no documents and decides nothing; a document a node's verifier rejects never spreads from it (AGT-031).
- **Sandbox** (`dist/systemd/weft-sync.service`): user `weft`, network allowed, read-only system and decider state, writable only the network inbox.
- **Tested:** two `SyncProcess`es over real Zenoh in `cargo test`; two NixOS VMs (`tests/vm/sync.nix`): a device without a stick converges from a gateway in about 6 s, stays on the old version while its link is down, catches up within 10 s once it is back, and never receives the forged document the gateway's decider rejected.
- **Authenticated peers (T5, 2026-12-06, AGT-032):** `--tls-ca/--tls-cert/--tls-key` make every link mutual TLS: both sides present a certificate from the tenant's (or site's) CA, a connecting node checks the name it dialled against the other's certificate, links close when a certificate expires, and any endpoint other than `tls/` is refused at start, so a typo cannot downgrade to plain TCP. Certificates come from the adopter's PKI for now; issuing them at enrollment is G1. In the VM test a third machine with a certificate from another CA receives nothing.
- **Reported state (2026-12-06, AGT-033):** the sync process publishes the decider's report on `weft/{tenant}/{node}/state/reported` when it changes and at least every minute; `--collect-reports DIR` stores the latest report per node (a gateway, site services). Subscribing needs a single-level wildcard (`weft/{tenant}/*/state/reported`, T1), now `KeyPattern` in `weft-transport`. Reports are unsigned and informational; until transport ACLs (T6) bind `weft/{tenant}/{node}/…` to that node's certificate, any authenticated node could publish under another node's name.
- **Not yet:** transport ACLs (T6: Zenoh's access control can match the certificate's common name), MQTT through Zenoh's bridge, artifacts over the network (still from directories).
- **Dependencies:** Zenoh brings five RustSec advisories (one vulnerability in LZ4 decompression, unreachable because weft-zenoh turns compression off; four unmaintained crates) and three licences beyond the allow list (MPL-2.0 `option-ext`, Apache-2.0 WITH LLVM-exception, CDLA-Permissive-2.0 `webpki-roots`), accepted per crate with reasons in weft-agent `deny.toml`. Its config parser needs a C cross compiler (`psm`), so the static device binary is built without `sync` until the Yocto recipe provides one.

## 6. Open points

- G10: the IPC to plugins (decider ↔ executor and sync ↔ decider are settled: §1, §5).
- G1: onboarding and key enrollment.
- How the executor packages its backends (§4): proposed in docs/24 §3.1.
- Health check definition per profile, and how long to wait before confirming: first proposal in docs/24 §3.6.
- Secrets delivery to apps (G4).
- Pure relays without a decider share everything they receive; real relays should run at least the verifier's signature checks.
- Delegations that are expired or no longer authorized stay pending on nodes that see them only later; whether they should travel is open.
- Inventory messages carry at most `max_batch` digests; large stores need ranged or Merkle summaries (docs/15 §8).
