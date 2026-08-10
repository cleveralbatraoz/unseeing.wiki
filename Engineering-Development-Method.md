# Engineering — Development Method (Superpowers)

How work is *conducted* on this project, as opposed to how the game works.
Adopted 2026-08-10: the **superpowers** skill plugin owns the process, and
`CLAUDE.md` was rewritten to agree with it wherever the two disagreed.

Sources of truth: `CLAUDE.md`, the installed plugin under
`~/.claude/plugins/cache/claude-plugins-official/superpowers/<version>/`,
`.gitignore`, `test/repo_hygiene.sh`.

---

## 1. What is installed

| | |
|---|---|
| plugin | `superpowers@claude-plugins-official` |
| version | 6.2.0 (upstream commit `44c9b2d`) |
| scope | **user** — every project and every worktree on this machine |
| upstream | `github.com/obra/superpowers`, MIT, Jesse Vincent |
| installed | 2026-08-10 |

```
claude plugin marketplace update claude-plugins-official
claude plugin install superpowers@claude-plugins-official --scope user
claude plugin list          # verify version + enabled
```

**Not vendored.** Unlike gdUnit4 (`ci/gdunit4.lock`, `game/addons/`) this is
not a project resource Godot has to resolve, so it lives outside the tree
with no lock file and no CI verification step. Nothing about it reaches a
shipped Windows, macOS or web artifact.

**User scope is the load-bearing choice.** Sessions run in per-task
worktrees under `.claude/worktrees/`, each of which is its own project
directory. Project-scoped skills would have to be committed to be visible
there — and `.gitignore` excludes `.claude/` wholesale, which git cannot
re-include from below (see §6). User scope sidesteps both problems.

**The SessionStart hook.** The plugin registers one hook (`hooks/hooks.json`,
matcher `startup|clear|compact`) that injects the full text of the
`using-superpowers` skill as session context — roughly 3.4 KB of JSON. That
is the mechanism by which the skills are consulted at all; nothing else
fires automatically.

## 2. The fourteen skills

| group | skills |
|---|---|
| **Process** | using-superpowers, brainstorming, writing-plans, executing-plans, subagent-driven-development, finishing-a-development-branch |
| **Craft** | test-driven-development (+ `writing-good-tests.md`), systematic-debugging (+ root-cause-tracing, defense-in-depth, condition-based-waiting), verification-before-completion |
| **Collaboration** | requesting-code-review (+ `code-reviewer.md` rubric), receiving-code-review, dispatching-parallel-agents, using-git-worktrees |
| **Meta** | writing-skills (+ `testing-skills-with-subagents.md`, `anthropic-best-practices.md`) |

The spine, in order: **brainstorming → writing-plans →
subagent-driven-development** (or executing-plans) **→
finishing-a-development-branch**. Running alongside, always:
systematic-debugging on any bug, verification-before-completion before any
claim, requesting-code-review after each task and before merge.

`subagent-driven-development` ships three shell scripts that matter
operationally — `sdd-workspace` (resolves the per-plan scratch directory),
`task-brief` (extracts one task's text to a file), `review-package` (writes
a commit list + diffstat + `git diff -U10` to one file). They exist so a
controller hands *paths* to subagents instead of pasting diffs into its own
context.

## 3. The four conflicts, and how each resolved

The instruction was to resolve conflicts in favour of superpowers. These are
the places where that actually changed the project's rules.

| conflict | old project rule | resolution |
|---|---|---|
| **Autonomy** | research → questions → *full* autonomy through deploy | Bounded at both ends: brainstorming's hard gate (an approved written design before code) at the front, finishing-a-development-branch's menu (merge / PR / keep is the user's call) at the back. Between the gates, unchanged and total. |
| **Review depth** | "proportional to size" — trivial fixes got a self-review | Mandatory after **every** task and before **every** merge, dispatched to a subagent with the `code-reviewer.md` rubric and a diff *file*. |
| **Where specs live** | the wiki is the reference | Specs and plans are committed to the repo at `docs/superpowers/specs/` and `docs/superpowers/plans/`. The wiki is not demoted: a spec is a decision frozen at decision time, a wiki page is how the shipped thing behaves today. A task owes both. |
| **Subagent dispatch** | opt-in, on request | Method, not escalation. Implementers, reviewers and parallel investigators are dispatched as the skills prescribe. |

**Two things that looked like conflicts and were not:**

- **Worktrees.** `using-git-worktrees` prefers the harness's *native* tool
  and only falls back to `git worktree add` + `.worktrees/`. This project's
  `.claude/worktrees/` layout is the native tool's, so the skill's own
  priority order already selects it. `finishing-a-development-branch`
  reinforces it: it cleans up only `.worktrees/`/`worktrees/` and leaves
  host-managed workspaces to the platform's exit tool.
- **Commit messages.** Superpowers has no commit-message doctrine; the
  `feat:`-style strings in its plan template are illustration. The
  narrative subject lines and the assistant-attribution ban stand.

## 4. What the skills added that this project did not have

The genuinely new rules, as opposed to restatements of existing ones:

1. **Watch the test fail for the right reason.** Not a formality — a test
   never seen failing has not been shown to test anything. And code written
   before its test is **deleted**, not retrofitted.
2. **No mirror assertions.** An expected value computed by the code under
   test, or by its helpers, passes no matter what that code does. In a wave
   simulator this is the natural shape of a useless test: assert a
   hand-derived literal, never `expected = propagate(...)`.
3. **No change detectors.** Not `assert_eq!(REACH_PER_VOLUME, 12.0)` but the
   behaviour that depends on it — volume 0.5 reaches 6 m and not 7.
4. **The mutation check.** Before finishing, flip a constant, a branch, a
   side effect, an early return; each realistic mutation must fail at least
   one test.
5. **The three-fix breaker.** After three failed fixes, stop and question the
   architecture. Three fixes each revealing a new problem elsewhere is a
   wrong design, not a run of bad hypotheses.
6. **Arbitrary waits are a defect.** Poll for the condition; never guess the
   duration.
7. **A subagent's success report is not evidence.** Check the diff. (The
   project already knew the general form: `git push` reported success while
   the post-receive hook failed, which is why `deploy.sh` reads
   `UNSEEING_BUILD` back off the live page.)

## 5. The audit — per-skill verdict

Read in full before adoption. Value to *this* project specifically:

| skill | value here |
|---|---|
| `writing-good-tests.md` | **Highest.** 171 cargo tests and 22 gdUnit suites, and the wave core is where a mirror assertion hides best. (Audited 2026-08-10: no constant-equality change detectors in any Rust module.) |
| systematic-debugging + supports | High. Root-cause tracing restates an existing rule; the three-fix breaker and condition-based waiting are new. |
| verification-before-completion | High. The written form of a lesson this project paid two deploys for. |
| `code-reviewer.md` | High. The project mandated review but shipped no rubric. Carries the read-only rule (never move HEAD) that matters with many live worktrees. |
| writing-skills | Conditional. Worth it when authoring project-specific skills; it is TDD for prompt documents — baseline an agent *without* the doc first. |
| receiving-code-review | Mixed. Half tone rules; the verify-before-implementing half is real. |
| brainstorming / writing-plans / subagent-driven-development | The spine, and the source of every conflict in §3. |
| using-git-worktrees | Low net-new — the project already mandated worktrees and the harness owns them. |
| dispatching-parallel-agents | Low net-new — a subset of existing practice. |
| executing-plans | Thin; superseded by its own sibling wherever subagents exist. |
| finishing-a-development-branch | Adopted for the menu and for one rule worth stealing regardless: run the suite on the **merged** tree, not the pre-merge branch. |
| using-superpowers | Adopted with the plugin. It is the SessionStart injection, not a skill you invoke. |

## 6. Traps

- **`.superpowers/` has an ignore window.** `sdd-workspace` writes a
  self-ignoring `.gitignore` into `.superpowers/sdd/` — but only when it
  first runs. Between entering a plan and that call the ledger is untracked
  and unignored, which is exactly when `git add -A` swallows it. `.gitignore`
  therefore states the rule outright, and `test/repo_hygiene.sh` pins it
  alongside `.claude/` and `game/override.cfg`.
- **`.claude/` cannot be partially un-ignored.** It is a directory-level
  exclusion, and git does not descend into an excluded directory, so
  `!.claude/skills/` alone re-includes nothing. Committing project skills
  would require rewriting the rule as `.claude/*` plus a negation. This is
  the second reason the plugin is installed at user scope.
- **Never `git worktree add` here.** The harness owns `.claude/worktrees/`
  end to end; a hand-rolled worktree leaves state it cannot see or remove.
  Release worktrees through the harness's exit tool, not `git worktree
  remove`.
- **brainstorming's "visual companion"** starts a local Node HTTP server for
  mockups. It is outside the deliberately small stack, so it stays exactly
  as the skill defines it: offered to the user, run only on acceptance, and
  never a dependency of the game, the build or the deploy.
- **Reviewers are read-only.** A reviewer that checks out a revision on the
  shared checkout moves HEAD under other sessions. Use a temporary worktree.

## 7. Known outstanding violation

`test/web_smoke.sh:33` sleeps 3 seconds, and `test/web_probe.py:29,92` sleep
before DevTools probes — inside the deploy gate. Under the rule adopted in
§4.6 these are defects: a gate that guesses at timing either blocks a good
deploy or waves a bad one through. Converting them to condition polling is
its own task and has not been done.
