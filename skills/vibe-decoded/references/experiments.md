# Designing "Run it" experiments

The experiment is where concepts click. A good one is **small, real, fast,
safe, and comparative**: the learner sees two things side by side and
the difference teaches the idea.

## Ground rules

- **Use the project's own code and data.** Import their functions; don't
  re-implement the idea in a toy script unless the project can't run.
- **Small inputs.** One document, three queries, ten rows. Trim output to
  what matters (`head`, slicing, printing only key fields).
- **Fast.** Aim for under 30 seconds. Warn if it'll take longer.
- **Safe without asking:** reading files, running unit tests, calling pure
  functions, local models already set up, read-only DB queries on local
  dev data, `--help`, `--dry-run`.
- **Ask first:** paid API calls, network access, anything over ~1 minute,
  installing packages, writing outside `.learn/`, migrations, sending
  messages/emails, anything that needs secrets.
- **Use the project's environment.** Find how they run things (README,
  `Makefile`, `package.json` scripts, `uv run`, `poetry run`, `.venv`,
  `npm run`) and use that.
- **Avoid side effects.** Useful recipes: Python `uv run --no-sync`,
  `PYTHONDONTWRITEBYTECODE=1`, `pytest -p no:cacheprovider`;
  `HF_HUB_OFFLINE=1` for Hugging Face models; Node `npm run` rather than
  `npm install`. If opening the project's database or vector store would
  write to it (lock files, migrations), copy the data folder into `.learn/`
  and point the project at the copy (an env var or config flag), if one
  exists.
- **Partial runs count.** If one half of a comparison can't run (e.g.
  keyword search works but the embedding model is missing), run the half
  that works, show the real error for the other half, and give the command
  for the full comparison.
- Put throwaway scripts in `.learn/experiments/` (or a temp dir) and show
  the learner the script, so they can rerun and tweak it.
- If it fails, show the real error and explain it; errors teach too.
- Report the numbers exactly as printed. Never round them into something
  more impressive, never fill in missing ones.

## Patterns that work

| Concept | Experiment |
|---|---|
| Any transformation step | Print input → output for one real example (e.g. raw text → chunks, request → parsed object) |
| Two approaches | Same inputs through A and B, results side by side (keyword vs semantic search; cache hit vs miss; old vs new prompt) |
| A score or threshold | Show scores for 3–5 inputs that should pass and 3–5 that shouldn't; point out where the threshold sits |
| Ranking / sorting | Show order before and after the step (e.g. before/after reranking), with rank movement |
| Data shape | Print `len`, type, shape, first item: "384 numbers", "1,204 rows", "nested JSON with keys…" |
| Error handling / validation | Feed one bad input and show what happens |
| Performance claim | Time it once with a small input; say it's one rough measurement |
| Tests | Run the relevant test file; then (optionally) break one line on purpose in a temp copy to show the test catching it, and restore it |
| Config | Change one setting via env var or argument (not by editing their files) and compare output |

## By project type

- **Web app / API:** start the dev server only if quick; otherwise call the
  handler or service function directly. Use `curl` against localhost. Show
  request → response. For frontends, trace one user action through
  component → API call → backend → DB.
- **CLI tool:** run the command on a tiny input; show `--help`; show one
  error case.
- **Data / ML / AI:** run one item through the pipeline; print
  intermediate shapes and scores; compare two queries or two inputs. For
  LLM calls, show the actual prompt sent and the raw reply. Use local
  models if the project has them; ask before calling paid APIs.
- **Library:** call its public function in a 5-line script; show one edge case.
- **Mobile / desktop UI:** explain via the code path; run unit tests; launch
  only if the learner wants to and it's quick.

## When the project's own code can't run

Common causes: a model cache was cleared, a service (database, vector
store, local LLM server) isn't running, or a dependency isn't installed.
Try, in order:

1. Show the real error and explain it in plain words.
2. Look for a local, offline way that uses the same thing: the same model
   weights in another local cache (e.g. `~/.cache/huggingface`), a
   service the learner can start with one command (ask first), or a
   lower-level function that skips the missing piece.
3. If you use a stand-in, say exactly what differs from the project's
   real code path, and sanity-check it against a number already recorded
   in the repo (docs, tests, eval results) if there is one.
4. Otherwise give the command the learner can run once it's fixed (e.g.
   "run `<download/start command>` with internet, then rerun this").

## When nothing can run

Say so plainly ("this needs an OpenAI key, which I won't use without
asking"). Give the exact command for the learner to run. Describe *what to
look for* in the output, not invented values. Fall back to reading the
tests: they often contain real example inputs and expected outputs you can
quote with `file:line`.
