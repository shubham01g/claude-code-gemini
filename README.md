# GEMINI: my Antigravity setup + how to use Orchestrator

You commented "GEMINI," so here's my setup.

Two parts: how to try Google's new **Orchestrator** mode, then how my own Antigravity workspace is set up.

## Part 1: Orchestrator, two AI models in one task

Google announced it on the [Antigravity blog](https://antigravity.google/blog/gemini-4-hydrogen-in-google-antigravity/) (12 Nov 2026).

**How it works**

| Model | Its job |
|---|---|
| **Stronger model** (Carbon on Ultra, Argon on Pro) | Explores your code (read-only) and makes the plan |
| **Gemini 4 Hydrogen** | Makes the edits and runs the tests |

If Hydrogen gets stuck, it hands the task back to the stronger model to fix the plan.

Google says it gets close to the big model's success rate with about **24% less quota**, and finishes **19% faster** on average.

**Who gets it:** Google AI Pro and Ultra plans. Ultra gets Orchestrator (Carbon), and Pro gets Orchestrator (Argon). It's not on the free plan.

**How to try it**

1. Update Antigravity to the latest version.
2. Open the **model dropdown** and pick **Orchestrator**.
3. Give it a **long, multi-step task**, not a one-liner. That's where the plan-then-execute split pays off. For example:
   ```
   Add a settings page with dark mode, save the choice per user,
   and write tests for it. Run the tests until they pass.
   ```

## Part 2: my Antigravity workspace

I run my whole agency from one folder in Antigravity: YouTube, Instagram, clients and cold email. I use the **Claude Code extension** inside it, but the setup is just folders and markdown, so it works with any agent.

### The folder layout

```
my-os/
├── CLAUDE.md        ← the router: who I am, where things live, the rules
├── AGENTS.md        ← points every other agent (Gemini, Codex, Cursor) to the same rules
├── wiki/            ← my second brain: current numbers, decisions, mistakes not to repeat
├── .claude/skills/  ← one folder per repeatable job (edit a reel, find video ideas...)
├── scripts/         ← plain code the skills call (scrapers, pipelines)
├── .env             ← API keys (never committed)
└── archives/        ← old stuff gets moved here, never deleted
```

### The four rules that make it work

1. **One router file.** `CLAUDE.md` is short. It doesn't hold facts. It says *where* the facts are.
2. **One file for every agent.** `AGENTS.md` tells any other agent: "read CLAUDE.md first." So switching between Claude and Gemini doesn't mean re-explaining my business.
3. **Wiki over memory.** Numbers and status live in `wiki/`, with a date and a source. The agent reads them instead of guessing.
4. **Skills for anything I do twice.** If I explain a job to the agent twice, it becomes a skill.

### Start your own in 10 minutes

Open an empty folder in Antigravity and paste this:

```
Set up this folder as my AI operating system. Create:
- CLAUDE.md: a short router (who I am, my priorities, where things live, my rules)
- AGENTS.md: tells any agent to read CLAUDE.md first
- wiki/index.md and wiki/hot.md for facts and current numbers
- .claude/skills/ for repeatable jobs
Interview me first: ask one question at a time about my work,
then fill the files in from my answers.
```

---

Made by [@shubham_gunjal_ai](https://instagram.com/shubham_gunjal_ai). I'm not affiliated with Google. I build AI operating systems for businesses at AriseTransform. Want one for yours? DM me on Instagram.
