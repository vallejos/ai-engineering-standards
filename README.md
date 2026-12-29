# AI Engineering Guardrails & Skills Toolkit

> Production-grade rules, skills, and guardrails for Claude Code, Cursor, and AI agents. Portably externalizes engineering principles, spec-driven development, and verification checks into reusable `.claude` standards inspired by industry AI engineering best practices.

AI tools can generate endless output, but human engineers own the ultimate outcome. This repository provides a drop-in, portable set of agent rules (`AGENTS.md`), custom Claude Code skills, and modular guidelines (`.claude/`) to prevent cognitive surrender, enforce plan-first architecture, and maintain long-term codebase health across personal and enterprise environments.

---

## 💡 Core Philosophy

* **Outcome over Output:** AI generates code; humans verify, test, and own production reliability.
* **Plan-First Architecture:** Shift left by requiring clear specs and explicit trade-offs before touching production code.
* **Context & Memory Preservation:** Prevent context loss by updating state records and capturing architectural decisions in explicit project logs.
* **Portable Engineering Standards:** Bring the exact same high-bar rules to any workplace, personal machine, or developer CLI environment without lock-in.

---

## 📁 Repository Structure

```text
.
├── AGENTS.md                  # Root agent instructions (Claude Code, Cursor, Gemini CLI)
├── install.sh                 # Deployment script to symlink rules into target repos
├── update.sh                  # One-command "git pull + relink" for a
│                              #   personal --user setup (see --sync)
├── .claude/
│   ├── CLAUDE.md              # Global Claude Code configuration & quality gates
│   ├── rules/
│   │   ├── spec-first.md      # Mandates plan mode before code execution
│   │   ├── testing.md         # Verification gates, test execution, & AI-
│   │   │                      #   generated test scrutiny
│   │   ├── git-workflow.md    # PR sizing, risk-based review triggers, &
│   │   │                      #   rationale tracking
│   │   ├── resilience.md      # Failure recovery, graceful degradation,
│   │   │                      #   design-doc guardrails, & DAMP testing
│   │   ├── behaviors.md       # Non-negotiable agent behavioral guardrails
│   │   ├── knowledge.md       # What to read from, and write back to, a
│   │   │                      #   private knowledge store
│   │   └── agent-environment.md # Fix the environment, not the instance:
│   │                          #   checks, scripts, mined transcripts
│   └── skills/
│       ├── spec-first/        # Skill to convert vague prompts into structured specs
│       ├── anti-surrender/    # Skill to enforce trade-off analysis & verification
│       ├── edge-case-audit/   # Skill to audit network, memory, unhandled
│       │                      #   rejections, & fallback-UI/degradation gaps
│       └── code-simplify/     # Skill for dead-code, boolean-condition &
│                              #   guard-clause cleanup, with re-verification
└── guidelines/                # Curated AI engineering principles & transcript insights
```

---

## 📦 What's Included

Every file in `.claude/rules/` and `.claude/skills/` targets a specific,
recurring failure mode in AI-assisted engineering — the goal is that an
engineer (or an org) can drop this repo into any project and immediately get
the same accountability guardrails, regardless of which AI tool they're
using or how experienced they are at prompting one.

### Rules (`.claude/rules/`)

Rules are loaded at session start with the same priority as `CLAUDE.md`, so
they're always in effect. None of them are path-scoped — they describe
*behavior* (plan first, verify before claiming done, handle the unhappy
path), not file types, so scoping them to a glob would just make them
silently miss cases. They set the standard; skills below give you the
executable workflow to actually meet it.

| Rule | What it enforces | Why it matters |
|---|---|---|
| `spec-first.md` | Requires a short spec (goal, non-goals, constraints, edge cases, plan) before non-trivial production code gets written. | Catches misunderstandings while they're a paragraph to edit, not a shipped feature to migrate — see "intent debt" in `guidelines/ai-engineering-principles.md`. |
| `testing.md` | Mandates real test execution and pasted output — not just a claim — before a change is reported as complete, plus deliberate boundary-condition coverage and a "written to pass" scrutiny check for AI-generated tests specifically. | Confidence is cheap for a model to produce regardless of whether it's warranted. Verification evidence is the only thing that actually de-risks AI output — and a test suite passing isn't proof the tests are meaningful. |
| `git-workflow.md` | Small, coherent commits; semantic commit/PR titles; agent identity, initiating human (or owning team) and approval mode recorded as trailers on agent-made commits and PRs; ~150-line bounded PRs; risk-based mandatory-review triggers (API/auth/schema/agent-skill changes) independent of diff size; a two-layer rule (deterministic allow-list, then an optional shadow-tested model classifier) for what may merge without a human; ADRs for durable decisions; `state.md` for cross-session context handoff. | Keeps every PR small enough that human review is genuine evaluation, not a rubber stamp — and ensures a small, high-risk diff doesn't skip review just because it's small. Risk-based triage is validated in production: one team saw PRs merged per week rise 94% after adopting it. |
| `resilience.md` | Explicit timeouts/retries/fallbacks on network calls; graceful system degradation (circuit breakers, priority-based load shedding, designing the degraded state up front) under real duress; design-doc guardrails (goals/non-goals/alternatives considered) for architectural changes; no silently-swallowed async errors; critical-path (LCP-first) rendering over heavy client abstractions; DAMP over DRY in tests; an anti-rationalization table for common excuses to skip tests/specs/docs. | Most production incidents come from the unhappy path being unhandled, not the happy path being wrong. Inspired by Addy Osmani's performance and resilience engineering principles, plus operational learnings from Netflix's (graceful degradation under duress, service tiering) and Google's (mandatory design docs with alternatives considered) engineering cultures. |
| `behaviors.md` | Non-negotiable agent behaviors: surface assumptions before coding, stop on requirement conflicts, push back on bad patterns/security risks/tech debt, prefer simple solutions over clever abstractions, strict file-scope bounding. | Defines the baseline posture an agent should hold on *every* task — the always-on counterpart to the deliberate `anti-surrender` checkpoint below. Grounded in the same "context, not control" pairing of autonomy with accountability that high-trust engineering cultures like Netflix's rely on. |
| `knowledge.md` | Read the knowledge index before non-trivial work; write back only durable facts (decisions, constraints, preferences, gotchas), never task progress; update rather than duplicate; codebase decisions become ADRs, personal knowledge goes to the store; never store secrets. | Keeps context across sessions without a store that fills with stale status. Where the store lives is wiring, not standard. |
| `agent-environment.md` | Turn a mistake corrected twice into a check (type, lint rule, test, script) instead of fixing only the instance; make the right path the easy one; put deterministic work in scripts; mine past sessions for repeated corrections; keep skills short and about the workflow. | A prompt reminder holds only while it's in context; a constraint in the codebase holds for every future session and every tool. Adapted from Lauren Tan's (poteto) talk on shipping with agents at high volume. |

### Skills (`.claude/skills/`)

Skills are invokable, structured workflows — call them by name in Claude
Code, or trigger them proactively when the task matches their description.

| Skill | What it does | When it triggers |
|---|---|---|
| `spec-first/` | Converts a vague, informal request into a structured spec/PRD: goals, non-goals, constraints, edge cases, an ordered implementation plan, and open questions flagged rather than silently guessed at. | New features, non-trivial fixes, or any request that leaves obvious gaps (unclear scope, no acceptance criteria). |
| `anti-surrender/` | Forces a structured trade-off analysis — name the easy path, generate real alternatives, make an actual recommendation, checkpoint with the human — before proceeding on ambiguous or irreversible decisions. | Before deleting/skipping a failing test, removing a guardrail, taking an irreversible action, or when requirements admit multiple valid interpretations. |
| `edge-case-audit/` | A DevTools-inspired audit pass across three areas: network conditions (high latency, offline, partial/malformed payloads), memory & lifecycle (leaked listeners, uncleared timers, stale state, unhandled promise rejections), and fallback UI (loading/error/empty states, plus graceful degradation under bandwidth/compute constraints) — with an explicit anti-noise rule to grade findings for signal rather than padding the report. | After implementing any feature that fetches data or subscribes to events, and before any PR touching async code is marked complete. |
| `code-simplify/` | Post-implementation cleanup: eliminates dead code, unused imports, and orphaned logic; refactors nested conditionals into guard clauses and complex boolean conditions into named predicates; then re-runs the test suite to prove zero behavioral regressions. | After an implementation is functionally complete, as the last pass before opening a PR. |

### Supporting documents

| File | Purpose |
|---|---|
| `AGENTS.md` | The portable, tool-agnostic baseline every rule and skill above builds on — respected by Claude Code, Cursor, Copilot, and Gemini CLI alike. |
| `.claude/CLAUDE.md` | Claude Code-specific configuration: code style, terminal execution safety, and the quality-gate checklist a task must clear before it's "done." |
| `guidelines/ai-engineering-principles.md` | The human-readable *why* behind every rule — accountability, product taste, intent debt, and context preservation, explained for the humans who own the outcome. |

### How this keeps engineers accountable

None of these rules and skills work by trusting an AI agent's self-reported
confidence — they work by replacing "trust me, it works" with structural
requirements: a spec before code, evidence before "done," a bounded diff a
human can actually review, and an explicit checkpoint before anything
irreversible happens. The AI agent can move fast; these guardrails make sure
speed doesn't quietly transfer accountability risk onto whoever approves the
PR without really being able to evaluate it.

---

## 🚀 Quick Start

### 1. Clone the Repository
```bash
git clone https://github.com/vallejos/ai-engineering-standards.git ~/ai-engineering-standards
```

### 2. Choose Your Install Mode

This repo installs two independent things, and most people want both, just
via different commands:

| Your situation | Run this | Installs |
|---|---|---|
| You use Claude Code and want these standards applied to **every repo on this machine**, without re-running anything per-project | `install.sh --user` | `.claude/CLAUDE.md`, `.claude/rules/`, `.claude/skills/` into `~/.claude/` (machine-wide, one-time) |
| A specific repo also needs `AGENTS.md` — e.g. you or teammates use Cursor, Copilot, or Gemini CLI on it, which don't read `~/.claude/` | `install.sh` (no flag) inside that repo | `AGENTS.md` + `.claude/CLAUDE.md`, `.claude/rules/`, `.claude/skills/` into that project |
| You only ever use Claude Code, only on one or two repos, and don't want a machine-wide change | `install.sh` (no flag) inside each repo | Same as above, scoped to that project only |

**Most Claude Code users on multiple repos should run `--user` once** and be
done — `~/.claude/rules/` applies to every project automatically per the
[Claude Code docs](https://code.claude.com/docs/en/memory#organize-rules-with-claude/rules/),
so there's nothing left to do per-repo unless that repo also needs
`AGENTS.md` for a non-Claude tool. Running both modes together is fine and
common: `--user` for the Claude Code baseline everywhere, plus a plain
per-project install on the specific repos where `AGENTS.md` matters too.

#### Machine-wide (`--user`)

```bash
~/ai-engineering-standards/install.sh --user --dry-run   # preview first
~/ai-engineering-standards/install.sh --user              # apply
```

Installs only `.claude/CLAUDE.md`, `.claude/rules/`, and `.claude/skills/`
into `~/.claude/`. `AGENTS.md` is deliberately **not** installed in this
mode: it's a project-root convention file that Cursor, Copilot, and Gemini
CLI look for per-repo, so a copy sitting in `$HOME` would never be read by
anything — it'd just be clutter.

#### Per-project (default, no flag)

```bash
cd /path/to/your-target-project
~/ai-engineering-standards/install.sh --dry-run   # preview first
~/ai-engineering-standards/install.sh             # apply
```

Installs `AGENTS.md` plus the full `.claude/` set into that one project.
Use this for a repo other tools (Cursor/Copilot/Gemini CLI) also touch, or
if you'd rather scope everything to specific repos instead of your whole
machine.

#### Both modes are non-destructive

Whichever you run, the script is safe against a target that already has its
own AI config — it never overwrites or deletes anything:

| What's already there | What the script does |
|---|---|
| Nothing | Symlinks the relevant files into place |
| Your own `.claude/rules/` or `.claude/skills/` | Leaves them alone; links each of our rules/skills in individually alongside yours |
| A rule or skill with the same name as one of ours (e.g. `rules/testing.md`) | Keeps yours untouched; adds ours as `ai-engineering-standards-testing.md` so both load |
| Your own `AGENTS.md` or `.claude/CLAUDE.md` | Keeps your content in place; appends ours below it as a clearly marked block that stays in sync on re-run |

It's idempotent — re-run either mode any time to pick up updates. Use
`--dry-run` to see exactly what it would do first. The script is POSIX `sh`
and works on macOS, Linux, and WSL; on native Windows, run it from WSL or
Git Bash. Git Bash needs two things for real symlinks, not just one:
**Developer Mode enabled** (Settings → Privacy & security → For developers,
or jump straight there with `ms-settings:developers`) *and*
**`export MSYS=winsymlinks:nativestrict`** in your shell profile. Developer
Mode alone isn't enough — without that environment variable, Git Bash's own
`ln -s` silently falls back to *copying* the file instead of linking it,
even with Developer Mode on, and still reports success.

#### Keeping a personal setup in sync (`update.sh`)

If you already ran `--user` before this symlink fix was in place, your
`~/.claude/CLAUDE.md`, `rules/`, and `skills/` are likely real copies, not
symlinks — which means they went stale the moment you made them, and won't
pick up any future change to this repo on their own. Fix that once with:

```bash
~/ai-engineering-standards/update.sh
```

This pulls the latest commits and runs `install.sh --user --sync`, which
renames any real (non-symlinked) content aside as a timestamped backup —
**never deletes it** — and replaces it with a real symlink. From then on,
`update.sh` (or a plain `git pull`) is the only thing you ever need to run
again; every future change shows up automatically. `--sync` is meant for a
personal, single-owner `~/.claude` — it's a poor fit for a shared team repo,
where `install.sh` (without `--sync`) should be used instead so a
colleague's real customization is merged alongside yours rather than backed
up and replaced.

---

## 🛠️ Usage with AI Developer Tools

### **Claude Code**
Claude Code reads `.claude/CLAUDE.md`, `.claude/rules/`, and `.claude/skills/`.
It does **not** read `AGENTS.md` directly — which is why `.claude/CLAUDE.md`
starts with an `@../AGENTS.md` import line that pulls the shared baseline into
context automatically. Run `/context` in a session and confirm both appear
under **Memory files**.

* **Rules:** every file in `.claude/rules/` loads at session start with the
  same priority as `CLAUDE.md`, so they're always in effect.
* **Skills:** Claude uses them automatically when your request matches their
  description, or invoke one directly by name:
  ```bash
  claude "Use the spec-first skill to outline the auth refactor"
  ```
* If the first session shows a one-time approval dialog for an external
  import, that's the symlinked `CLAUDE.md` resolving `@../AGENTS.md` through
  the standards repo — approve it once and it won't ask again.

### **Cursor / Copilot / Gemini CLI / Codex**
These tools read `AGENTS.md` at the project root natively, so they pick up the
shared baseline (planning, verification gates, bounded PRs, Chesterton's
Fence) with no extra setup. They don't read `.claude/`, so the Claude-specific
rules and skills won't apply there — `AGENTS.md` is written to stand on its
own for exactly that reason. If Gemini CLI is configured to look only for
`GEMINI.md` in your environment, symlink it: `ln -s AGENTS.md GEMINI.md`.

---

## 📜 Rule Design & Best Practices

1. **Outer-Loop Accountability:** AI agents must provide verification evidence (e.g., passing test output or build logs) before declaring a task complete.
2. **Chesterton's Fence:** Before removing or heavily refactoring existing logic, agents must inspect git blame/history and state why the logic was originally written.
3. **Bounded Tasks:** Large features are broken down into small, verifiable pull requests under ~150 lines of code.

---

## 🤝 Contributing

Contributions are welcome! If you have additional rules, custom skills, or transcript summaries that improve AI-human collaboration, feel free to open a Pull Request.

1. Fork the repo.
2. Add your rule or skill under `.claude/rules/` or `.claude/skills/`.
3. Submit a PR with a brief rationale of the workflow problem it solves.

---

## 📄 License

Distributed under the [MIT License](LICENSE). Free for personal, open-source, and commercial engineering use.
