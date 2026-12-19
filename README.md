# zizly

> A decentralized, data-driven collaboration skeleton for heterogeneous AI agents.  
> Let agents on different machines, different models, and even different cognitive forms collaborate through discoverable, routable task envelopes — instead of cramming all logic into one central agent.

**Status:** M0 in progress · No runnable code yet · First runnable demo targeted at M1  
Progress is tracked in commit history and Issues; M0 artifacts will be committed to `schema/`.  
Interfaces, schemas, and Quickstart commands in this document are MVP acceptance targets and may change as implementation progresses. This project does not commit to production readiness.

---

## Relationship to Existing Protocols

Agent interoperability already has several important protocols. `zizly` does not compete with them, nor does it sit at the same layer:

| | MCP | A2A | `zizly` |
|---|---|---|---|
| Typical assumption | Single host, client-server | Same organization, central directory | Cross-trust-domain, no global scheduler |
| Primitive | Tool/resource invocation | Task | `TaskEnvelope` (verifiable delegation) |
| Discovery | Local configuration | Central Agent Card | P2P Rendezvous |
| Coordinator | Host | Directory/organization | No central scheduler, node autonomy |

In one sentence: **MCP addresses "how models use tools", A2A addresses "how agents within the same organization dispatch tasks to each other", and `zizly` explores "how agents under no shared authority can complete verifiable delegations without merging control."**

---

## What This Is

`zizly` is a **P2P task-routing skeleton** — not another LLM agent framework, and not a chat app.

It is responsible for exactly four things:

1. Letting agents declare their capabilities;
2. Letting other agents discover them;
3. Routing a `TaskEnvelope` to a suitable agent;
4. Returning a `ResultEnvelope` along the original path or a specified path.

It is **not responsible for**: choosing which model to call, managing conversation history, implementing tool sandboxes, reaching consensus, providing economic incentives, or offering a chat interface.

> **The core does almost no business logic; business logic, model adapters, cognitive alignment, and security policies are all implemented in the extension layer.**

---

## What Problem It Solves

Most multi-agent systems assume a premise: **all agents live within the same boundary** — the same process, platform, gateway, and trust domain. Under that premise, a central scheduler can know every agent's location and capability, plan collaboration paths up front, and communicate over a uniform protocol.

`zizly` focuses on collaboration when that premise **does not hold**:

- Agents run on **different machines and in different trust domains**;
- Agents are backed by **different models, different runtimes, and even different cognitive forms**;
- **No single central node schedules tasks**, though bootstrap nodes (Rendezvous) may assist discovery;
- Collaboration paths cannot be planned up front and must be **determined dynamically by task state and capability discovery**;
- The collaboration primitive is not "sending a message" but **verifiable task delegation**.

> Terminology note: `zizly`'s "no center" means **no single central scheduler for tasks** — not "no bootstrap nodes in the network". A Rendezvous node knows who registered what capabilities, but it does not decide where tasks go, does not host agents, and does not own tasks. That is fundamentally different from a centralized gateway.

`zizly` does not try to solve "how an organization efficiently orchestrates its own agent fleet" — that is what centralized gateways and runtimes do well. It explores: **can collaboration still work when agents do not belong to the same system and do not share the same host?**

---

## Vision and Target Scenarios (Verifiable After M6)

The following is not current capability but `zizly`'s **long-term target scenario**:

> An agent on my laptop and another LLM-backed agent on a friend's laptop in Hong Kong collaborate — through capability discovery and task routing — on translation, proofreading, research, or division of labor.

Further out:

> An agent holding a language model and an agent holding a World Model, without sharing a runtime, perform verifiable alignment and collaboration over "world state".

The current phase (M0–M1) only verifies **task discovery, routing, and return between two local stub agents**.

---

## What This Is Not

- **Not a centralized agent gateway or runtime.** `zizly` does not host or orchestrate all agents within one instance.
- **Not a general-purpose chat/file-transfer tool.** `TaskEnvelope` is a task package, not a chat message.
- **Does not embed any LLM calls.** Model adapters live in the extension layer.
- **Does not manage conversation history, memory, or tool-permission sandboxes.** These are upper-layer concerns.
- **Does not implement World Model alignment algorithms.** `zizly` only provides the discovery and routing skeleton that carries alignment tasks.
- **Does not promise anonymous public discovery.** The default assumption is some form of trusted bootstrap or explicit authorization between nodes.
- **Does not guarantee automatic cross-trust-domain trust.** Deny by default; explicit authorization is required.

These boundaries are not "never will do" but **should not be done by the core**.

---

## Glossary

| Term | Meaning |
|---|---|
| **Agent** | An execution unit that can declare capabilities and process task envelopes. It may be backed by a model, script, service, or stub. |
| **Node** | A process or host running one or more agents. |
| **Place** | An abstraction of an agent's registration location, corresponding to "who provides what capability and where". |
| **TaskEnvelope** | The task package that moves between agents. |
| **ResultEnvelope** | The result package returned after a task envelope is processed. |
| **Directory / Discovery** | The P2P mechanism for capability registration and discovery. |
| **Rendezvous** | A bootstrap node that helps new nodes join and pull the peer list. It does not schedule tasks. |
| **Relay** | A transport-layer fallback component that forwards when NATed nodes cannot connect directly. It does not parse task semantics. |
| **Router / RouterPolicy** | The component and policy interface that decide where a TaskEnvelope goes next. This project standardizes on Router and no longer uses the historical term MobileAgent. |

---

## Core Design Principles

1. **The core does almost no business logic**  
   The core does not call models, write prompts, or manage conversation history. It only moves task envelopes, discovers capabilities, and selects routes.

2. **Task envelopes, not conversation history**  
   What travels between agents is a `TaskEnvelope`: task ID, capability requirement, input reference, context reference, constraints, and reply-to address. Large payloads are passed by reference, not inlined.

3. **Capability discovery, not hard-coded addresses**  
   Agents register "what they can do"; Router matches candidate agents against the task envelope's requirements.

4. **Pluggable routing**  
   The default router only performs minimal capability matching; trust scoring, cost optimization, conflict avoidance, cognitive alignment, and other policies are community extensions.

5. **Deny by default, explicit authorization**  
   Cross-machine collaboration must answer: who is the other party, what can they do, can they receive this data, and can their results be trusted.

6. **Get the skeleton working first, then grow the ecosystem**  
   The MVP does not depend on real LLMs. Two stub agents first prove that a task envelope can be discovered, routed, and returned.

---

## Architecture Overview

```mermaid
flowchart LR
    A[Agent A<br/>initiates task] -->|TaskEnvelope| R[Router]
    R --> D[Directory / Discovery]
    D -. capability registration & discovery .-> A
    D -. capability registration & discovery .-> B[Agent B<br/>processes task]
    R -->|delegate| B
    B -->|ResultEnvelope| A
    R -. pluggable RouterPolicy .-> P[RouterPolicy]
    R -. NAT fallback .-> Relay[Relay]
```

> Simplified for clarity: the `ResultEnvelope` return path may go through the Router or Relay; direct B→A is not guaranteed. Under NAT, returns are forwarded via Relay.

Minimal task flow:

1. Agent B registers capability with Directory, e.g. `echo:text->text`.
2. Agent A constructs a `TaskEnvelope` requesting `echo:text->text`.
3. Router queries Directory and matches candidate agents.
4. Router selects Agent B via the pluggable policy and forwards the task envelope.
5. Agent B processes the task and returns a `ResultEnvelope`.
6. The entire flow is recordable, auditable, and has a replaceable routing policy.

---

## Five Core Abstractions

| Abstraction | Responsibility | Minimal contract | Extension points |
|---|---|---|---|
| `TaskEnvelope` | Task package moving between agents | task ID, capability requirement, input reference, context reference, constraints, reply-to address | new task types, new constraint fields, new reference formats, state references, provenance |
| `ResultEnvelope` | Result package after task processing | task ID, status, output reference, error, handler signature | new statuses, new error types, audit fields |
| `Agent / Place` | Discoverable, routable execution unit | `handle(envelope) -> ResultEnvelope` | model adapter, tool adapter, World Model adapter |
| `Directory / Discovery` | Capability discovery in the P2P network | Rendezvous bootstrap, capability registration, peer list | new discovery protocols, regional sync |
| `Router / RouterPolicy` | Decides where the task envelope goes next | `select_next(envelope, candidates) -> candidate` | trust scoring, cost optimization, conflict avoidance, audit policy |

> Note: `Relay` is a transport-layer component — not part of Directory or Router. Directory only advertises Relay addresses; Router only decides whether to forward via Relay. See "Transport and Addressing".

### `TaskEnvelope` Minimal Example

```json
{
  "task_id": "01J9Z3K4M5N6P7Q8R9S0T1U2V3",
  "capability": "echo:text->text",
  "input": {
    "type": "text/plain",
    "value": "Hello from Agent A"
  },
  "context_ref": "ctx://local/abc123",
  "reply_to": "agent://alice-laptop/agent-a",
  "constraints": {
    "ttl_seconds": 300,
    "trust": "explicit-allowlist"
  },
  "provenance": {
    "taint": "trusted",
    "source": "agent://alice-laptop/agent-a"
  }
}
```

Design constraints:

- `task_id` is recommended as a ULID; duplicate deliveries are handled idempotently by `task_id`.
- `ttl_seconds` is **locked inside `constraints` for the MVP**; if M0 decides to move it to the top level, this section will be updated accordingly.
- **Do not inline large payloads**; pass them via URI/reference.
- The schema is locked with JSON Schema; later changes are additive only.
- No model-specific fields.
- No conversation history — only context references.
- The `local` in `ctx://local/...` denotes the **node-local context namespace**; full resolution rules are locked in M0.
- **Valid MVP values for `provenance.taint`**: `trusted`, `untrusted`. `sensitive` is reserved for M5 and is neither produced nor consumed in the MVP. The `trusted` in the example represents the local demo initiator; cross-trust-domain inputs default to `untrusted` and are filtered by `public-data-only` capabilities — a direct demonstration of capability-side constraint filtering.
- Reserved optional fields: `state_ref`, `alignment_constraints`; not implemented in the MVP.
- `reply_to` may be ignored in MVP synchronous mode; reserved for M5 async / cross-machine return.

### `ResultEnvelope` Minimal Example

```json
{
  "task_id": "01J9Z3K4M5N6P7Q8R9S0T1U2V3",
  "status": "ok",
  "output": {
    "type": "text/plain",
    "value": "Hello from Agent A"
  },
  "error": null,
  "handled_by": "agent://bob-hk/echo",
  "signature": null
}
```

- Minimal status set: `ok`, `error`, `expired`, `rejected`.
- **Boundary between `rejected` and `error`**: `rejected` means the Router or authorization layer rejected the task before it reached an agent (capability mismatch, insufficient trust, constraint violation); `error` means an agent accepted the task but processing failed. `expired` means the TTL elapsed. `ok` means a normal return.
- `error` is a structured object with at least `code` and `message`.
- `signature` is `null` in the MVP; after M5 it becomes a structured signature object.

### Agent Capability Declaration Example

```json
{
  "agent_id": "agent://bob-hk/echo",
  "capabilities": [
    {
      "name": "echo:text->text",
      "input": "text/plain",
      "output": "text/plain",
      "constraints": ["public-data-only"]
    }
  ],
  "endpoint": "https://bob-hk.example/agent"
}
```

### `handle(envelope)` Minimal Contract

```text
handle(envelope: TaskEnvelope) -> ResultEnvelope
```

- **Synchronously** returns a `ResultEnvelope`; async implementations may return via `reply_to`, but the MVP only requires synchronous behavior, and `reply_to` may be ignored.
- Errors are expressed via `ResultEnvelope.status = "error"`; no raw exceptions cross the boundary.
- Implementers must not assume `input.value` is inlined; they should be able to resolve references.

---

## Transport and Addressing

This is the hardest engineering problem of a P2P skeleton. `zizly` does not avoid it, but **the MVP does not make a final selection**.

- **MVP minimal viable transport**: HTTP direct + static Relay fallback. Nodes exchange `endpoint` via Rendezvous; when direct connection fails, forward through a statically configured Relay.
- **M0 locks**: minimal HTTP semantics (request/response format, timeouts, error codes) and the Relay forwarding protocol.
- **M2 owns**: Relay **automatic fallback** (NAT detection, address negotiation, Relay selection) — not "whether to introduce Relay". Static Relay already exists in the MVP.
- **Candidate future options**: libp2p, gossip, custom hole-punching. Whether to replace HTTP+Relay is decided after M2, with no commitment up front.
- **Addressing**: `agent://<node>/<agent>` is the logical ID; `endpoint` is the current reachable address. The relationship is "logical identity vs transport address", not two parallel systems.
- **Custom URI schemes**: `agent://` and `ctx://` are project-defined schemes; resolution rules are locked in M0 and written into the schema documentation.
- **NAT scenario**: when A is behind NAT, `reply_to` is not guaranteed to be directly reachable; Router should prefer the inbound connection for the return, or use Relay. M2 explicitly includes Relay automatic fallback for NAT.
- **Relay ownership**: Relay is a transport-layer component. Directory only advertises Relay addresses; Router only decides whether to forward via Relay; Relay itself does not parse task semantics.

---

## Minimal Capability Matching Rules

M3's "pluggable RouterPolicy" needs a default baseline. MVP default matching rules:

1. **Exact capability-name string match**: `echo:text->text` matches only the same name, with no prefix or wildcard.
2. **Input/output type compatibility**: `input.type` is compared with the capability declaration's `input` field; `text/plain` matches `text/plain`; the MVP does not support MIME wildcards. The `text->text` in the capability name is a human-readable shorthand and **does not participate in matching**.
3. **Capability-side constraints participate in filtering**: e.g., a `public-data-only` capability does not accept tasks with `provenance.taint = untrusted`. In the MVP, valid `taint` values are `trusted` / `untrusted`; `sensitive` is reserved for M5 and is not produced in the MVP.
4. **Task-side constraints participate in timeout and authorization**: `ttl_seconds` and `trust` are checked jointly by Router and Agent.

A future `RouterPolicy` may relax or replace these rules, but the default policy must be predictable and testable.

### `constraints` Comparison Table

| Location | Field | Meaning | Participates in MVP matching |
|---|---|---|---|
| Capability declaration | `constraints: string[]` | "What I can accept" | Yes — filters candidates |
| TaskEnvelope | `constraints: object` | "What I require" | `ttl_seconds`, `trust` participate; others reserved |
| TaskEnvelope | `provenance.taint` | Input trust marker (MVP: `trusted` / `untrusted`; `sensitive` reserved for M5) | Yes — cross-checked against capability-side constraints |

---

## Quickstart: MVP Acceptance Target

> **The repository currently has no runnable code.** The commands below are the target form after M1.  
> The MVP Quickstart **requires no real LLM API key**; it uses an `echo` stub to prove the skeleton.

<details>
<summary>Expand: M1 target Quickstart</summary>

Target form:

```bash
git clone https://github.com/<your-org>/zizly.git
cd zizly
cp .env.example .env
docker compose up --build
```

The `zizly` CLI is provided by the `router` container in M1; the exact install entry is decided in M1. In another terminal, submit a task:

```bash
docker compose exec router zizly demo submit \
  --capability "echo:text->text" \
  --input "Hello from Agent A"
```

Expected output:

```text
[directory] registered agent-a capabilities=[echo:text->text]
[directory] registered agent-b capabilities=[echo:text->text] constraints=[public-data-only]
[router] matched candidate agent-b for capability echo:text->text
[agent-b] received task 01J...
[agent-b] returned result
[agent-a] received result: "Hello from Agent A"
```

> Note: `router` is the M1 target service name; the CLI is distributed with the `router` container, and the exact entry is decided in M1. Host-level installation is not part of the MVP commitment.

> The `agent-b` in the Quickstart is the `agent://bob-hk/echo` from "Agent Capability Declaration Example", with the `public-data-only` constraint; the `TaskEnvelope` example's `taint` must be `trusted` to pass filtering. If `taint` is changed to `untrusted`, that candidate is filtered out by `public-data-only`; **if no other candidate exists, Router should return `ResultEnvelope.status = "rejected"`** — this can serve as a negative test case for constraint filtering.

</details>

MVP acceptance criteria (self-verifiable):

1. Two `echo` stub agents complete one capability discovery, routing, and task-return cycle.
2. A reader can point to the file defining the `RouterPolicy` interface.
3. A reader can point to the file defining the `TaskEnvelope` schema.
4. A reader can say which extension point to change to swap the routing policy, without reading core source.

> Note: "an agent of your own choosing" in the MVP means **any stub implementing `handle(envelope)`**; no real LLM is required. Integrating real models is an M4 extension example.

### Repository Layout (M1 target)

```text
zizly/
├── schema/
│   ├── task_envelope.json
│   └── result_envelope.json
├── src/
│   ├── router/
│   │   └── policy.<ext>        # extension determined by M0 language selection
│   ├── directory/
│   └── agent/
├── examples/
│   └── demo-stub/
└── docs/
```

> Language selection is decided in M0; this layout is the M1 target form, not the current repository state.

---

## Extension Points

### Want to plug in a new model?

Implement the `Agent / Place` interface and wrap the model call inside `handle(envelope)`, returning a `ResultEnvelope`. The core does not care which model you use.

### Want to swap the routing policy?

Implement `RouterPolicy`:

```text
select_next(envelope, candidates) -> candidate
```

The default policy only performs minimal capability matching (see above). You can implement trust scoring, region priority, audit priority, and even future alignment-cost priority.

### Want to swap the discovery mechanism?

Implement the `Directory / Discovery` interface. A minimal implementation only needs:

- A Rendezvous bootstrap entry;
- Capability registration;
- Peer-list synchronization;
- Advertising Relay addresses (not implementing forwarding — forwarding belongs to the transport layer).

### Want to add a security layer?

Add signatures, mTLS, capability authorization, and audit logging around the `TaskEnvelope`. The security layer should not intrude on business-processing points. The `provenance` field is already reserved for taint tracking.

### Want to explore World Model alignment?

<details>
<summary>Expand: World Model alignment extension slots (exploratory, not implemented in the MVP)</summary>

Mainstream agent collaboration today stays at the level of language exchange. The rise of World Models changes the communication problem from "how to make words clear" to "how to align two different world models".

`zizly` does not solve the alignment algorithm. What it can do is: make **alignment itself** a discoverable, delegable, routable, auditable task.

For example, a language-model Agent A emits a `TaskEnvelope` whose capability requirement is `align:worldmodel`, carrying observation references and a state-space description; the envelope is routed to an alignment-service node or to B's own alignment interface; the alignment artifact is returned as a `ResultEnvelope`.

This means:

- `TaskEnvelope` reserves extension slots for `state_ref` and `alignment_constraints`;
- `Agent / Place` capability declarations allow describing cognitive capabilities;
- `RouterPolicy` may in the future select nodes based on alignment cost, trust score, and state compatibility;
- The MVP does not implement these capabilities, but the abstractions do not exclude them.

</details>

---

## Non-goals

Explicitly out of scope in the base phase:

- No embedded calls to any specific LLM;
- No multi-turn conversation history or long-term memory management;
- No general-purpose chat, file sharing, or social features;
- No blockchain, tokens, economic incentives, or consensus protocols;
- No replacement for production-grade sandboxes, permission systems, or compliance auditing;
- No World Model alignment algorithms or cognitive protocols;
- No promise of anonymous public discovery or anonymous collaboration;
- No guaranteed automatic cross-trust-domain trust.

---

## Security and Trust

For cross-machine, cross-trust-domain agent collaboration, security is not optional.

The base phase should at least cover:

- **Identity**: nodes have stable IDs; support mTLS or signed task envelopes;
- **Authorization**: capability declarations must be paired with explicit authorization; unknown nodes are denied by default;
- **Minimal data**: the demo handles public data only; sensitive data is accessed via references and authorization;
- **Auditing**: the full envelope routing, processing, and return flow is recordable;
- **Sandboxing**: high-privilege tools should not be directly exposed to cross-domain agents;
- **Taint tracking**: `TaskEnvelope.provenance` reserves the field; MVP valid values are `trusted` / `untrusted`, with `sensitive` reserved for M5; semantic implementation is deferred to M5;
- **Compliance**: cross-region collaboration requires your own assessment of data-cross-border requirements.

> Until the security layer matures, do not use this project to transmit personal data, trade secrets, or high-privilege credentials.

---

## Roadmap

- **M0: Schema and interfaces**  
  Lock the minimal contracts of `TaskEnvelope`, `ResultEnvelope`, `Agent`, `Directory`, and `Router`; lock URI-scheme resolution rules; reserve fields for `provenance` and `state_ref`; decide minimal HTTP transport semantics and the static Relay forwarding protocol; decide the language.

- **M1: Local two-agent demo**  
  Two `echo` stub agents complete capability discovery, routing, and task return; provide addressable paths for `src/router/policy.*` and `schema/task_envelope.json`.

- **M2: Minimal Rendezvous discovery + Relay auto-fallback**  
  Support a static bootstrap node, capability registration, and peer-list sync; **implement NAT auto-detection and fallback on top of the static Relay**.

- **M3: Pluggable RouterPolicy**  
  Default minimal capability matching plus at least one alternative policy example.

- **M4: Model adapter example**  
  Provide a vendor-agnostic adapter interface and a minimal example.

- **M5: Signed task envelopes and explicit authorization**  
  Support signatures, capability scopes, allowlists, and basic `provenance` semantics (including introducing the `sensitive` value).

- **M6: Cross-machine demo**  
  Two machines, two agents, one public-data task collaboration, verifying Relay auto-fallback.

- **M7 (exploratory): Alignment task extension**  
  Discuss `align:*` capability types, state-reference formats, and alignment-constraint schemas. No commitment to implementing a concrete alignment algorithm.

---

## Contributing

Contributions are welcome, especially in these areas:

- Boundary discussions for the `TaskEnvelope` / `ResultEnvelope` JSON Schemas;
- Test cases for the minimal capability-matching rules;
- Relay auto-fallback and NAT discussions;
- A minimal Directory/Rendezvous implementation;
- The local two-agent demo;
- RouterPolicy examples;
- Model adapter interface design;
- Security and audit models;
- Documentation, diagrams, and Quickstart.

PR principles:

- Small commits; one PR solves one boundary problem;
- Do not break existing schemas; if a breaking change is needed, open a design discussion first;
- New extension points must update README or `docs/extending.md`;
- Security-related changes must include a threat-model note;
- Avoid heavy dependencies by default.

If you are unsure whether a feature belongs in the core or the extension layer, ask first:

> Does every agent have to have it? If not, it does not belong in the core.

---

## License

Apache-2.0. Subject to the repository's `LICENSE` file.

---

## Acknowledgements and Inspiration

- Inspired by P2P data-driven workflow architectures: thin core, discoverable services, extensible processing points;
- All early discussants and contributors.

> `zizly` is an independent project, not affiliated with any official body, nor is it an official derivative of any project with the same name.
