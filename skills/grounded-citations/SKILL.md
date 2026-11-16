---
name: grounded-citations
description: "Ground answers and documents in cited, verifiable sources."
---

# Grounded Citations

Every claim taken from an outside source gets an inline numbered citation and a
`Sources:` list. A ledger script owns the `url → [n]` mapping, so numbers and
URLs come from retrieval, never from memory: the model only emits small integers
it was handed. For high-stakes work the same ledger is a fact-checking chain:
verbatim quotes are attached to each source (rejected unless they literally
appear in the fetched page text), model-knowledge claims are flagged
`[unverified]`, and `verify --evidence` fails a draft whose cited sources carry
no evidence.

Covers chat answers, written documents (markdown, PDF, docx, slides) and research
reports, not academic BibTeX pipelines (`references/citation-formats.md` for
output targets).

## When to use

Whenever an answer or artifact rests on information you fetched rather than knew:
research, comparisons, news summaries, "current state of X", any deliverable
written to disk that reports outside facts, anything the user will want to
check, multi-source synthesis with conflicting sources. Skip inline citations
when retrieval is incidental to another task (a quick syntax or version lookup
mid-coding), casual conversation or creative writing.

## Commands

`scripts/sources.py` is stdlib-only Python 3. The ledger is
`${XDG_CACHE_HOME:-~/.cache}/citations/ledger.json`; override per task with
`--ledger <path>` or `CITATION_LEDGER`. `add` is idempotent and URL-normalized,
so the same page keeps its id across many search/extract rounds.

```bash
S=~/.claude/skills/grounded-citations/scripts/sources.py
python "$S" reset                                  # fresh ledger for a new task
python "$S" add <url1> [<url2> ...] [--title T]    # prints [n] per source
python "$S" ingest results.json                    # register from JSON tool output
python "$S" quote <id> --text "exact wording" --from page.txt   # attach evidence
python "$S" list [--json]
python "$S" render [--style markdown|plain|footnotes|bibtex|evidence] [--only 1,3] [--cited-in draft.md | --replace-in draft.md]
python "$S" verify draft.md [--strict] [--min-coverage 0.6] [--evidence]
```

## Procedure

1. **Reset the ledger** at the start of a task that will produce a grounded
   answer or document. Skip it when continuing work whose ids are already in a
   draft, to keep the numbering stable.
2. **Register every source at retrieval time**, before writing prose: after each
   WebSearch / WebFetch / browser / fetch, pass the URLs to `add` (or pipe the raw
   JSON through `ingest`). Registering later, from memory, is the failure this
   skill exists to prevent.
3. **Cite while drafting.** Put the bracketed id(s) right after each sentence the
   source supports: `Ice floats because it is less dense than liquid water.[1][2]`
   - No space before the bracket; each id in its own brackets; max 3 per
     sentence; per sentence, not one dump at the end.
   - Only ids the ledger returned. Claims from your own knowledge get no citation.
   - Conflicting sources: present both readings, each with its own id.
   - Quote figures, dates and names as the source states them; flag gaps ("no
     source found for X") instead of smoothing them over.
4. **Append the Sources block** with `render --cited-in <draft>`, so the id → URL
   mapping is generated, not retyped. Pick `--style` and placement per
   `references/citation-formats.md`.
5. **Verify before delivering:** `verify <draft>` exits non-zero on unknown ids,
   on a Sources block that disagrees with the ledger, or (with `--min-coverage`)
   on thinly cited prose. Read the warnings even at exit 0: uncited registered
   sources usually mean a claim lost its attribution during editing.
6. **Chat answers** follow the same steps with the draft in the reply; for a
   short answer render the block with `render --only <ids>`.

## Multi-platform sweeps

"What are people saying about X" is not one WebSearch. Fan out across source
types (open web, community threads via WebFetch of the thread URL, blogs and
changelogs, video via its transcript, code via `gh search repos|issues`),
register every URL from every route, and attribute each claim to the platform it
came from. A Reddit thread is evidence that users *report* something, not that
it is true: pair it with a primary source or label it as sentiment. Report
per-platform coverage gaps ("Reddit search returned nothing newer than March")
rather than silently narrowing to what worked.

## Fact-checking mode

For medical, legal, financial, safety or disputed claims, or when the user asks
for fact-checking, upgrade from citations to evidence:

1. **Attach a verbatim quote per source.** Save the extracted page text to a file
   and attach the sentence(s) carrying each claim:
   `python "$S" quote 1 --text "Ice is about 9% less dense than liquid water." --from page1.txt`.
   The quote is rejected unless it appears verbatim in that text (insensitive to
   whitespace, case and markdown markup, so link syntax in the extract does not
   matter). Copy-paste from the fetched text; never retype or paraphrase, and
   never quote from a search-result snippet.
2. **Flag model-knowledge claims `[unverified]`** instead of citing them:
   `The refactor likely predates the 2.0 release.[unverified]`. `--min-coverage`
   counts them as covered (the goal is declared provenance, not a citation on
   every sentence). Check what can be checked; a deliverable dominated by
   `[unverified]` needed more retrieval, and says so in its summary.
3. **Cross-check disputed facts against a second independent source.** When two
   sources disagree, cite both with their quotes and say which you weight and
   why. One source is reporting; two independent ones are corroboration.
4. **Gate and render:**
   ```bash
   python "$S" verify report.md --evidence --min-coverage 0.5
   python "$S" render --style evidence --replace-in report.md
   ```
   `--evidence` fails any cited source without a quote; the `evidence` style prints
   each source's quotes under its URL. `--replace-in` rewrites an existing Sources
   block in place (idempotent); `--cited-in` prints to stdout. Both emit `## Sources`
   (`--style plain` emits `Sources:`).

`--min-coverage` = sentences with declared provenance (`[n]` or `[unverified]`) /
prose sentences (4+ words, after dropping the Sources block, headings, table rows,
fenced code). Run `verify` without a threshold first and read the `info: stats:`
line before picking a number.

## Pitfalls

- **Registering after writing**, or reconstructing the ledger from the draft,
  brings back the hallucinated-URL risk the numbering removes.
- **Renumbering mid-task.** Ids are ledger identities: never hand-edit them in a
  draft, `reset` only between tasks.
- **Retyping URLs or hand-editing the Sources block.** Always `render`
  (`--replace-in` for an existing block); a hand-typed URL is an unverified claim.
- **Citing a search snippet as if you read the page.** A snippet supports only what
  it says; WebFetch the page first when the claim needs the body.
- **Over-citing.** Three ids per sentence is the ceiling.
- **Citations inside code/config artifacts.** Provenance goes in prose, doc
  headers, commit messages, not in generated code.
- **Parallel subagents** each have their own working directory: point them all at
  one ledger with `--ledger` / `CITATION_LEDGER` if their outputs get merged, or
  their ids collide.
- **`[unverified]` as an escape hatch.** It marks the rare claim that genuinely
  cannot be sourced.
- **Paraphrasing into `quote --text`.** The verbatim check rejects it; find the
  actual sentence instead of rewording until it matches.

Final gate: `python "$S" verify report.md --strict --min-coverage 0.5`. Green means
every `[n]` exists in the ledger, the Sources block lists exactly the cited ids with
the ledger's URLs, and the cited share meets the threshold.
