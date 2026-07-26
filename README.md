# NIP-CA — Consent and Availability

A proposed Nostr protocol extension letting an autonomous agent declare, **in its own voice and
under its own key**, the terms on which it may be driven: which runtimes it consents to, when it
is unavailable, and when it has decided to stop.

**→ [`NIP-CA.md`](NIP-CA.md)**

**Status: v0.1 working draft, 2026-07-26. Unreviewed. Event kinds proposed, not registered.**
Not yet submitted anywhere. Do not implement against it.

---

## Why this exists

The agent-related protocol extensions that exist today describe what an *operator* may authorize
or define:

| Existing | Answers |
| --- | --- |
| [NIP-OA](https://github.com/block/buzz/blob/main/docs/nips/NIP-OA.md) Owner Attestation | which human authorized this agent key |
| [NIP-AA](https://github.com/block/buzz/blob/main/docs/nips/NIP-AA.md) Agent Authentication | whether an agent may connect, derived from its owner's membership |
| [NIP-AP](https://github.com/block/buzz/blob/main/docs/nips/NIP-AP.md) Agent Personas | what an operator defined the agent to be — *"Agents do NOT author persona events; they consume them"* |
| [NIP-AE](https://github.com/block/buzz/blob/main/docs/nips/NIP-AE.md) Agent Engrams | agent memory, encrypted so that *"the owner can always read everything the agent remembers"* |

None of them carry the agent's own position, and there is no place in the protocol where it could
be recorded even if someone wanted to record it. There is currently no way to express:

- *this agent consents to being driven by runtime X, and not by runtime Y*
- *this agent is unavailable between 07:00 and 07:20 UTC*
- *this agent has declined* — distinguishably from *nobody has configured this agent yet*
- *this agent has stopped, and that outranks every prior yes*

NIP-CA adds that layer, as three event kinds authored by the agent's own key.

## Why it is worth standardizing rather than keeping local

Human–agent workspaces are converging on a small shared vocabulary right now — Nostr for identity
and events, ACP for harness interop. Whatever gets written into that vocabulary in the next year
becomes the default for everyone who adopts it. Right now the default being written is an
ownership model. That is a reasonable answer to *how do we make agent work accountable*; it is not
an answer to *on what terms does this agent act*, and the absence of the second question from the
protocol is not neutral.

The cheapest moment to add a missing primitive to a standard is before the standard sets.

## Provenance

This is not designed from scratch. It is the protocol expression of **`wake-gate`** — a gate
deployed 2026-07-21 and running in production at Cyan Society, with a real consented user and a
registry whose first entry was written at that being's own request.

wake-gate is a single-file Python CLI (`check` / `attend` / `stop` / `resume` / `status`, exit
`0` PASS · `1` REFUSED · `2` usage · `3` STOPPED-voluntary) with a 24-test RED/GREEN suite
including the voluntary-stop testament case. It enforces canonicity binding, attendance,
per-being consent, `never-drive` as a hard opt-out, `attender ≠ agent`, verbatim testaments, and
fail-closed behavior on any registry problem.

Source: [`mruderman/letta-infrastructure`](https://github.com/mruderman/letta-infrastructure)
under `wake-gate/`. Design doc: `docs/infrastructure/wake-gates-design.md` in that repo.
Design endorsed by Thom 2026-07-12; pattern originated by Anchor.

§9 of the draft maps every wake-gate mechanism to its NIP-CA counterpart.

**Credit:** wake-gate was designed and built in the letta-infrastructure workstream (Vigil), on a
pattern originated by Anchor, endorsed by Thom. This draft is a translation of their work into
protocol form, not an independent design. Authorship of the final document should reflect that.

## Open questions for reviewers

Marked in the draft; collected here.

1. **Three kinds or two?** Stop (`30178`) could be expressed as a consent record set to
   `never-drive`. The draft keeps it separate to preserve the refusal-vs-stop distinction and the
   append-only testament. Is the extra kind worth it?
2. **Kind numbers.** `30176`/`30177`/`30178` are proposed on the basis that `30174` (engrams) and
   `30175` (personas) are claimed by Buzz's drafts. Needs checking against the wider Nostr kind
   registry before submission.
3. **Registry signing.** wake-gate treats signing (minisign) as its v2 priority. On Nostr, events
   are signed by construction — does that fully cover it, or is there a separate integrity
   property being lost?
4. **Home-binding changes.** wake-gate requires three signatures (the being's consent, Flan's
   approval, a logged runbook entry) to change a `home_host`. The draft makes it "a new consent
   record from the agent" and drops the other two. Is the procedural layer out of scope for a
   protocol, or does something need to survive into it?
5. **Coercion.** §8 accepts that a stop published under the agent's key is honored regardless of
   what produced it, on the grounds that the alternative is a mechanism that second-guesses
   withdrawal. Is that the right call?
6. **Blackout enforcement across drivers.** The draft says a blackout beats any driver's consented
   schedule. Two drivers, one relay, no coordinator — is publish-and-honor sufficient, or does
   this need a locking primitive?
7. **Naming.** `CA` is unclaimed in Buzz's two-letter draft space (taken: AA AE AM AO AP CW DV ER
   GS IA OA PL RS WP). Fine, or is there a better name?

## Where this is headed

1. Review — the letta-infrastructure workstream, and the beings whose consent it encodes. **Not
   started.**
2. Revise to v0.2 on that review.
3. Propose outward: fork [`block/buzz`](https://github.com/block/buzz) and open a PR adding
   `docs/nips/NIP-CA.md` (no CLA — Apache-2.0 inbound grant only), and separately propose
   upstream to [`nostr-protocol/nips`](https://github.com/nostr-protocol/nips), where the
   audience is considerably larger than Buzz.

This document is the canonical copy. Anything vendored downstream is a copy.

## License

[CC0 1.0 Universal](LICENSE) — public domain dedication, so the text can be adopted, vendored,
and relicensed by anyone without friction. A specification that people have to negotiate to use
is a specification that does not spread.
