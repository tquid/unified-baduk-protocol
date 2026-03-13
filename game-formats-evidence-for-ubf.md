# Evidence from SGF, OGS, and the Ecosystem: Why the Unified Baduk Format is Needed

**Source:** SGF FF[4] specification, OGS/goban source code, KataGo analysis engine, community forums, and regional server formats
**Date compiled:** 2026-03-12

**Context:** This document supports the case for **UBF (Unified Baduk Format)** — the data model layer of the [Unified Baduk Protocol](spec.md) project. UBF defines how game records are represented as JSON documents. Its companion layer, UBP, defines the wire protocol for real-time engine/server communication ([evidence](gtp2ogs-evidence-for-ubp.md)). The two layers share a common data model: a game record is a completed protocol session.

---

## Executive Summary

SGF (Smart Game Format) was designed in 1987 and last updated in 2006. It is a custom text format with no standard parser, an encoding model that causes data corruption on modern systems, and no support for AI analysis data — the dominant use case in 2026.

Every modern tool that needs to store analysis data has invented its own incompatible SGF extension. Every regional server has its own proprietary format. OGS stores games internally as JSON and converts to SGF only for export — lossily. KataGo's analysis engine speaks JSON natively and is the de facto standard for structured Go data, but it is a query protocol, not a storage format.

The ecosystem is fragmented across at least seven incompatible formats, none of which can represent a modern AI-reviewed game without proprietary extensions. A unified format based on JSON with numeric coordinates would eliminate an entire class of interoperability problems.

---

## 1. SGF's Encoding Model Is Fundamentally Broken

The SGF spec never clarifies whether escaping operates at the character level or the byte level. This creates data corruption when files move between systems — which is exactly what happens when games are shared online.

### The CJK escaping problem

In Shift-JIS encoding, the character 余 (U+4F59) is encoded as bytes `97 5D`. The byte `5D` is ASCII `]`, so a byte-level parser sees a closing bracket mid-character and truncates the property value. The "fix" is to backslash-escape the `5D` byte, producing `97 5C 5D`. But if this file is later converted to UTF-8 by a web server or file transfer, the `97 5C` byte sequence becomes a different character entirely, leaving a stray `]` that breaks parsing.

Big5 encoding has the same class of problems. The bytes for 本因坊 (Honinbo) include `5D`, triggering identical corruption.

### The CA[] property trap

SGF files declare their charset with `CA[...]`, defaulting to ISO-8859-1 (Latin-1). When a system migration or web server converts files to UTF-8, the `CA[]` property still claims the old encoding. The file becomes internally contradictory and unparseable.

**UBF approach:** JSON is UTF-8 by definition. There is no encoding declaration because there is no encoding choice.

---

## 2. SGF Is a Custom Format With No Standard Parser

SGF is not XML, not JSON, not YAML, not S-expressions. It is a bespoke parenthesized format with context-dependent escaping rules, where the meaning of a backslash depends on whether the current property value is `Text`, `SimpleText`, `Number`, or `Double` — types that are syntactically identical and distinguishable only by knowing the property definition.

Every application that reads SGF must write its own parser. OGS has a ~300-line hand-written recursive descent parser. Sabaki has `@sabaki/sgf`. KaTrain has its own. SmartGo has its own. These parsers do not agree on edge cases.

As OGS's own documentation notes: "Smart Game Format (SGF) is a loosely defined file format, and as such, there are many varieties depending on the application that created them."

**UBF approach:** JSON has battle-tested parsers in every language. The format is not a source of bugs.

---

## 3. AI Analysis Data — The Biggest Gap

SGF FF[4] has no standard properties for winrate, score estimate, principal variation, visit count, ownership maps, or policy data. This is the single largest gap, because AI analysis is now the primary reason people save and share game records.

Every tool has invented its own incompatible extension:

| Tool | Approach | Properties |
|------|----------|------------|
| KaTrain | Custom SGF properties | `KT[]` (compressed analysis blob), `KTV[]`, `KTSID[]` |
| Go Review Partner | Custom SGF properties (.rsgf) | `WR`, `VN`, `MC`, `PN`, `PYO` |
| Sabaki | Custom SGF property | `SBKV[]` |
| Lizzie | Winrate appended to comment text | Data in `C[]`, unstructured |
| OGS | Separate JSON API, lossy SGF export | `JGOFAIReview` over WebSocket |

As noted on the OGS forum: "we can't exchange SGF files with AI reviews" across platforms. A review saved in KaTrain cannot be opened in Lizzie or Sabaki with analysis intact, and vice versa.

Meanwhile, KataGo's analysis engine outputs richly structured JSON:

```json
{
  "moveInfos": [{
    "move": "Q5",
    "visits": 1200,
    "winrate": 0.5521,
    "scoreLead": 1.32,
    "prior": 0.0841,
    "pv": ["Q5", "R5", "Q6", "P4"]
  }],
  "rootInfo": {
    "winrate": 0.5480,
    "scoreLead": 1.15,
    "visits": 5000
  }
}
```

This is the de facto standard for Go analysis data. It is JSON. It does not map to SGF. Every tool that bridges the two loses information.

**UBF approach:** Analysis data is a first-class part of the format, with a schema derived from what KataGo already outputs. No custom properties, no comment-string hacks, no lossy conversion.

---

## 4. The Variation Tree Syntax Is "Unfortunate"

This is a direct quote from Aeb van der Geer's authoritative [Notes on the SGF format](https://homepages.cwi.nl/~aeb/go/misc/sgfnotes.html). The problems:

### Inverted textual ordering

Variations near move 200 appear textually *before* variations near move 60, because variations branch off from the main line and the main line must be written first. Comments about a move and its sibling variations end up far apart in the file.

### Structural dummy nodes

To represent "(Actual game)(Possible sequel)" you need a dummy empty node:

```
(;Actual_game (;)(;Possible_sequel))
```

This is a parser wart with no semantic purpose.

### Deeply nested parentheses

A game with many variations produces deeply nested parenthetical structures that are difficult for humans to read and easy for implementations to get wrong. OGS at one point generated SGF that created a variation subtree for *every single move* — legal SGF, but it broke "go to end of game" in other programs ([OGS issue #2005](https://github.com/online-go/online-go.com/issues/2005)).

### The main-line ambiguity

SGF treats all children of a node as equal. The "main line" is the first child *by convention*, not by specification. OGS internally uses a `trunk_next` / `branches[]` model with an explicit `trunk: boolean` flag — a cleaner design that must be reconstructed from SGF's flat structure via `hoistFirstBranchToTrunk()`.

**UBF approach:** JSON's object and array structures naturally represent trees. A variation tree node is an object with explicit `main` and `variations` fields. No parenthesis nesting, no dummy nodes, no ambiguous main-line convention.

---

## 5. Coordinate System Fragmentation

The Go ecosystem uses at least four incompatible coordinate systems:

| System | Alphabet | Includes I? | Origin | Indexing | Max board |
|--------|----------|-------------|--------|----------|-----------|
| SGF | a-z, A-Z | Yes | Top-left | 0-based | 52×52 |
| GTP | A-Z | **No** | Bottom-left | 1-based (rows) | 25×25 |
| OGS wire | a-z | Yes | Top-left | 0-based | 26×26 |
| KataGo analysis | A-Z (GTP) | **No** | Bottom-left | 1-based (rows) | 25×25 |

GTP skips `I` to avoid confusion with `1` — a decision that cascades through every coordinate conversion in the ecosystem. OGS uses SGF-style coordinates but transmits them as both two-character strings (client-to-server) and numeric tuples (server-to-client), with a `decodeMoves()` function that handles six different input formats.

All of these are encoding a pair of small integers. The letter-based representations embed display conventions (Latin alphabet, specific axis labeling) into a wire format, creating conversion overhead that serves no purpose at the protocol level.

**UBF approach:** Coordinates are `[x, y]` integer tuples, 0-indexed, origin at top-left. Display labeling (letters, numbers, 一〜十九) is a client concern. Board sizes above 25 or 52 work without format changes.

---

## 6. OGS: Already JSON Internally, Lossy on Export

OGS stores games as JSON and converts to SGF only for download. This conversion is lossy and bug-prone:

### Data loss

- Time information (`BL`, `WL`, `OB`, `OW`) from imported SGF is silently discarded ([goban SGF parser](https://github.com/online-go/goban))
- Many standard SGF properties (`ST`, `AP`, `CA`, `FF`, `AN`, `CP`, `SO`, `US`, `IT`, `DD`, `VW`, `MN`, `PL`, `DO`) are dropped on import
- Chat messages containing analysis variations serialize as `[object Object]` in SGF comments ([OGS issue #1518](https://github.com/online-go/online-go.com/issues/1518))
- Territory markers (`TW`/`TB`) were not set in exported SGFs ([OGS issue #1349](https://github.com/online-go/online-go.com/issues/1349))

### Structural bugs

- All moves loaded from SGF get `edited = true` by default, causing them to serialize back as `AB`/`AW` (setup properties) instead of `B`/`W` (move properties) — captures don't work correctly in other editors
- AI review export uses setup properties instead of move properties for variation moves, and gets colors wrong ([OGS issues #1135, #1725](https://github.com/online-go/online-go.com/issues/1135))
- Every move gets wrapped in `(...)` variation markers even when there are no branches ([OGS issue #2005](https://github.com/online-go/online-go.com/issues/2005))
- Cannot model multiple edits in a single move node — SGF supports `;AB[aa][ab]AW[cc]` but OGS creates a separate tree node for each edit ([goban issue #152](https://github.com/online-go/goban/issues/152))
- Forked SGFs of forked games produce malformed initial state strings ([OGS issue #3145](https://github.com/online-go/online-go.com/issues/3145))

### The AdHocPackedMove problem

OGS's internal move representation is a positional tuple:

```typescript
type AdHocPackedMove = [
    number,   // x
    number,   // y
    number?,  // timedelta (ms)
    number?,  // color
    object?,  // extra (untyped bag)
];
```

This is not self-documenting, requires all preceding fields to access trailing ones, and the `extra` field is `{ [index: string]: any }` — no schema enforcement. OGS also has `JGOFMove` (a named-field object) and string-encoded moves, requiring a `decodeMoves()` function that handles all three transparently. The codebase includes error handling for corrupted data like `"!undefined"` appearing in move strings.

**UBF approach:** One representation. Named fields. Schema-validated. No "ad hoc" anything.

---

## 7. The Regional Format Archipelago

Beyond SGF, several proprietary formats exist with no official specifications:

### GIB (Tygem, Korea)

Reverse-engineered from Tygem game files. Moves are `STO` lines with positional fields: `STO 0 1 3 15` means color 1 (Black), at coordinates (3, 15). Komi is encoded as `GONGJE:value` (divided by 10). No official spec exists — all documentation comes from community reverse engineering.

### NGF (wBaduk, Korea)

An ASCII format with 12 header lines and move lines prefixed with `PM`. Move encoding uses a two-character counter (`AB`, `AC`...), a color character, then a four-character coordinate string. Must be converted to SGF for use in any other editor.

### UGF (Pandanet/IGS, Japan)

An INI-style format with `[Header]`, `[Data]`, `[Figure]` sections. Moves are formatted as `COORDINATES,PLAYER#,MOVE_NUMBER,TIME_SECONDS`. Has two coordinate types (`IGS` and `JPN`) that differ in axis orientation. Files can contain hex-encoded JPEG player photos in a `[Files]` section. UGZ files are LHA-compressed UGF.

### What they have in common

None of these formats are documented by their creators. All must be reverse-engineered. None support AI analysis data. None can represent variations. Converting between them and SGF is lossy. Yet they persist because the servers that use them predate SGF's adoption and have no incentive to change unilaterally.

**UBF approach:** A single format that all servers and clients can adopt, with a real specification, versioning, and a schema. Regional servers can add metadata in extension fields without forking the format.

---

## 8. Move Representation: Implicit Everywhere

Every format in the ecosystem uses implicit move numbering:

| Format | Move history representation |
|--------|---------------------------|
| SGF | Sequential `;B[pd];W[dd]` nodes — count from root |
| OGS gamedata | `moves: [[15,15,4454], [3,3,1605], ...]` — array index |
| KataGo analysis | `moves: [["B","Q4"],["W","D16"], ...]` — array index |
| GIB | `STO` lines in file order |
| NGF | `PM` lines with a two-char counter (not a real number) |

OGS's incremental move events *do* include a `move_number` field, but the bulk history does not — an inconsistency within a single system.

Implicit numbering means:

- Partial history transmission requires out-of-band context about the base index
- Move references in analysis, comments, or undo requests must be reconciled against the array they came from
- Debugging requires counting array positions
- Idempotent retransmission (critical for network protocols) requires external sequence tracking

**UBF approach:** Every move carries an explicit move number. The array provides ordering; the number provides identity.

---

## 9. What SGF Cannot Represent

A non-exhaustive list of things that have no standard SGF representation:

- **Per-move timestamps** (when the move was actually played, wall-clock time)
- **AI analysis** (winrate, score estimate, visit count, principal variation, policy, ownership)
- **Move categories** (blunder, mistake, inaccuracy, good, excellent — as computed by AI)
- **Fractional Ing-rule scores** ("B wins by 1⅚")
- **Timezone-aware dates** (DT[] stores a date string with no timezone)
- **Game lifecycle events** (begin, adjourn, resume, end — with timestamps)
- **Multi-language comments** (no language tagging)
- **Problem metadata** (type, difficulty, source, intended audience)
- **Conditional moves** (if-then move trees submitted in advance)
- **Engine identity** (which engine generated a move, at what strength)
- **Undo requests and their resolution**
- **Scoring negotiation** (dead stone proposals, disputes, acceptance)

The SGF Wishlist on Sensei's Library documents community requests for many of these features. SGF development has been "sleeping" since 2006. None have been implemented.

---

## 10. Previous Replacement Attempts

Several JSON-based alternatives have been proposed. None achieved adoption:

| Format | Origin | Status | Why it didn't take hold |
|--------|--------|--------|------------------------|
| JGF (JSON Game Format) | ngGo project | Proposal | Mirrors SGF semantics in JSON — solves parsing but not the data model |
| JSON SGF (Gist) | Community | Proposal | Direct SGF-to-JSON mapping — inherits SGF's limitations |
| GoGui/Jago XML | GoGui | Semi-formal | XML verbosity; no ecosystem adoption |
| XGF (XML Game Format) | red-bean.com | Draft v0.1 | Abandoned; XML fell out of favor |
| JGOF (OGS) | OGS/goban | Internal | Never published as a standalone spec; OGS-specific |

The common failure mode is designing a *container format* (how to serialize a game tree) without addressing the *data model* (what a modern game record needs to contain). Transliterating SGF into JSON solves the parsing problem but not the analysis gap, the coordinate fragmentation, or the missing metadata.

**UBF approach:** Design the data model first — what does a complete game record look like in 2026, with AI analysis, structured metadata, and network protocol integration? Then serialize it as JSON.

---

## Summary

SGF is a 1987 format with a broken encoding model, no standard parser, no AI analysis support, and a variation syntax described as "unfortunate" by its own experts. OGS stores games as JSON internally and converts to SGF lossily. KataGo speaks JSON natively. Regional servers use undocumented proprietary formats. Every modern tool has invented its own incompatible extension for the data that matters most.

The ecosystem has already moved to JSON in practice. What it lacks is agreement on a shared schema — one format that can represent a game with analysis, metadata, and variations without proprietary extensions or lossy conversion. UBF aims to be that schema, and because it shares a data model with UBP (the wire protocol layer), a game played over UBP can be serialized to a UBF record with no format translation — eliminating the SGF-to-internal-JSON conversion bugs that plague OGS and every other server.

---

## Appendix: Source Index

| Source | URL |
|--------|-----|
| SGF FF[4] Specification | https://www.red-bean.com/sgf/ |
| Notes on the SGF format | https://homepages.cwi.nl/~aeb/go/misc/sgfnotes.html |
| Sensei's Library — SGF | https://senseis.xmp.net/?SmartGameFormat |
| Sensei's Library — SGF Wishlist | https://senseis.xmp.net/?SGFWishlist |
| OGS Forum — SGF for AI data | https://forums.online-go.com/t/10-years-long-no-one-interested-in-updating-gtp-2002-sgf-2006-for-ai-2016-output-data/59218 |
| OGS Forum — SGF file format | https://forums.online-go.com/t/sgf-file-format/4151 |
| OGS goban repository | https://github.com/online-go/goban |
| OGS online-go.com issues | https://github.com/online-go/online-go.com/issues |
| KataGo Analysis Engine | https://github.com/lightvector/KataGo/blob/master/docs/Analysis_Engine.md |
| JGF specification | https://github.com/adamreisnz/ngGo/blob/master/JGF.md |
| Sabaki | https://github.com/SabakiHQ/Sabaki |
| KaTrain | https://github.com/sanderland/katrain |
| UGF format reference | https://homepages.cwi.nl/~aeb/go/misc/ugf.html |
| Sensei's Library — NGF | https://senseis.xmp.net/?NGF |
| KGS JSON Protocol | https://www.gokgs.com/json/protocol.html |
