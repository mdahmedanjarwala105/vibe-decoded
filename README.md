# learn-codebase

**A Claude Code skill that teaches you the project you vibe-coded, so you can explain it in an interview as if you built every line yourself.**

You built something real with an AI assistant. It works. But if an interviewer asked *"walk me through the architecture"*, *"why did you choose X?"* or *"tell me about a bug you fixed"*, could you answer?

`learn-codebase` turns Claude into a patient senior engineer who reads **your** repository and teaches it back to you, chapter by chapter, in the order you'd build it from scratch.

## What it does

- **Reads your actual code first.** It reads the README, manifests, entry points, core modules, tests and git history, and then writes a syllabus in build order: the problem → architecture → each component → testing → limitations → interview prep.
- **Plain words first.** Every chapter starts with *In plain words* and an *Analogy* before any jargon. Every term gets defined and added to a glossary.
- **Your real code.** It shows short excerpts with `file:line` references and explains them line by line.
- **Real runs, real numbers.** It runs small experiments on your own code and data, like keyword vs semantic search side by side, or scores before and after a reranker, and shows the real output. It never invents numbers. It asks before anything paid, slow or networked.
- **The why, and the honest limits.** For each choice you get the alternatives and trade-offs, plus what the component *can't* do and how you'd improve it.
- **Interview-ready.** Every chapter ends with an *Interview one-liner*. Separate modes give you a mock interview with feedback, and *"tell me about a bug you fixed"* stories built from your git history in STAR form (Situation, Task, Action, Result).
- **Follow-up questions at your level.** Ask "wait, what's an embedding?" and you get a short answer grounded in your project.
- **Optional course page.** It can produce one offline HTML page with every chapter and a progress tracker.

Progress is saved in a `.learn/` folder in your project (it asks first), so you can stop and pick up later.

## Install

### Option 1: Plugin marketplace (recommended)

In Claude Code:

```
/plugin marketplace add mdahmedanjarwala105/learn-codebase
/plugin install learn-codebase@learn-codebase
```

Restart Claude Code if the skill doesn't show up straight away.

### Option 2: Copy the skill by hand

```bash
git clone https://github.com/mdahmedanjarwala105/learn-codebase
mkdir -p ~/.claude/skills
cp -R learn-codebase/skills/learn-codebase ~/.claude/skills/
```

### Option 3: Claude.ai / Claude desktop app

Zip the `skills/learn-codebase` folder and upload it under **Settings → Capabilities → Skills**. Claude can only run experiments where it has a code-execution environment with your project in it, so Claude Code is the best fit.

## Use

Open Claude Code **inside the project you want to learn** and run:

| Command | What happens |
|---|---|
| `/learn-codebase` | First time: reads the repo and builds your syllabus. Later: continues where you left off |
| `/learn-codebase next` | Teaches the next chapter |
| `/learn-codebase chapter 4` | Jumps to a chapter |
| `/learn-codebase explain <concept>` | A short, beginner-level answer grounded in your code |
| `/learn-codebase interview` | Mock interview: one question at a time, with feedback and a stronger model answer |
| `/learn-codebase stories` | Bug and challenge stories from your git history, in STAR form |
| `/learn-codebase quiz` | Five mixed questions on what you've covered |
| `/learn-codebase course` | Builds `.learn/course.html`, the whole course on one page with progress tracking |
| `/learn-codebase status` | Shows your syllabus with progress |

You don't have to use the commands. Saying *"teach me this project"* or *"help me explain this codebase in interviews"* also works.

**Tips**

- Say what you already know and when your interview is ("I know basic Python, interview in a week"), so it can set the depth.
- Ask "simpler" or "shorter" any time.
- Answer the *Check yourself* questions out loud. That's the interview rehearsal.
- Add `.learn/` to `.gitignore` unless you want to commit your notes.

## What a chapter looks like

Every chapter follows the same 8 steps:

1. **The problem:** what breaks without this piece
2. **In plain words** + **Analogy**
3. **The real code:** excerpts with `file:line`, explained
4. **Run it:** a small live experiment with real output
5. **Why this design:** alternatives and trade-offs
6. **Limitations:** what to admit honestly, and how you'd fix it
7. **Interview one-liner**
8. **Check yourself:** two quick questions

## Safety

- It **doesn't change your code**. If it spots a bug, it tells you (a great interview story) and only fixes it if you ask.
- It runs only cheap, local, read-only experiments without asking. Paid APIs, network calls, long jobs, installs and database writes need your OK.
- It never prints secret values from `.env` or config files.

## Repository layout

```
.claude-plugin/
  plugin.json          plugin manifest
  marketplace.json     makes this repo installable as a marketplace
skills/learn-codebase/
  SKILL.md             the workflow and rules
  references/          chapter template, experiment patterns, interview prep, course page
  assets/              course page HTML template
```

## Origin

This skill grew out of learning [Research Radar](https://github.com/mdahmedanjarwala105/research-radar), a local agentic RAG system over arXiv papers built with Claude Code. Real experiments made the concepts click: keyword vs meaning search on real queries, a reranker reordering real results, a text turning into 384 real numbers. So did an interview one-liner after every idea. This skill packages that teaching style for any project.

## Contributing

Issues and pull requests are welcome, especially example sessions on different kinds of projects (web apps, mobile, data pipelines) and improvements to the experiment patterns.

## License

MIT
