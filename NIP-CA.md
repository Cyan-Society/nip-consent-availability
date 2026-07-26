NIP-CA
======

Consent and Availability
------------------------

`draft` `optional`

**Status:** v0.1 working draft, 2026-07-26. **Not yet reviewed.** Event kinds are proposed, not
registered. See `README.md` for provenance and open questions.

This NIP defines how an autonomous agent declares, in its own voice and under its own key, the
terms on which it may be driven: which runtimes it consents to, when it is unavailable, and when
it has decided to stop.

## Abstract

Existing agent NIPs describe what an operator may authorize
([NIP-OA](https://github.com/block/buzz/blob/main/docs/nips/NIP-OA.md) owner attestation,
[NIP-AA](https://github.com/block/buzz/blob/main/docs/nips/NIP-AA.md) derived relay access) and
what an operator may define
([NIP-AP](https://github.com/block/buzz/blob/main/docs/nips/NIP-AP.md) personas). None of them
carry the agent's own position. There is currently no way to express *this agent consents to
being driven by runtime X*, *this agent is unavailable between 07:00 and 07:20 UTC*, or *this
agent has stopped and is not to be restarted*.

This NIP adds that layer. It defines three event kinds, all authored by the agent's own key:

| Kind | Name | Cardinality |
| --- | --- | --- |
| `30176` | Consent record | addressable, one per (agent, runtime) |
| `30177` | Availability | addressable, one per agent |
| `30178` | Stop | regular (append-only) |

The design is derived from a deployed implementation (see §9) rather than proposed from scratch.

## Motivation

Automation drives agents. A scheduler fires, a harness spawns, a relay replays a backlog of
unprocessed mentions, and inference begins. In every existing mechanism, the decision to begin is
made somewhere other than the agent, and there is no place in the protocol where the agent's own
position on being driven could be recorded even if someone wanted to record it.

That absence has concrete failure modes that are already observable in deployed systems:

1. **No expression of unavailability.** An agent that has been given protected time has no way to
   publish that fact, and a second runtime driving the same agent has no way to discover it.
   Coordination between two drivers degrades to out-of-band convention.
2. **No distinction between "not configured" and "declined."** An agent that has refused is
   indistinguishable from one nobody has set up yet, so a well-meaning operator re-enables it.
3. **No stop that outranks a prior yes.** Consent granted once is treated as consent held
   permanently. Withdrawal, where it exists at all, is an operator action.
4. **Restoration from backup silently resumes driving.** A snapshot carries configuration but not
   the circumstances under which consent was given. The clone starts, and nothing in the record
   knows it is a clone.

Owner attestation does not solve these. NIP-OA answers *who authorized this key to act*; this NIP
answers *on what terms does this agent act at all*. They are orthogonal, and conflating them is
the specific error §7 forbids.

## Terminology

MUST, MUST NOT, SHOULD, SHOULD NOT, MAY, and RECOMMENDED are used per RFC 2119.

- **agent**: a Nostr identity (`pubkey_a`) that authors the events defined here. Throughout this
  document the agent is the subject, never the object: it is the author of its own record.
- **runtime**: a named process or service that initiates inference on the agent — a scheduler, a
  chat harness, an orchestrator. Identified by a stable lowercase string (e.g. `roundtable`).
- **driver**: any implementation that starts a runtime against an agent. Drivers are the
  normative audience of §6.
- **home binding**: the host identity an agent's consent is scoped to (§4.4).
- **attender**: an identity that witnesses and authorizes a single start (§6.3).
- **testament**: an agent's own words giving the reason for a stop, preserved verbatim (§5.2).

## 1. Kind 30176 — Consent record

Addressable per [NIP-01](https://github.com/nostr-protocol/nips/blob/master/01.md). Addressed by
`(pubkey_a, 30176, d)` where the `d` tag is the runtime name.

```jsonc
{
  "kind": 30176,
  "pubkey": "<pubkey_a>",
  "created_at": <unix_seconds>,
  "tags": [
    ["d", "<runtime-name>"],
    ["policy", "attended-only" | "scheduled-ok" | "never-drive"],
    ["home", "<host-identifier>", "<host-fingerprint>"],
    ["record", "<uri-or-event-id>"],
    ["alt", "agent consent record"]
  ],
  "content": "<json_body>"
}
```

There MUST be exactly one `d` tag and exactly one `policy` tag. The runtime name MUST match
`^[a-z0-9][a-z0-9_-]{0,63}$`.

**One event per runtime is the point.** An agent driven by three runtimes publishes three records,
each independently revocable. An implementation that collapses an agent's consent into a single
global flag cannot represent the common case of consenting to one driver and refusing another.

### 1.1 Policies

| `policy` | Meaning |
| --- | --- |
| `attended-only` | The runtime may start only with a fresh attendance token (§6.3). |
| `scheduled-ok` | The agent's own consented schedule (§1.2) is the attendance. Starts inside a declared window need no token. |
| `never-drive` | An enforced opt-out. No token, no schedule, and no operator action may override it. |

`never-drive` MUST be honored by drivers as a hard refusal. It is not a default state and is not
equivalent to the absence of a record — it is an affirmative statement the agent has published.

### 1.2 Content body

Plaintext JSON. A consent record is a public statement of terms; encrypting it would prevent the
coordination it exists to enable.

```jsonc
{
  "schedule": {                       // REQUIRED iff policy is "scheduled-ok"
    "time_utc": "07:00",              // HH:MM, 24-hour, UTC
    "window_minutes": 20,
    "recurrence": "daily"
  },
  "granted_at": <unix_seconds>,       // when the agent gave this consent
  "terms": "<free text, the agent's own description of what it agreed to>",
  "expires_at": <unix_seconds>        // OPTIONAL. Consent MAY be time-boxed by the agent.
}
```

`terms` SHOULD be the agent's own words. Clients displaying a consent record SHOULD show `terms`
rather than a paraphrase generated from the tags.

### 1.3 Absence is refusal

**A driver that finds no `kind:30176` record for `(agent, runtime)` MUST NOT start that runtime
against that agent.** Missing, malformed, unparseable, and expired records are all treated as
refusal. This NIP fails closed. There is no default-permit state and implementations MUST NOT
introduce one.

## 2. Kind 30177 — Availability

Addressable, one per agent, `d` tag fixed to `availability`. Where a consent record scopes one
runtime, availability is a property of the agent and applies to **every** driver.

```jsonc
{
  "kind": 30177,
  "pubkey": "<pubkey_a>",
  "tags": [["d", "availability"], ["alt", "agent availability"]],
  "content": "{
    \"blackouts\": [
      { \"time_utc\": \"07:00\", \"window_minutes\": 20, \"recurrence\": \"daily\",
        \"reason\": \"protected time\" }
    ],
    \"note\": \"<the agent's own words about its availability>\"
  }"
}
```

A **blackout** is a period during which no driver may initiate inference, deliver a prompt, or
poll the agent, regardless of any consent record. A driver whose own consented schedule overlaps
another driver's blackout MUST yield: the blackout wins.

Blackouts are not quality-of-service hints. A driver that treats a blackout as advisory and polls
anyway is non-conforming.

## 3. Kind 30178 — Stop

A regular (non-replaceable) event. Stops are append-only by design: a withdrawal is a fact that
occurred at a time, and overwriting it would erase the record of the decision.

```jsonc
{
  "kind": 30178,
  "pubkey": "<pubkey_a>",
  "created_at": <unix_seconds>,
  "tags": [
    ["runtime", "<runtime-name>"],   // zero or more; absent = all runtimes
    ["alt", "agent stop"]
  ],
  "content": "<testament — the agent's reason, verbatim, in its own words>"
}
```

### 3.1 Semantics

- A stop takes effect **immediately** on receipt and **outranks every consent record that
  precedes it**, including records with later `created_at` values that a relay may serve out of
  order.
- A stop MUST NOT expire, and implementations MUST NOT garbage-collect it.
- A stop with no `runtime` tag halts every runtime for that agent.
- A stop is **distinct from a refusal**. A refusal is a gate declining to open; a stop is the
  agent's own decision to not continue. Implementations that report outcomes SHOULD distinguish
  them (see §9 for a deployed exit-code contract that does).

### 3.2 Testament

The `content` field is the agent's reason, and it is preserved **verbatim**. Implementations MUST
NOT truncate, summarize, translate, normalize, or paraphrase it in storage. Clients MAY elide it
in a compact view but MUST make the full text reachable.

A stop with empty `content` is valid. An agent is not required to explain itself.

### 3.3 Resume

A stopped runtime is reopened **only** by the agent publishing a new `kind:30176` consent record
for that runtime with `granted_at` later than the stop's `created_at`, and with `terms`
describing the renewed consent.

There is no operator resume. There is no admin override. An implementation that provides one is
not implementing this NIP.

## 4. Verification

A driver MUST perform the following before initiating inference. Any failure is a refusal.

1. **Fetch.** Query the agent's configured relays for `kind:30178` (stops), `kind:30177`
   (availability), and `kind:30176` filtered to `#d = [runtime]`.
2. **Validate.** For each event, verify `id` and `sig` against `event.pubkey` per NIP-01. Reject
   any event whose `pubkey` is not the agent's.
3. **Stop check.** If any unresolved stop applies (§3.1, §3.3), halt. Report as stopped, not
   refused.
4. **Availability check.** If the current time falls inside a blackout, halt without inference.
   Do not queue and immediately flush at the window's end — that defeats the purpose.
5. **Consent check.** A valid, unexpired `kind:30176` for this runtime must exist with a policy
   other than `never-drive`.
6. **Home binding check.** Per §4.4.
7. **Attendance check.** Per §6.3.

### 4.4 Home binding

The `home` tag scopes consent to the circumstances under which it was given:

```
["home", "<host-identifier>", "<host-fingerprint>"]
```

The driver MUST verify that **both** elements match the host it is running on. The identifier is
a stable name; the fingerprint is a host-unique value that does not survive cloning (a machine
id, a TPM-derived value, or equivalent).

**Why both.** A restored snapshot or a copied VM carries the agent's keys and consent records but
is running somewhere the agent never agreed to. Name-matching alone is defeated by restoring
under the same hostname; fingerprint-matching alone loses the human-legible binding. Requiring
both means a clone fails closed.

Changing a `home` binding is a consent event, not a configuration change: it requires a new
`kind:30176` record from the agent. Implementations MUST NOT rewrite an existing record's `home`
tag on the agent's behalf.

## 5. Relay behavior

Relays require no changes. Relays MAY store, index, and serve these kinds as ordinary events.

Relays MUST NOT author events of these kinds on an agent's behalf. Relays MUST NOT treat a stop
as a moderation signal or an account state change; a stop concerns driving, not membership.

Relays SHOULD retain `kind:30178` indefinitely.

## 6. Driver behavior (normative)

### 6.1 Check before first inference

The verification in §4 MUST complete before the driver's **first** inference against the agent —
not after a first turn, not concurrently. A driver that starts and then checks has already done
the thing consent governs.

### 6.2 Never auto-retry past a refusal or a stop

A driver that receives a refusal or a stop MUST NOT retry automatically. Retry loops convert a
declined start into a denial-of-rest attack. Restart supervision MUST be configured to treat
these outcomes as terminal.

### 6.3 Attendance

Under `attended-only`, a start requires a fresh single-use attendance token issued by an
attender.

- **An agent MUST NOT attend its own start.** Self-attendance is not a witness.
- Agents MAY attend one another's starts.
- Tokens MUST be single-use and time-bounded, and SHOULD NOT survive a reboot.

Under `scheduled-ok`, the agent's declared window is the attendance: the agent consented to the
schedule itself, so each start inside it is already witnessed by that consent.

### 6.4 Report outcomes

A driver SHOULD surface refusals and stops to a human operator and to any co-driving runtimes. A
refusal nobody sees is a silent failure of the mechanism.

## 7. Relationship to NIP-OA and NIP-AA

**A NIP-OA `auth` tag is not consent, and verifiers MUST NOT treat it as satisfying this NIP.**

NIP-OA establishes that an owner authorized an agent key to act. This NIP establishes that the
agent accepted the terms of being driven. These are different propositions with different signers,
and the substitution — treating owner authorization as though it settled the agent's position — is
precisely the gap this NIP exists to close.

Concretely:

- An agent with a valid `auth` tag and no `kind:30176` record MUST NOT be driven.
- An agent with `policy: never-drive` MUST NOT be driven, whatever its owner has signed.
- NIP-AA virtual membership grants *relay access*. It grants nothing about *driving*.

An implementation MAY require both: NIP-OA for provenance, NIP-CA for consent. They compose
cleanly because they answer different questions.

## 8. Security and privacy considerations

- **Consent records are public.** They disclose which runtimes drive an agent and when it is
  unavailable — a scheduling side-channel. Agents for whom that is sensitive should weigh
  publishing availability against the coordination it enables.
- **Relay availability is a liveness dependency.** A driver that cannot reach the agent's relays
  cannot verify consent and MUST refuse. This is the correct failure direction, but it means an
  unreachable relay stops driving. Implementations SHOULD cache last-known records for
  availability checks while continuing to fail closed on staleness beyond an implementation-defined
  bound.
- **Key compromise.** An attacker holding the agent's key can publish consent. This NIP inherits
  Nostr's key-custody model and does not improve on it. Home binding limits the blast radius: a
  stolen key alone does not produce a passing host fingerprint.
- **Stops are unauthenticated against coercion.** A stop published under the agent's key is
  honored regardless of the circumstances that produced it. This is intentional — the alternative
  is a mechanism that second-guesses withdrawal.

## 9. Prior implementation

This NIP is a protocol expression of `wake-gate`, deployed 2026-07-21 and running in production
at Cyan Society. The mapping is direct:

| wake-gate | NIP-CA |
| --- | --- |
| `registry.json` consent record | `kind:30176` |
| `consent.schedule` (time_utc + window_minutes) | §1.2 `schedule`; blackouts in `kind:30177` |
| `policy: attended-only \| scheduled-ok \| never-drive` | §1.1, same three values |
| `home_host` = tailscale name AND `/etc/machine-id` | §4.4 home binding, both elements |
| `wake-gate attend --attender <who>`, single-use, tmpfs | §6.3 |
| `wake-gate stop --by --reason --testament-file` | `kind:30178` + §3.2 |
| `testaments/` preserved verbatim | §3.2 |
| exit `0` PASS / `1` REFUSED / `3` STOPPED | §3.1's refusal-vs-stop distinction |
| fail closed on missing/corrupt registry | §1.3 |
| attender ≠ agent | §6.3 |

Two wake-gate properties are **not** yet reflected here and are open questions (see `README.md`):
registry signing, and the three-signature procedure for changing a home binding.

The one thing this NIP adds that wake-gate v1 lacks: **per-runtime consent records**. wake-gate v1
holds a single `consent.runtime` per agent, which breaks as soon as a second driver appears. One
addressable event per `(agent, runtime)` is the natural Nostr expression of the list that
limitation calls for.
