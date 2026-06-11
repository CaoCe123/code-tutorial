# Template — Phase 2: Per-file line-by-line deep-dive

> Copy this skeleton once **per source file**, in dependency order (doc 01, 02, …). Replace every `<...>` placeholder. The fixed structure is intentional: readers learn the rhythm and know where to look.
>
> **Verify line numbers against the source before writing them.**

---

```markdown
# Line-by-line ⟨NN⟩: `<path/to/file.ext>`

> Source file: [<path/to/file.ext>](<relative-link-to-source>)
>
> This is file **NN** in the recommended order. <One paragraph: what this file is,
> why it's read at this point (what it depends on that you've already covered, and
> what depends on it next).>

---

## Before we start (only in early docs)
<For the first doc or two, seed the 2–3 most basic concepts the reader needs, in plain
language with analogies. Later docs skip this — they assume earlier docs were read.>

---

## Lines <a–b>: <what this chunk does>

```<lang>
<the real code, quoted in a small chunk>
```

- <plain-language, line-by-line explanation>

> **「Syntax mini-lesson」: `<construct>`**
> <Explain this language construct from scratch — what it is, why it's here, a tiny
> standalone example. Do this the FIRST time the construct appears anywhere in the series.
> Later occurrences just say "recall doc XX".>

<… repeat chunk-by-chunk through the whole file, in source order …>

---

## Chapter recap
- <what this file does, in 2–4 plain-language bullets>
- <how it connects to the file(s) before/after it>

## Syntax checklist (new / reinforced this chapter)
- `<construct>` — <one-line reminder> (first taught here / recall doc XX)
- `<construct>` — <…>
- …

---

Next: [doc ⟨NN+1⟩ · `<next file>` →](<NN+1>-<slug>.md)
```

---

## Maintain a series index (README) alongside the docs

Keep one `README.md` in the tutorial folder with:

```markdown
# <Project> line-by-line series · index

> Start with [00 · the journey of one <action>](00-<slug>.md) — the flow main-line.

## Reading order / progress
| # | Doc | Source file | Status |
|---|---|---|---|
| 00 | [The journey](00-<slug>.md) | (flow main-line) | ✅ |
| 01 | [<file>](01-<slug>.md) | `<path>` | ✅ |
| 02 | [<file>](02-<slug>.md) | `<path>` | ⬜ |
| … | | | |

## Syntax learning map (construct → where first taught)
- `<construct>` — doc 01
- `<construct>` — doc 03
- … (so a reader who forgets one can jump straight back)

## Reading tips
1. Read strictly in order — each doc assumes the prior ones.
2. Keep the source open beside the doc.
3. Stuck on syntax? Use the map above to find where it was first taught.
```

---

## Style guidance (what made these work)

- **Small chunks.** Quote a few lines, explain, move on. Never paste a whole file then explain.
- **One mini-lesson per new construct, once.** The first time only; afterwards cross-reference.
- **Plain words before jargon.** "a label that says what shape the data is" before "type annotation".
- **Be honest about messy reality.** If a file is a stub, or contradicts its comment, say so.
- **End every doc pointing forward.** The reader should always know what's next.
