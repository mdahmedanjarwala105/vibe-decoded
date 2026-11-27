# Interview prep

Everything here must be specific to the learner's project, built from code
and history you've read. Generic answers are what interviewers hear all
day; specifics (real file names, real numbers from real runs, real bugs)
are what make a candidate memorable.

## Core pieces to produce (offer these in the final chapter)

1. **Elevator pitch (30 seconds):** problem → what you built → one
   interesting technical choice → one result (real number if the repo has one).
2. **Two-minute walkthrough:** follow the data flow from input to output,
   naming each component and one design choice per component.
3. **Design-choice table:** | choice | alternative | why this one | trade-off |
4. **Honest limitations + next steps:** 3–5 items.
5. **Q&A bank:** 10–20 questions with model answers (patterns below).
6. **Bug / challenge stories:** 2–4 STAR stories from git history.

Save them to `.learn/interview-prep.md` if the learner agreed to `.learn/`.

## Question bank patterns

Generate questions from these categories, filled in with the project's specifics:

- **Overview:** "Walk me through the architecture." "What happens when a user does X?"
- **Why:** "Why did you choose <tech/approach> over <alternative>?"
- **How:** "How does <component> work?" "What does <function> return?"
- **Scale:** "What breaks at 100× the data/users?" "Where's the bottleneck?"
- **Quality:** "How do you know it works?" "How did you test/evaluate it?"
- **Failure:** "What happens if <dependency> is down / input is malformed?"
- **Trade-offs:** "What did you give up by choosing X?"
- **Ownership:** "What would you change if you rebuilt it?" "What was hardest?"
- **AI-assisted honesty:** "Did you use AI to build this?" Model answer: yes,
  be honest, then show understanding: "I used Claude Code to move fast, then
  went through every component until I could explain and modify it myself;
  for example, I <real change/bug they understood>."

For each model answer: 2–5 sentences, cites the real component, mentions
one trade-off or number. Mark numbers with their source ("from
docs/EVAL_RESULTS.md", "from the run we did in chapter 5").

## Mock interview drill (`interview` mode)

1. Ask one question at a time, mixing easy and hard; start with "tell me
   about this project".
2. Wait for the learner's answer. Don't reveal the model answer first.
3. Feedback in this shape:
   - **Good:** what they got right (be specific)
   - **Missing:** the 1–2 most important gaps or wrong statements
   - **Stronger answer:** a model answer in 2–5 sentences
4. Occasionally ask a natural follow-up like a real interviewer
   ("why not just use X?", "how would you measure that?").
5. After ~5 questions, give a short summary: strengths, topics to review
   (with chapter numbers if a syllabus exists, otherwise the files or
   concepts), and offer to continue.

Interview mode works without a syllabus: do a quick recon (README, main
modules, git log) first, so the questions and model answers are specific.

## Bug and challenge stories (`stories` mode)

Mine git history for real stories:

```bash
git log --oneline -100
git log -i -E --grep='fix|bug|guard|regress|revert|broke|wrong|crash|edge|handle|workaround' --format='%h %ad %s' --date=short
git show --stat <hash>      # what changed
git show <hash> -- <file>    # the actual diff
```

Also look at tests added alongside fixes, TODO/FIXME/HACK comments, and
docs that mention problems or lessons learned.

Pick 2–4 stories with a clear before/after. Write each in **STAR** form:

- **Situation:** what the system was doing and what you noticed (the symptom)
- **Task:** what needed to be true instead
- **Action:** how you diagnosed it (what you looked at/measured) and the
  fix, with `file:line` and the commit hash
- **Result:** what changed, with the real number or test that proves it,
  plus the lesson learned

Then a 3-sentence spoken version. Rules:
- Only use what the commit, diff, tests and docs support. If the
  diagnosis steps aren't recorded, say "the commit doesn't record how it
  was found; you could say…" and keep it plausible and modest.
- The learner should be able to defend every sentence. Quiz them with one
  follow-up the interviewer would likely ask.
- If history is thin (one big initial commit), look for bugs recorded in
  docs, comments, tests or changelogs whose fix is visible in the code, and
  label them "recorded in <doc>, not in its own commit". Otherwise build
  "challenge" stories from design decisions and limitations, and say
  that's what they are.
- Label where each fact comes from: commit hash, `file:line`, a doc, or
  "our run just now".
