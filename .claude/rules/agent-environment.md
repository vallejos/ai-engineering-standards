# Rule: Fix the Environment, Not the Instance

## When this rule applies

This rule applies whenever you correct an agent's work, notice the same kind
of mistake again, or are about to do by hand (or by prompt) something a
program could do the same way every time. It is the counterpart to
`testing.md`: that rule makes the agent prove each change works; this one
makes the codebase and its tooling catch the next mistake before anyone has
to.

Origin: habits described by Lauren Tan (poteto) in a live session with Matt
Pocock, "Poteto (creator of pstack) on shipping 1,000s of PRs a month"
(2026-10-02, https://www.youtube.com/watch?v=MN9dGgmLyso). Ideas restated in
our own words; adopted as guidance, not hard gates (principle #10 in
`guidelines/ai-engineering-principles.md`). Review with the other guidance.

## 1. Make the right path the easy path

Tag: guidance.

- When an agent keeps writing a pattern you don't want, prefer a constraint
  over a reminder: a stricter type, a narrower interface, a lint rule, a
  check that fails in CI. A constraint holds for every future session; a
  sentence in a prompt holds only while it is in context.
- Spend effort on the types, linters and checks around the code, so that the
  obvious move for an agent is also the correct one.

## 2. Turn a repeated correction into a check

Tag: guidance.

- The second time you correct the same kind of mistake, stop fixing the
  instance alone. Add the thing that would have caught it: a test, a lint
  rule, a script check, or, when nothing mechanical fits, one rule line with
  its origin.
- Fix the instance too, in the same change, so the new check is proven to
  pass on corrected code (and, where you can show it, to fail on the
  original).
- Say in the PR which repeated mistake the check is for.

## 3. Put deterministic work in scripts

Tag: guidance.

- Work that should come out the same every time (renames, codemods, file
  layout, counting, formatting, release steps, data checks) belongs in a
  script or command-line tool that the agent calls, not in steps the agent
  reasons through each time.
- This saves the agent's context for judgment, and the script can be tested
  and reviewed once instead of trusted on every run.
- If you find yourself writing the same multi-step instructions in a third
  prompt, write the script instead and point to it.

## 4. Mine past sessions for repeated corrections

Tag: guidance.

- On a schedule (for example with the rule review in principle #10), look
  back over recent session transcripts, review comments and reverted
  changes for corrections that a person had to make more than once.
- Turn each pattern into a skill, a check (section 2) or a script
  (section 3). Write down which sessions it came from.
- Do not copy transcript text into a rule or skill. Write the lesson in
  plain words, and never carry secrets or personal data across.

## 5. Keep skills short and about the workflow

Tag: guidance.

- A skill describes the process and the checks that prove it worked, not
  line-by-line implementation that a capable model already knows.
- When a skill grows past what a person can read in a few minutes, split it
  or move the deterministic parts into scripts (section 3).
- Keep skills portable: no project-specific paths or names unless the skill
  lives inside that project.

## Anti-patterns this rule prevents

- The same review comment written on a fifth PR because nothing in the
  codebase stops the mistake.
- A rule file that grows with every incident while the code stays as easy to
  get wrong as before.
- An agent spending its context re-deriving steps a ten-line script would do
  the same way every time.
- Lessons that exist only in old transcripts, so the next session repeats
  the mistake.
- Long skills that restate how to write code instead of how to check it.
