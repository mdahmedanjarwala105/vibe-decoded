# Course page (`course` mode)

Build one self-contained HTML page holding the whole course, with a
checkbox per chapter whose state is saved in the browser (localStorage),
so the learner can study offline and track progress.

## Steps

1. Make sure the syllabus exists (run Setup if not). The page should cover
   every chapter; for chapters not yet taught in conversation, write them
   now following `chapter-template.md`. This is long: write chapter by
   chapter, re-reading the relevant files for each, and keep the same
   rules (real `file:line`, no invented numbers). Outputs of experiments
   must come from real runs; if you didn't run one, include the command
   and say "run this to see the output".
2. Copy `assets/course-template.html` (in this skill's folder, beside
   `references/`) to `.learn/course.html` and fill it in:
   - replace `{{PROJECT_NAME}}`, `{{SUBTITLE}}` and `{{REPO_SLUG}}` (the
     repo folder name; it keys the saved progress)
   - replace `{{CHAPTERS}}` with one `<section class="chapter" id="ch-NN">`
     block per chapter, following the commented example in the template;
     the `<h2>` must read `NN · Title` (the nav is built from it)
   - replace `{{GLOSSARY}}` with `<dt>Term</dt><dd>definition</dd>` pairs
   Escape `<`, `>` and `&` inside code blocks.
3. Tell the learner the path and how to open it
   (`open .learn/course.html` on macOS, `xdg-open` on Linux, or double-click).
4. If the environment offers a way to publish a page (for example an
   Artifact tool in the Claude app), offer it as an option, but don't
   publish without asking. Pages start private only if the tool says so.

## Content rules for the page

- Same 8 sections per chapter, same labels (**In plain words:**,
  **Analogy:**, **Interview one-liner:**).
- Code excerpts carry their `file:line` reference in the caption.
- The final chapter holds the interview kit: elevator pitch, 2-minute
  walkthrough, Q&A (use `<details>` so answers are hidden until clicked),
  and STAR stories.
- Keep the page readable on a phone: the template handles layout; don't
  add wide tables with more than 4 columns.
