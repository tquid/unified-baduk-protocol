# Unified Baduk Protocol — Specification

**Status:** Draft
**Date:** 2026-03-13

---

## Overview

The Unified Baduk Protocol (UBP) is an umbrella project comprising two layers:

- **Unified Baduk Format (UBF)** — a JSON-based data model for representing Go/Baduk game records, including moves, variations, analysis, and metadata. UBF replaces SGF and the various proprietary regional formats (GIB, NGF, UGF).

- **Unified Baduk Protocol (UBP)** — a JSON-based wire protocol for real-time communication between engines, servers, and clients. UBP replaces GTP and the ad hoc WebSocket/REST interfaces used by online servers.

### Design principle: a game record is a completed protocol session

UBF and UBP share a common data model. Every move, variation, and analysis result transmitted over UBP is already in UBF shape. When a game ends, the UBP session can be serialized to a UBF document by stripping the protocol envelope (request IDs, acknowledgments, heartbeats). No format translation is required.

This means:

- A **kifu app** only needs to understand UBF.
- An **engine wrapper** only needs to understand UBP.
- A **server** that does both gets a coherent story end-to-end, with no lossy conversion between wire format and storage format.

---

## Layer 1: Unified Baduk Format (UBF)

UBF is the data model. It defines how game records are represented as JSON documents.

### Design goals

1. **Minimal valid documents** — a kifu with just player names and a move list is valid UBF. Timestamps, analysis, metadata are all optional.
2. **AI analysis as a first-class citizen** — winrate, score estimates, principal variations, visit counts, ownership maps, and policy data have standard schema fields, not comment-string hacks.
3. **Numeric coordinates** — points on the board are `[x, y]` integer tuples, 0-indexed, origin at top-left. Display labeling is a client concern.
4. **Explicit move numbering** — every move carries a move number. The array provides ordering; the number provides identity.
5. **Clean variation trees** — explicit `main` and `variations` fields. No parenthesis nesting, no dummy nodes, no ambiguous main-line conventions.
6. **UTF-8 only** — JSON is UTF-8 by definition. No encoding declarations, no charset-dependent escaping bugs.

### Coordinates

All board coordinates are `[x, y]` integer tuples:

- **0-indexed**
- **Origin:** top-left corner of the board
- **x:** column, increasing rightward
- **y:** row, increasing downward

This matches SGF's axis orientation and how 2D arrays are indexed in every programming language. Display conventions (letter-number labels, numbered grid lines, Japanese numeral axes) are a client concern and are not part of the format.

A pass is represented as `null` (or an explicit `"pass"` string — TBD).

### Minimal document example

```json
{
  "ubf": 1,
  "players": {
    "black": { "name": "Honinbo Shusaku" },
    "white": { "name": "Gennan Inseki" }
  },
  "boardSize": 19,
  "moves": [
    { "n": 1, "color": "b", "point": [15, 3] },
    { "n": 2, "color": "w", "point": [3, 15] },
    { "n": 3, "color": "b", "point": [15, 15] }
  ]
}
```

### Full document structure (overview)

```json
{
  "ubf": 1,
  "metadata": {
    "event": "...",
    "date": "2026-03-13T10:00:00Z",
    "place": "...",
    "rules": "japanese",
    "komi": 6.5,
    "result": "B+R",
    "timeSystem": { ... }
  },
  "players": {
    "black": { "name": "...", "rank": "9d" },
    "white": { "name": "...", "rank": "9d" }
  },
  "boardSize": 19,
  "handicap": {
    "count": 0,
    "stones": []
  },
  "moves": [
    {
      "n": 1,
      "color": "b",
      "point": [15, 3],
      "timestamp": "2026-03-13T10:01:23Z",
      "timeLeft": 3540.0,
      "analysis": {
        "winrate": 0.52,
        "scoreLead": 0.3,
        "visits": 1200,
        "pv": [[3, 3], [15, 15], [3, 15]]
      },
      "comment": "The ear-reddening move."
    }
  ],
  "variations": [
    {
      "branchPoint": 45,
      "label": "AI suggestion",
      "moves": [
        { "n": 46, "color": "w", "point": [9, 9] }
      ]
    }
  ]
}
```

### What is optional

Almost everything. The minimum valid UBF document is:

```json
{
  "ubf": 1,
  "moves": []
}
```

Optional fields include: `metadata`, `players`, `handicap`, `timestamp` on moves, `timeLeft` on moves, `analysis` on moves, `comment` on moves, `variations`. A client that encounters unknown fields must preserve them (forward compatibility).

---

## Layer 2: Unified Baduk Protocol (UBP)

UBP is the wire protocol. It defines how engines, servers, and clients communicate in real time.

### Design goals

1. **Asynchronous and bidirectional** — JSON messages over WebSocket (or any bidirectional transport). No stdin/stdout synchrony assumptions.
2. **Explicit game phases** — setup, play, scoring, finished. The engine always knows what phase the game is in.
3. **Capability advertisement** — engines declare supported board sizes, rulesets, komis, and features at connection time.
4. **Move acknowledgment** — every move gets an ACK. Silent drops are detectable.
5. **Cancellation** — a pending computation can be cancelled without killing the process.
6. **Session resumption** — reconnection resumes from last acknowledged state, not from scratch.
7. **Full game state in every message** — an orchestrator can route requests to different backends without replaying command history.

### Message structure (overview)

```json
{
  "ubp": 1,
  "type": "move/submit",
  "requestId": "a1b2c3",
  "gameId": "game-42",
  "payload": {
    "n": 127,
    "color": "b",
    "point": [3, 3]
  }
}
```

All `payload` content uses UBF's data model. When the game ends, the accumulated payloads — stripped of `type`, `requestId`, and protocol metadata — form a valid UBF document.

### Protocol lifecycle (summary)

1. **Connect** — engine sends capability manifest.
2. **Game setup** — server sends `game/setup` with rules, komi, board size, handicap, time system.
3. **Play** — `move/request`, `move/submit`, `move/ack` messages. Clock updates via `time/update`.
4. **Scoring** — `scoring/propose`, `scoring/accept`, `scoring/dispute` messages for dead stone negotiation.
5. **End** — `game/end` with result. The full game state is a UBF document.

### Relationship to GTP

UBP replaces GTP entirely. For legacy engines, a lightweight `gtp-ubp-bridge` translates between the two — essentially gtp2ogs minus the OGS-specific WebSocket layer, challenge management, clock reconstruction, and lifecycle management.

---

## Evidence Documents

The case for UBP is documented in two companion files:

- **[gtp2ogs-evidence-for-ubp.md](gtp2ogs-evidence-for-ubp.md)** — Evidence from gtp2ogs's issue tracker demonstrating why GTP needs replacement as a protocol (Layer 2).
- **[game-formats-evidence-for-ubf.md](game-formats-evidence-for-ubf.md)** — Evidence from SGF, OGS, KataGo, and regional formats demonstrating why SGF needs replacement as a data format (Layer 1).

---

## Open Questions

- **Pass representation:** `null` vs `"pass"` vs `[-1, -1]`
- **Variation tree structure:** inline (nested within the move list) vs external (separate `variations` array with branch-point references)
- **Time system schema:** how to represent byoyomi, Fischer, Canadian, absolute, and no-time-limit cleanly
- **Extension mechanism:** how to allow server-specific or tool-specific fields without breaking interop
- **Schema language:** JSON Schema? TypeScript types as the canonical definition? Both?
- **Board size representation:** single integer (square boards) vs `[width, height]` tuple (rectangular boards, for generality)
