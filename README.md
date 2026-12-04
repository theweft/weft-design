<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://theweft.org/brand/lockup-horizontal-dark.svg">
    <img src="https://theweft.org/brand/lockup-horizontal-light.svg" alt="weft" height="64">
  </picture>
</h1>

**Weave existing open tools into one end-to-end embedded fleet platform.**

weft is an integration project, not a rewrite. It aims to cover the full path of an
embedded device fleet:

- **Lifecycle**: provisioning, identity, OTA updates (OS, firmware, apps), rollbacks, decommissioning.
- **Workloads & config**: container-based app deployment and declarative configuration (desired vs. reported state).
- **Communication**: publish/subscribe messaging between devices and cloud (telemetry up, commands/actions down).
- **Ingestion**: routing, storing and processing what the fleet produces.
- **Operations**: observability, remote access, inventory, rollout control.

> [!IMPORTANT]
> **weft is built heavily with AI.** Most of the text, code and artwork in the weft repositories
> is written by an AI coding assistant ([Claude Code](https://claude.com/claude-code)), directed
> and reviewed by one human maintainer, who makes the decisions. Commits with substantial AI
> output carry a `Co-Authored-By: Claude` trailer. More in [How weft is made](#how-weft-is-made).

## Core principle: every layer is swappable

Each layer sits behind a *seam*: a well-defined contract, preferably an existing open standard
(OCI, MQTT/Sparkplug, CloudEvents, OpenTelemetry, TUF/Uptane, ...). If a user already has a
solution for a layer (e.g. their own MQTT broker, Mender, or a Kafka-based pipeline), they plug
it in at the seam instead of adopting ours.

## Core principle: offline by design, cloud optional

Everything (provisioning, updates, config, workloads, messaging, data collection) must work with
no cloud and no internet. The cloud is just one optional place to run the control plane:

- The **same backend** can run in the cloud, on-prem, on a laptop, on a gateway, or on the device itself.
- Updates and config can travel as **signed offline bundles** (USB stick, local file share, service laptop).
- Devices keep working **autonomously** when disconnected, and reconcile when a control plane is reachable again.

## Core principle: topology-flexible communication

Pub/sub works peer-to-peer, via other peers or gateways, or directly to the cloud, with the same
application API. The topology is configuration, not code.

## Adoption levels

weft can be adopted step by step. Only the adoption contract is mandatory: signed documents, the verifier on (or for) each device, and a small executor. See [docs/14-core-features-and-gaps.md](docs/14-core-features-and-gaps.md) §2.

| Level | Adds | Typical adopter |
|---|---|---|
| **L1 Trust** | Signed config and deployments, `weft-verifier`, executor. Your own OTA tool and messaging stay | Device maker with an existing update stack |
| **L2 Lifecycle** | weft OTA profiles, apps, activation gates | Gateway or embedded Linux product |
| **L3 Connected** | weft pub/sub, node roles, overlay, access policy | Multi-device sites, mixed topologies |
| **L4 Full** | Ingestion, industry adapters, fleet read model | End-to-end fleet operator |

## Name

*weft* is the thread that runs across a loom and ties all the fixed threads into one fabric.
weft does the same with existing tools: it weaves them into one platform without replacing them.

- Website: [theweft.org](https://theweft.org) (also theweft.dev, weftfleet.org, weftfleet.dev, weftfleet.com)
- Crates: `weft-*`; role nouns for components that act (`weft-verifier`, `weft-executor`, `weft-agent`), artifact nouns for formats (`weft-envelope`, `weft-directive`); the operator tool is `weft-cli` (command `weft`)

## Facts

Key values (limits, device requirements, defaults, dates, estimates) live in one place: [facts.toml](facts.toml), rendered as [FACTS.md](FACTS.md). Docs show them through inline markers, and `just check` verifies that docs and the code in sibling repositories (e.g. `weft-verifier` constants) agree with it. To change a value, change `facts.toml` and the markers, then run `just facts-index` and `just check`.

## Requirements

System requirements are in [requirements/system.sdoc](requirements/system.sdoc) (StrictDoc). Component requirements in other repositories (e.g. `weft-verifier/requirements/`) refine them with `SATISFIES` and are traced to code and tests there. `just check` verifies the links across repositories; `just requirements` renders HTML and ReqIF to `target/requirements/`.

## Docs

- [docs/01-problem-map.md](docs/01-problem-map.md): the problems we have to solve, and where the seams go.
- [docs/02-landscape.md](docs/02-landscape.md): rough literature/tool survey per problem.
- [docs/03-licensing.md](docs/03-licensing.md): licence policy and a permissive stack (no GPLv3/AGPL/BSL in the core).
- [docs/04-decisions.md](docs/04-decisions.md): current design decisions, open questions and next steps.
- [docs/05-envelope-and-config.md](docs/05-envelope-and-config.md): draft design of the message envelope, topic namespace and configuration model.
- [docs/06-access-control.md](docs/06-access-control.md): draft design of access control (policy model, enforcement points, delegation).
- [docs/07-minimal-tcb.md](docs/07-minimal-tcb.md): keeping the trusted code small (pure core, privilege separation, fewer formats).
- [docs/08-apps.md](docs/08-apps.md): app deployment, permission tiers, hardware access, microcontrollers.
- [docs/09-prior-art.md](docs/09-prior-art.md): similar projects and standards, what we adopted and why.
- [docs/10-device-requirements.md](docs/10-device-requirements.md): minimum hardware and software per device class, with measurements.
- [docs/11-time-and-persistence.md](docs/11-time-and-persistence.md): which clock for what, and power-loss-safe state.
- [docs/12-case-study.md](docs/12-case-study.md): target industries, their typical hardware/network/backend setups, and what follows for weft.
- [docs/13-topologies-and-roles.md](docs/13-topologies-and-roles.md): node roles (endpoint, relay, uplink, proxy, site services) and the supported topologies.
- [docs/14-core-features-and-gaps.md](docs/14-core-features-and-gaps.md): feature overview, the adoption contract (what is mandatory), adoption levels, and open gaps.
- [docs/15-pubsub-contract.md](docs/15-pubsub-contract.md): what weft requires from a pub/sub transport, what it builds itself, and how transports are swapped.
- [docs/16-transport-protocols.md](docs/16-transport-protocols.md): TLS, QUIC, HTTP versions, WebSockets, firewall traversal, constrained links.
- [docs/17-test-lab-and-funding.md](docs/17-test-lab-and-funding.md): hardware for tests and benchmarks with rough costs, and funding options.
- [docs/18-constrained-mcus.md](docs/18-constrained-mcus.md): how small MCUs take part: classes M0–M3, crypto (P-256, LMS), OTA via proxy and bootloader.
- [docs/19-brand.md](docs/19-brand.md): logo, colours and type: what was decided, what was rejected and why.
- [docs/20-agent.md](docs/20-agent.md): weft-agent: three processes, crates, authentication, OTA flow, first simulation milestone.
- [docs/24-l2-os-updates.md](docs/24-l2-os-updates.md): L2 step 1, OS updates through SWUpdate: artifact store, install state machine, gates, health check, confirm or roll back (draft).
- [docs/23-scheduler.md](docs/23-scheduler.md): event scheduler for loosely timed, deterministic simulation: initiators, quantum, same-time order, the hub's basis (draft).
- [docs/22-cm5-lab-carrier.md](docs/22-cm5-lab-carrier.md): CM5 carrier exposing every signal, with a supervisor so an agent can power, flash and watch the module (draft).
- [docs/21-pins-and-nets.md](docs/21-pins-and-nets.md): simulated pins and nets: signal kinds, every pin type, control pins, power, and which netlist formats feed it (draft).

## How weft is made

- **AI writes most of it.** Design docs, research summaries, code, tests, the website and the logo
  are drafted by an AI assistant from the maintainer's requests.
- **A human decides.** The maintainer sets direction, chooses between options, and reviews and
  merges every change. Decisions and their reasons are recorded in [docs/04-decisions.md](docs/04-decisions.md).
- **Checks over trust.** AI output can be confidently wrong, so the project leans on things that
  can be checked mechanically: `facts.toml` with `just check`, tests against independent driver
  crates, CI, cited sources with a `checked` date. Text that no check covers is a draft.
- **Licensing.** The output is published under MIT like everything else here; see
  [docs/03-licensing.md](docs/03-licensing.md).
- **Contributions** are welcome whether or not you use AI tools; you are responsible for what you submit.

## Status

Exploration / research phase.

## Licence

MIT, like all weft repositories. See [LICENSE](LICENSE).
