---
name: devnote
description: Incremental dev notebook — a top-of-file current-state snapshot plus bottom-of-file append-only history blocks, meant to replace /compact.
argument-hint: <Topic to focus on when writing the note>
allowed-tools: Write, Edit, Read, Bash
---

# Incremental Dev Notebook

## Core concept

Replace `/compact`'s black-box compression with a human-readable dev notebook. `/compact` cuts by length and doesn't know what matters; a developer does — the key decisions, the wasted detours, the gotchas that must never be hit again. `/devnote` makes that judgment explicit: Claude extracts what matters into `DEVNOTE.md`, so the next session can pick up just by reading one file.

## File structure

`DEVNOTE.md` opens with a title and one-line intro, then two parts:

1. **SNAPSHOT** (top, overwritten each run): the current latest state — read this alone to know "what it looks like now".
2. **HISTORY** (bottom, append-only): one timestamped block per run, each with the same four `###` sub-sections (done / decisions / gotchas / open problems), that run's delta only — read top-to-bottom to know "why it ended up this way".

SNAPSHOT decisions and gotchas carry a `(see HISTORY [<timestamp>])` back-pointer: the summary lives in SNAPSHOT, the full story in the matching HISTORY block. Deltas-only means the file never blows up.

On first creation, lay down the header before anything else:

```markdown
# DEVNOTE - <project name>

> Incremental dev notebook, replaces `/compact`. **SNAPSHOT** (top): current latest state, overwritten — read here to know "now". **HISTORY** (bottom): timestamped blocks, append-only — read down to know "why".
```

---

## Steps

### 1. Locate and read

1. `Bash` `pwd` — confirm project root
2. `Read` `<cwd>/DEVNOTE.md` — treat as first-time creation if absent
3. `Bash` `date "+%Y-%m-%d %H:%M"` — local timestamp

### 2. Diff the state (the key step)

This determines note quality. Don't dump the conversation — extract "what happened since the last note that the next person needs". Compare the last SNAPSHOT against where the conversation actually got to, and find this run's delta:

- Goal: what got done, how far it moved
- Decisions: what was chosen, what was dropped, and why
- Gotchas: quirks, errors, workarounds — so nobody re-hits them
- Open problems / blockers: where to pick up next

Principles:

- **Deltas only** — if the last note covered it and nothing changed, skip it
- **Why over what** — the reasoning can't be reconstructed from code; the code can
- **Keep detours** — "tried A, failed because B" saves the next person the re-walk
- **Filter noise** — pure exploration and overturned attempts don't belong
- **No real delta?** Say so and ask before writing — don't manufacture content

If an argument (`$ARGUMENTS`) is given, use it as the block's topic and center the delta on it.

### 3. Overwrite SNAPSHOT (top)

Rewrite the top section to reflect the current state. Overwrite, not append — it only ever shows the present.

```markdown
---

## SNAPSHOT - Current state
<!-- Overwritten on every /devnote. Reflects only the latest state as of now. -->

**Last updated**: <timestamp>

### Requirement status
- [x] <completed item, one line each; may carry inline code / details>
- [ ] <in-progress / to-do item>

### Open problems
- **<problem>** (<timestamp>): <the problem stated in full — current hypothesis, what's blocked, and why. Multiple sentences are fine; this is where a reader learns what's genuinely unresolved.>

### Key technical decisions (currently in effect)
> Decisions made over time that still hold. Overturned ones are not listed.
- **<decision>**: <the conclusion plus enough reasoning to act on it without re-deriving — what was chosen, the rule it establishes, what it rules out. As long as it needs to be.> (see HISTORY `[<timestamp>]`)

### Known gotchas (still watch out)
> Gotchas hit before that could still bite. Ones that can no longer recur are not listed.
- **<gotcha>**: <what it looks like and the guardrail against it.> (see HISTORY `[<timestamp>]`)
```

- Entries are as long as they need to be — a decision reader must be able to act without re-deriving it. Don't cram into one line if the reasoning matters; that's what separates a useful snapshot from a bare index.
- List only what's **still live**. Drop overturned decisions and resolved gotchas — their record stays in HISTORY, nothing is lost.
- Back-pointer timestamp = the HISTORY block that first recorded the entry, minute-precision `[YYYY-MM-DD HH:MM]`.
- Empty sections keep their heading, so a reader sees "empty" vs "forgotten".
- SNAPSHOT must stand alone: readable without HISTORY, back-pointers followed only when the deeper "why" is needed.

### 4. Append a HISTORY block (bottom)

`Edit` a new block onto the bottom (or `Write` on first creation). Only this run's delta; **never touch prior blocks** — history is an immutable trail.

First-time creation adds the section header:

```markdown

---

# HISTORY
<!-- Append-only. One block per /devnote, this run's delta only. Do not modify existing blocks. -->
```

Every run appends exactly one block, and the block is **always** structured: a `## [<timestamp>] - <topic>` heading followed by the four `###` sub-section headings below, in this order. Do not collapse the delta into a single paragraph under the timestamp — the sub-headings are what let a reader jump straight to "what changed" vs "what was decided" vs "what broke". Copy the four headings verbatim even when a section is thin; if a section genuinely has nothing this run, keep the heading and write `- none` under it rather than dropping it, so the block shape stays constant across every entry.

```markdown

## [<timestamp>] - <topic, from argument or auto-summarized>

### What was done (delta)
<Prose: what actually changed this run and why it was worth doing. Written for someone who picks up later but wasn't in the conversation.>

### Key decisions this run
- **<decision>**: <what was chosen, the reasoning, what it rules out. This is the full story that SNAPSHOT's one-liner back-points to.>

### Gotchas hit this run
- **<gotcha>**: <what happened, root cause, the workaround / guardrail.>

### Open problems left
- **<problem>**: <what's still unresolved and the current hypothesis.>
```

The bracketed `[<timestamp>]` heading is what SNAPSHOT's back-pointers resolve to, so use the same minute-precision stamp. Within a sub-section, prose over terse bullets — spell out the causality; that narrative is HISTORY's whole value over SNAPSHOT.

### 5. Report back

Concise list so the user can confirm the note caught the right things:

- File path (flag if newly created)
- Which SNAPSHOT sections changed (requirement status / open problems / decisions / gotchas)
- New HISTORY block heading + timestamp
- Any judgment calls (things deliberately left out) + why

---

## Boundaries

- `DEVNOTE.md` is human-readable prose — no compression style.
- Only overwrite SNAPSHOT; only append HISTORY. Never modify existing HISTORY blocks.
- Don't dump raw conversation — that's just another black box. Value is in extraction, not transcription.
