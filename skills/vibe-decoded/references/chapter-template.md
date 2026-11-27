# Chapter template

## Syllabus shape

Order chapters the way you would **build** the project from an empty
folder, so each chapter adds one working piece on top of the last.

```
00  The problem              what the project is for, who it helps, what "done" looks like
01  Architecture overview    the big picture: data flow diagram, the main modules, the stack
02… Components               one per major piece, in build order (data in → core logic → output)
N-2 Testing & evaluation     how we know it works: tests, evals, metrics, and their numbers
N-1 Limitations & next steps honest weaknesses and what you'd build next
N   Interview prep           elevator pitch, 2-minute walkthrough, Q&A, bug stories
```

Each syllabus row: `| 03 | Chunking | Split documents into small passages | radar/chunk.py |`

Good chapter boundaries follow the **data flow**: wherever data changes
shape (files → text → chunks → vectors → results → answer), there is
usually a chapter. Don't make a chapter per file; group files that do
one job.

## The 8 sections of a chapter

### 1. The problem
2–4 sentences. What would go wrong, or be impossible, without this piece?
Tie it to the previous chapter: "We now have X, but we can't yet Y."

### 2. In plain words
**In plain words:** one short paragraph, no jargon. Then
**Analogy:** one everyday comparison (library, kitchen, post office,
sorting mail…). Say where the analogy breaks if that matters.

### 3. The real code
Walk through the 1–3 most important excerpts. For each:
- the location: `path/file.py:40-62`
- the excerpt (trim boilerplate; keep it under ~25 lines)
- a line-by-line or block-by-block explanation in plain words
- define any new term inline the first time

Show how this code is called by the previous piece and what it hands to
the next one (inputs → outputs, with real types/shapes).

### 4. Run it
One small real experiment, chosen so the learner *sees* the concept (see
`experiments.md`). Show the exact command, the real output (trimmed), and
2–3 sentences on what the output means. Compare two things side by side
when possible: before/after, A vs B, good input vs bad input.

If it can't be run (needs a paid key, GPU, network, long build), say so,
give the command for the learner to run, and explain what they should
expect to see without inventing exact numbers.

### 5. Why this design
- What it does now, and 1–2 realistic alternatives
- The trade-off: speed, cost, accuracy, simplicity, privacy, effort
- Why the current choice is reasonable *for this project*
Look for clues in comments, docs, config values and commit messages; if
the reason isn't recorded, say "the repo doesn't say why; a good reason
would be…" rather than inventing history.

### 6. Limitations
2–4 bullets: what this piece can't do, where it fails, what's hard-coded.
For each, one line on how you'd improve it. These become strong interview
answers ("What would you do differently?").

### 7. Interview one-liner
**Interview one-liner:** one or two sentences the learner could say out
loud, using the correct terms, specific to their project, e.g.
"I split each paper into ~300-word overlapping chunks so retrieval returns
focused passages instead of whole PDFs, which keeps the prompt small and
the citations precise."

### 8. Check yourself
Two short questions: one "what/why" and one "what would happen if…".
Wait for answers before revealing; if they skip, give the answers.
Then: "Ready for chapter NN: <title>?"

## Worked mini-example (shape only; use the real project's content)

> ## 04 · Hybrid search
> **The problem.** Meaning-based search alone misses exact terms like model
> names ("Qwen3"), and keyword search alone misses paraphrases…
>
> **In plain words:** we ask two different searchers and merge their lists.
> **Analogy:** asking both a librarian who knows topics and one who knows
> the exact titles, then combining their recommendations.
>
> **The real code.** `radar/retrieve.py:55-80`, Reciprocal Rank Fusion…
>
> **Run it.** `python -c "..."` → keyword top-3 vs vector top-3 vs fused top-3 (real output)…
>
> **Why this design.** RRF needs no score calibration between the two…
>
> **Limitations.** Fixed k=60, no learned weights…
>
> **Interview one-liner:** "I combined BM25 and embedding search with
> reciprocal rank fusion, so exact terms and paraphrases both get found."
>
> **Check yourself.** 1) Why can't we just add the two scores? 2) What
> happens to a document only the keyword search finds?
