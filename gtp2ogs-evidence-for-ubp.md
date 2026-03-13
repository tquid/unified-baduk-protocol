# Evidence from gtp2ogs: Why the Unified Baduk Protocol is Needed

**Source:** [github.com/online-go/gtp2ogs](https://github.com/online-go/gtp2ogs) issue tracker (~138 total issues)
**Date compiled:** 2026-03-12

**Context:** This document supports the case for **UBP (Unified Baduk Protocol)** — the wire protocol layer of the [Unified Baduk Protocol](spec.md) project. UBP defines how engines, servers, and clients communicate in real time. Its companion layer, UBF (Unified Baduk Format), defines the game record data model ([evidence](game-formats-evidence-for-ubf.md)). The two layers share a common data model: a game record is a completed protocol session.

---

## Executive Summary

gtp2ogs translates between OGS's WebSocket-based server and GTP's synchronous stdin/stdout protocol. Its issue tracker is a catalogue of impedance mismatches between a 1990s serial text protocol and a modern async game server.

Most of these issues are closed — but a closed issue in an adapter layer means someone wrote a workaround, not that the protocol deficiency was resolved. The adapter keeps growing because the protocol remains insufficient.

**Note on scope:** Some issues cited below involve gtp2ogs implementation bugs or OGS server-side behavior rather than pure GTP protocol limitations. These are included where the adapter's complexity — itself a consequence of bridging GTP to a modern server — is the root cause of the bug class.

---

## 1. The Async–Sync Impedance Mismatch

GTP is synchronous request-response over stdin/stdout. OGS is event-driven over WebSockets. The gap produces bugs that can only be worked around, not fixed.

### Race conditions

[**#18**](https://github.com/online-go/gtp2ogs/issues/18) — The bot receives `genmove` before the opponent has moved, produces a colliding move, and the game hangs. (This specific bug was in an experimental branch, but the underlying race — event ordering between game state and move requests — is inherent to bridging async events to a sync protocol.)

> "K6 was a valid move. However the bot is asked to make another move before the opponent had gone. It came up with N7, which turned out to be the move the opponent already made."

[**#263**](https://github.com/online-go/gtp2ogs/issues/263) — The bot receives `genmove` during stone removal. GTP has no concept of game phases; gtp2ogs must infer when to suppress commands.

[**#13**](https://github.com/online-go/gtp2ogs/issues/13) — Bot process killed and restarted for `genmove` during stone removal, illustrating drift between server expectations and GTP's phase-unaware protocol.

### Reconnection

[**#10**](https://github.com/online-go/gtp2ogs/issues/10) — WebSocket reconnect spawns a fresh bot process while the previous one is still mid-computation. Two processes, one game.

> "Is it possible to still communicate with [the] original already running bot to provide the move when genmove completes after a reconnect, without spawning a new bot?"

[**#139**](https://github.com/online-go/gtp2ogs/issues/139) — Server restart while bot is mid-genmove; the computed move has no listener and is lost. (Reported on a custom branch, but the failure mode — no move acknowledgment — is protocol-level.)

### The quit/genmove deadlock

[**#402**](https://github.com/online-go/gtp2ogs/issues/402) — GTP's `quit` cannot interrupt a pending `genmove` because the protocol is synchronous. The bot is forcibly killed after a timeout.

> "The problem is GTP doesn't allow interruption of a genmove command since it's a sync protocol."

**UBP approach:** JSON-RPC with explicit game phases, move sequence numbers, cancellation semantics, and session resumption. The engine knows state because the server declares it, and reconnection doesn't discard computed work.

---

## 2. Silent Failures and Lost Moves

[**#417**](https://github.com/online-go/gtp2ogs/issues/417) — Bot computes a move, gtp2ogs receives it, but the WebSocket send fails silently. Game times out. (Proximate cause was a missing error callback — but the absence of move acknowledgment at the protocol level means silent drops are possible in any adapter.)

[**#337**](https://github.com/online-go/gtp2ogs/issues/337) — Cloudflare 520 disconnects the WebSocket. No recovery. (An infrastructure issue, but the lack of protocol-level retransmission means the adapter has no recourse.)

> "Then, the client do nothing until the game timeout."

**UBP approach:** Mandatory move acknowledgment. Engine sends a move, expects an ACK, retransmits on timeout.

---

## 3. GTP's Inadequate Command Vocabulary

### Handicap stone handling

[**#70**](https://github.com/online-go/gtp2ogs/issues/70), [**#65**](https://github.com/online-go/gtp2ogs/issues/65) — Confusion between `place_free_handicap` and `set_free_handicap`.

[**#24**](https://github.com/online-go/gtp2ogs/issues/24) — Switching handicap placement rules broke games. GTP has no standard for distinguishing handicap types.

### Komi

[**#75**](https://github.com/online-go/gtp2ogs/issues/75) — Leela Zero ignores the `komi` command and always plays as if komi is 7.5. No mechanism for the engine to advertise supported komis.

> "Leela Zero only understands 7.5 and will only play thinking it's 7.5 no matter what it is really set to."

### Dialect fragmentation

[**#68**](https://github.com/online-go/gtp2ogs/issues/68) — Some bots only understand `play B q16`, not `play black q16`. (The abbreviated form is spec-correct; gtp2ogs was sending the long form.) Identified as "a major barrier to holding a bot tourney on OGS."

**UBP approach:** Structured JSON eliminates dialect variation. Capability advertisement lets engines declare supported komis, board sizes, and rulesets. A single `game/setup` message with explicit handicap fields replaces the ambiguous GTP commands.

---

## 4. The Challenge and Constraint Problem

gtp2ogs maintains extensive command-line flags for filtering games because GTP has no capability advertisement.

[**#428**](https://github.com/online-go/gtp2ogs/issues/428) — Preventing a single user from monopolizing compute — implemented entirely in gtp2ogs config.

[**#136**](https://github.com/online-go/gtp2ogs/issues/136) — Bot at max games should disappear from the challenge UI. No mechanism to signal this. (Also a server-side UI limitation, but the protocol offers no way for the engine to communicate capacity changes.)

[**#403**](https://github.com/online-go/gtp2ogs/issues/403) — Declining challenges with a reason. Custom messages sent through the API are not displayed. (Partly an OGS server issue, but the protocol has no concept of decline-with-reason.)

**UBP approach:** Capability manifest at connection time, with live updates as constraints change (e.g., bot reaches capacity). The server adjusts the UI in real time.

---

## 5. Timing and Clock Issues

[**#85**](https://github.com/online-go/gtp2ogs/issues/85) — Bot processes started on-demand; startup time exceeds blitz timeouts. (A `startupbuffer` workaround exists but doesn't solve the fundamental per-game-process model.)

> "When playing blitz, the bot takes too long to start and times out before making the first move."

[**#404**](https://github.com/online-go/gtp2ogs/issues/404) — Game paused for days despite 5-minute pause limit. Pause state drifted out of sync between OGS, gtp2ogs, and the bot.

**UBP approach:** Persistent engine connections eliminate startup latency. Server-authoritative clock management with explicit time allocation messages.

---

## 6. Process Lifecycle Management

[**#160**](https://github.com/online-go/gtp2ogs/issues/160) — Kill-restart loop due to repeated gamedata packets, persisting for hours.

[**#409**](https://github.com/online-go/gtp2ogs/issues/409) — Crash from accumulated state inconsistencies after extended uptime.

**UBP approach:** The engine is a long-running process. Game lifecycle is managed by message exchange, not process spawning and killing.

---

## 7. The Scoring Gap

[**#156**](https://github.com/online-go/gtp2ogs/issues/156) — OGS autoscoring waits for the bot to accept dead stone markup. Games hang in the scoring phase. (May involve server-side autoscoring behavior, but GTP's lack of a scoring negotiation protocol means the adapter cannot bridge this gap.)

**UBP approach:** Explicit scoring phase — server proposes dead stones, engine confirms or disputes, negotiation proceeds via structured messages.

---

## 8. The Multi-Engine Problem

[**#154**](https://github.com/online-go/gtp2ogs/issues/154) — A bot operator wants one engine for the opening and another for midgame. gtp2ogs later added an "ending bot" feature, but engine switching, state replay, and clock handoff remain complex adapter-level concerns that GTP was never designed for.

> "Different AI have different strengths. For example, ELF and Minigo are strong in opening, and PhoenixGo is strong in mid-game."

**UBP approach:** The protocol carries full game state in each message. An orchestrator can route requests to different backends without sequential command history replay.

---

## 9. The Legacy Engine Question

A reasonable objection is that UBP leaves legacy engines (GnuGo, Fuego, Pachi) behind.

Under the current regime, **every bot on OGS already requires a wrapper** — gtp2ogs itself. The question is not "wrapper vs. no wrapper" but "which wrapper, with what failure modes."

gtp2ogs is a single centralized adapter handling the union of all GTP dialect variations, handicap behaviors, komi limitations, and scoring quirks. It is an N×M problem in one codebase.

Under UBP:

- **KataGo** (the vast majority of bot traffic on OGS) would need **minimal adaptation**, since it already speaks JSON natively via its analysis engine.
- **Legacy engines** would each need a small dedicated shim. Each shim is small, testable, and stable because it targets one engine with known behaviors.
- A **generic `gtp-ubp-bridge`** could handle the common case — essentially gtp2ogs minus the OGS-specific WebSocket layer, challenge management, clock reconstruction, and lifecycle management. A fraction of the current codebase.

Legacy engines remain in active (if niche) use — [#415](https://github.com/online-go/gtp2ogs/issues/415) shows a user running Fuego with GnuGo as an ending bot. But the active ecosystem is overwhelmingly KataGo, and the protocol should be designed for where the traffic is.

---

## Summary

gtp2ogs is not a translator. It is a **full reimplementation of game lifecycle management** that exists because GTP does not handle: asynchronous communication, connection management, game phase awareness, capability advertisement, clock management, scoring negotiation, session state, error recovery, or multi-engine coordination.

The adapter layer has become larger and more complex than the protocol it adapts. Its issue tracker is the requirements document for its replacement.

Because UBP shares a data model with UBF (the game record format layer), games played over UBP can be serialized directly to UBF documents — no lossy format translation, no ad hoc packed moves, no impedance mismatch between wire format and storage format.

---

## Appendix: Issue Index

| Category | Issues |
|----------|--------|
| Async/sync mismatch | [#18](https://github.com/online-go/gtp2ogs/issues/18), [#263](https://github.com/online-go/gtp2ogs/issues/263), [#13](https://github.com/online-go/gtp2ogs/issues/13), [#402](https://github.com/online-go/gtp2ogs/issues/402) |
| Reconnection / move loss | [#10](https://github.com/online-go/gtp2ogs/issues/10), [#139](https://github.com/online-go/gtp2ogs/issues/139), [#417](https://github.com/online-go/gtp2ogs/issues/417), [#337](https://github.com/online-go/gtp2ogs/issues/337) |
| GTP command inadequacy | [#68](https://github.com/online-go/gtp2ogs/issues/68), [#70](https://github.com/online-go/gtp2ogs/issues/70), [#65](https://github.com/online-go/gtp2ogs/issues/65), [#24](https://github.com/online-go/gtp2ogs/issues/24), [#75](https://github.com/online-go/gtp2ogs/issues/75) |
| Challenge/constraints | [#403](https://github.com/online-go/gtp2ogs/issues/403), [#428](https://github.com/online-go/gtp2ogs/issues/428), [#136](https://github.com/online-go/gtp2ogs/issues/136) |
| Timing/clock | [#85](https://github.com/online-go/gtp2ogs/issues/85), [#404](https://github.com/online-go/gtp2ogs/issues/404) |
| Process lifecycle | [#160](https://github.com/online-go/gtp2ogs/issues/160), [#409](https://github.com/online-go/gtp2ogs/issues/409) |
| Scoring | [#156](https://github.com/online-go/gtp2ogs/issues/156) |
| Multi-engine | [#154](https://github.com/online-go/gtp2ogs/issues/154) |
