# Rule: Git Workflow & Context Preservation

## When this rule applies

This rule applies whenever you're about to commit, open a PR, or wrap up a
session that involved a non-trivial architectural decision or left work
mid-flight.

## Commit hygiene

- **Small, coherent commits.** One logical change per commit. A commit should
  be revertible on its own without breaking unrelated things.
- **Commit messages** follow Conventional Commits style:
  `type(scope): short description`, where `type` is one of `feat`, `fix`,
  `refactor`, `test`, `docs`, `chore`, `perf`, `build`, `ci`.
  - Body (when needed): explain *why*, not just what — the diff already shows
    what changed.
  - Reference the issue/ticket if one exists.
- Do not mix formatting-only changes with behavioral changes in the same
  commit.
- **Agent-made commits and PRs record who did it and who asked.** An agent
  commits under its own identity (its own account or service account), never
  under a person's personal token or credentials. Each commit and PR it makes
  carries trailers naming the agent and the accountable human:

  ```text
  Agent: <agent identity, e.g. ci-fixer-bot>
  Initiated-By: <person who started the task>
  Approval: in-loop | unattended
  ```

  Use `Approval: in-loop` when a person reviewed or approved the change before
  it was pushed, and `Approval: unattended` when the agent acted on its own
  (for example, fixing a failing build with nobody watching). When no person
  started the task (a scheduled or event-triggered agent), put the owning
  team in `Initiated-By` (e.g. `Initiated-By: team-payments`) so every change
  still has an accountable owner.
  Why: once agents work end to end, a shared bot account or a borrowed
  personal token erases the audit trail. Months later, "who did this, and
  did anyone approve it" must have an answer that tells autonomous work apart
  from work a person signed off on.

## PR sizing and titles

- **Target ~150 lines of diff or less** per PR. Decompose larger features
  into a sequence of small, independently reviewable PRs that land safely
  even if a later PR in the sequence is delayed.
- **Semantic PR titles**, same convention as commits:
  `type(scope): what this PR does`, e.g. `feat(auth): add refresh token rotation`.
- **PR description template:**

  ```markdown
  ## What
  <1-3 sentences: what this changes>

  ## Why
  <the problem this solves, or the spec/issue it implements>

  ## How
  <notable implementation decisions, especially non-obvious trade-offs>

  ## Verification
  <exact commands run + summarized output — see .claude/rules/testing.md>

  ## Chesterton's Fence notes
  <if anything was removed/refactored: why it was safe to do so>
  ```

- If a task genuinely can't be split below ~150 lines (e.g. a generated
  migration, a mechanical repo-wide rename), say so explicitly in the PR
  description and explain how the human should review it differently (e.g.
  "review the script that generated this, not the diff itself").

## Risk-based review requirements

PR size (above) and review necessity are two different axes — a 20-line
change to an auth check is higher-risk than a 300-line addition of an
isolated new utility module. As AI agents generate a growing share of PRs,
gating mandatory human review on *what* a change touches, not just how big
it is, is what lets low-risk changes move fast without starving high-risk
ones of scrutiny:

- **Mandatory human review regardless of diff size** when a change touches:
  a public API/interface surface (including MCP tool definitions), auth/authz,
  a non-additive database schema change or data migration, or — specific to
  a repo like this one — the agent/skill/rule definitions themselves
  (`.claude/rules/*`, `.claude/skills/*`, `AGENTS.md`, `.claude/CLAUDE.md`),
  since a bad change there silently changes how every future AI-assisted
  change in the repo gets governed.
- **Everything else may rely on strong automated gates** (tests, lint,
  typecheck — the quality-gate checklist in `.claude/CLAUDE.md`) without
  mandatory human sign-off, *if* those gates are actually comprehensive. This
  isn't a hypothetical: a five-person team that switched to exactly this
  risk-based system (paired with tightening their lint/type-check rules and
  raising unit test coverage to an 85% floor beforehand) saw PRs merged per
  week rise 94%, and median merge time for non-flagged changes drop from 26
  hours to 1.
- **Review attention for AI-authored diffs should prioritize schema/interface
  changes first, test coverage second, line-by-line implementation last.**
  State (a database schema, a public interface) is the least reversible part
  of a change; business logic behind it is comparatively cheap to regenerate
  if it's wrong. Spend scrutiny where reversing a mistake is expensive.

### Defining the class that may merge without a human

"Everything else" above is not a judgment call made per change. A change may
merge without a human only if it falls inside a short, written allow-list,
and the allow-list is built in two layers:

- **Layer 1: a deterministic allow-list.** Each entry is a mechanical change
  type (for example "docs-only edit" or "lockfile-only patch bump") described
  by checks a script can run: which paths are touched, a maximum diff size,
  no new dependencies, no auth, infrastructure, or rule/skill-definition
  files. A change that fails any check is outside the class, whatever else is
  true of it. The list is the upper bound on skipping review, and anyone can
  read it to see what may merge unattended.
- **Layer 2: an optional model classifier.** A classifier may decide whether
  a change inside a category Layer 1 already confirmed is safe to skip
  review. It never adds a category, widens a rule, or overrides a Layer 1
  failure; its only power is to say "a human should look" more often.

Rules for keeping the classifier honest:

- **Shadow first.** Run a new classifier or enable a new change class with
  humans still reviewing everything, and record the classifier's verdict next
  to the human's. Only when the recorded miss rate (changes it would have
  skipped that a human then flagged) is acceptably low does that class stop
  requiring review. Grow the class slowly, one type at a time.
- **Log every decision with its reason**, so a skipped review can be
  reconstructed later, and have a human sample the auto-merged changes on a
  fixed schedule, feeding misses back into the allow-list.
- **Treat the classifier as a privileged approver.** It reads text the
  change's author controls (diff, commit message, PR description), so that
  text can try to steer it. Changes to its rules, prompts, and allow-list
  are themselves mandatory-review changes under the list above.

Why: a classifier with no deterministic cap is a reviewer whose reasoning
nobody can audit, and it sits in the most trusted seat in the pipeline. The
allow-list makes the unattended class explicit, and the shadow period gives
the claim "this is safe" a measured number before it gates anything.

## Architectural decision tracking

For any decision that future engineers (human or AI) would benefit from
understanding the rationale for — choice of library, data model shape,
significant trade-off between two valid approaches — record it as a
lightweight Architecture Decision Record (ADR):

- Location: `docs/adr/NNNN-short-title.md` (create the directory if it
  doesn't exist yet).
- Minimal template:

  ```markdown
  # NNNN. Short title

  Status: Accepted | Superseded by NNNN | Deprecated
  Date: YYYY-MM-DD

  ## Context
  What problem or force made this decision necessary.

  ## Decision
  What we decided.

  ## Consequences
  What this makes easier, harder, or forecloses.
  ```

- Not every commit needs an ADR. Use judgment: if reverting this decision
  later would require re-deriving *why* it was made, write it down now while
  the context is fresh.

## Context preservation across sessions (`state.md`)

AI agent sessions are stateless between invocations. To avoid losing context
mid-task:

- Maintain a `state.md` at the repo root (or task-specific location if
  working across multiple parallel efforts) with:

  ```markdown
  # State — <task/feature name>

  ## Status
  In progress | Blocked | Ready for review

  ## What's done
  - ...

  ## What's left
  - ...

  ## Key decisions made this session
  - ...

  ## Open questions / blockers
  - ...

  ## Next step
  <the single next concrete action — so the next session, human or AI, can
  resume immediately without re-deriving context>
  ```

- Update `state.md` **before** ending a session if the task is not fully
  complete — treat "I ran out of context/turns" the same as "I'm handing this
  off to someone else."
- Delete or archive `state.md` once the task is merged and complete — it's a
  working document, not permanent documentation. Durable rationale belongs in
  ADRs or code comments, not in `state.md`.

## Anti-patterns this rule prevents

- Giant PRs that are effectively unreviewable.
- Commit messages that say "fix stuff" with no rationale.
- An agent-made change that can't be traced to an accountable person or
  team, or that can't be told apart from a change a person approved.
- Losing architectural context because it only ever existed in a chat
  transcript.
- A task silently going stale because the next session has no idea where the
  last one left off.
- A high-risk change (auth, schema, public API) slipping through with only
  automated checks because it happened to be a small diff.
