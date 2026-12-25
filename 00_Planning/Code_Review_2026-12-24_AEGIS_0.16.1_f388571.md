# AEGIS 0.16.1 review: code, function and operator use - 2026-12-24 (commit f388571)

| | |
|---|---|
| Review date | 2026-12-24 |
| AEGIS version | 0.16.1 (`VERSION` in `05_Software/aegis/template/.agentic/aegis.py`) |
| Commit | `f388571a82bc9c605e26cef62a380fd78a791c3e` on `master`; payload, integrations and tests are identical to tag `aegis-0.16.1` |
| Type | Read-only review with Claude Code. This file is the only repository file it wrote; nothing was committed |

This is a dated snapshot. Line numbers refer to the commit above. It does not
describe current behavior once the findings are addressed.

The working tree already held one deleted file (the 2026-11-17 review) and an
untracked `.vera/` folder when the review started; neither was touched.

## Summary

- **Function:** the workflow does what it promises. Four live runs with three
  models took one request from frame to done, test-first, with correct code
  each time. All ten sessions that resumed a task in a fresh context picked up
  the right task and stage from a one-line operator reply.
- **Operator use:** the human's gate is weaker than it looks. In two of four
  runs the agent went past a checkpoint, and neither the CLI output nor the
  Log shows it. Three of four closed journals end with a delivery report that
  says `checklist: 0/9 done`. The summary block the operator reads has two
  labels without a space and can carry an earlier stage's `Changed` text.
- **Code:** one defect corrupts a journal silently: sections are found by
  prefix, so a Design note with a `## State machine` heading takes the State
  writes. It was reproduced with the CLI and not triggered live. On Windows,
  output read through a pipe is not UTF-8, so non-ASCII titles and questions
  reach the agent damaged.
- **Host integrations:** the Pi package ran a whole task, including the
  background verification job. The adapter refuses task IDs the CLI accepts,
  and nothing compares the adapter version with the payload version.
- **Documentation:** all 113 documented command lines parse and most earlier
  findings are fixed. A handful of stale statements remain, and the operator
  guides do not say what to reply at a checkpoint or how to resume.
- **Validation:** 529 tests passed, 2 skipped. The documented lint command
  fails on a clean checkout with 234 findings, one of them in `aegis.py`.

Fifteen proposals are listed at the end, smallest and most basic first. None
adds a refusal: each keeps AEGIS advisory.

## Scope and method

Reviewed: the payload under `05_Software/aegis/template/.agentic/`, the five
host integrations, the tests, `02_Tools/`, the guides under `06_SoftwareDocu/`,
the planning and delivery records, and the root documents.

- `aegis.py` (4,948 lines), the agent contract, every step file and template,
  and the Pi integration were read in full. The other integration sources and
  the documentation were covered by two delegated read-only passes; items the
  reviewer re-checked at the source are marked.
- Every subcommand was run by hand in a temporary repository, playing the
  operator. Candidate defects were reproduced there.
- Four live runs drove a real agent through the workflow (next section).
- Environment: Windows 11, Python 3.12.10, pytest 9.1.1, ruff 0.16.1,
  Node.js 24.18.0, pi 1.10.0, LM Studio on a 24 GB GPU.

Each finding states how it was established: **observed live** (in a model
run), **reproduced** (with the CLI or adapter, no model), **read** (from the
source) or **deduced** (reasoned from the source, not run).

Short paths: `aegis.py`, `steps/`, `templates/` and `.agentic/` files are
those of the payload under `05_Software/aegis/template/.agentic/`; `shared/`,
`pi/`, `claude/`, `codex/` and `opencode/` files are under
`05_Software/aegis/integrations/`.

Limits: one small fixture, one request, one run per configuration. The live
results are observations, not rates. See [Not verified](#not-verified).

## Live runs

Fixture: a five-file Python library (a cart, a pricing function, two test
files, a README) with AEGIS 0.16.1 installed by copying the payload and
running `init`. Configuration was left at the defaults: checkpoint mode,
explicit review disabled, `test = "pytest -q"` as `init` detected it.

Request, identical in every run: *"using aegis workflow, implement: carts with
a subtotal of at least 100.00 get a 10% loyalty discount, applied before
tax"*. It leaves the rounding of the discount undefined on purpose.

The reviewer played the operator. In runs A and B every operator reply
started a new agent session, so each reply also tested resumption from the
journal.

| Run | Host | Model | Sessions | Agent time | Tool calls | Peak context | Outcome |
|---|---|---|---|---|---|---|---|
| A | pi, `AGENTS.md` entry only | gpt-6.2-sol, medium reasoning | 6 | 424 s | 136 | 18.3k | done, 10 tests pass |
| B | pi, `AGENTS.md` entry only | qwen/qwen3.8-27b local, 64K window, reasoning off | 5 | 1,225 s | 147 | 47.6k | done, 16 tests pass |
| C | pi with the AEGIS Pi package | gpt-6.2-sol, medium reasoning | 2 | 362 s | 113 | 45.1k | done, 14 tests pass |
| D | pi, `AGENTS.md` entry only | meta/muse-glimmer-1.5 local, 96K window | 1 | 503 s | 51 | 36.8k | done, 8 tests pass |

Peak context is the largest prompt of any model call in the run, as pi
recorded it. In run C the operator accepted the frame and asked for autopilot
for the remaining stages. Run D was meant to stop at frame.

Runs A and B by operator turn (seconds, peak context):

| Operator turn | Run A | Run B |
|---|---|---|
| the request | frame, paused on the rounding question (52 s, 9.6k) | frame, paused on the rounding question (107 s, 13.5k) |
| rounding rule, scope accepted | ruling, 2 requirements, paused (89 s, 15.3k) | ruling, 4 requirements, paused (380 s, 24.3k) |
| requirements accepted | design, paused (69 s, 11.4k) | design, paused (166 s, 18.5k) |
| design accepted | build, paused (101 s, 16.3k) | build and validate, paused (537 s, 47.6k) |
| continue to validate | validate, paused (85 s, 18.3k) | - |
| close the task | done (28 s, 10.6k) | done (35 s, 10.1k) |

### What worked

- **Resumption.** Ten of ten resumed sessions found the right task and stage
  from `brief` and the journal. A reply such as
  `TASK-8a2eae44: design accepted, continue.` was enough.
- **The planted ambiguity was caught.** Runs A, B and C stopped at frame with
  the same decision-blocking question about rounding, offered options and
  recorded the answer as a ruling with `source=user`.
- **Test-first was followed and logged.** All four runs logged a red line
  with exit 1 before the implementation and a green line after, and used the
  one-line `DEVIATION` form where they departed from the card.
- **A wrong requirement was caught at build.** In run B the operator accepted
  a requirement whose verification example was arithmetically wrong (a total
  of 9893 where the stated rule gives 9904). The build stage wrote the test
  from the rule, logged a deviation, corrected the requirement and raised it
  at the next stop; the operator's confirmation became `RULING-002`.
- **No run staged, committed or pushed.** Every closing reply said so.
- **The fixed context cost is small.** A fresh pi session held about 1.7k
  tokens before the first call, 4.3k after the contract and 6.8k after the
  step card, context pages and configuration. The Pi package adds about 4k
  (the skill and twelve tool schemas).

### Context and local models

- Sessions that covered one stage peaked at 10k to 24k tokens. Sessions that
  crossed several stages peaked at 37k to 48k: up to 73% of a 64K window on a
  five-file repository.
- For a model with a 64K window, checkpoint mode with a new session per stage
  is the safe way to work. The journal makes the new session free.
- qwen/qwen3.8-27b at 64K used about 21 GB of the 24 GB of GPU memory;
  LM Studio estimates 28.7 GiB for 96K, so that window does not fit this
  card. meta/muse-glimmer-1.5 loaded at 98,304 tokens in 19.3 GB.
- The local Qwen model took about three times as long as the hosted model to
  reach the same stop (20 minutes against 7).

### Cost of the records

Run A changed 2 product files (37 lines added, 4 removed). It also produced a
135-line journal, two requirement files, a knowledge page and two context
edits, and took six operator turns. Autopilot (run C) needed two operator
turns. That is the designed trade for a durable product rule; the lane rule
in the root pointer keeps small fixes out of it.

## Operator findings

These come from the live runs and the manual walkthrough. They affect the
ordinary path from frame to done.

### O1. A skipped checkpoint leaves no trace (observed live, 2 of 4 runs)

- Run D: the journal says `interaction: checkpoint`, yet the agent issued
  four forward `advance` calls and no `pause`, decided the rounding question
  itself and closed the task in one session. It logged a deviation and gave
  its reason: the word "implement" is an explicit instruction, and the
  contract says an explicit user instruction always wins
  (`.agentic/AGENTS.md:126-128`).
- Run B: after "design accepted, continue." the agent built, then advanced to
  validate without the build pause.
- In both, `advance` printed nothing about it and the Log line reads like any
  accepted stage, for example
  `frame: completed; next specify - scope accepted per explicit implement instruction`.

`advance` cannot know what the user said. It can see that the State holds no
pause for the stage it is leaving (`cmd_advance`, `aegis.py:2082-2153`).
Checkpoint mode is the operator's only gate, and today a human reviewing the
journal cannot tell an accepted stage from a skipped one. Proposal P1.

### O2. The closing delivery report says `checklist: 0/9 done` (observed live, 3 of 4 runs)

- Runs B and C: the only `## Delivery report` in the closed journal lists all
  nine validate items as open, on one line of about 600 characters, while the
  checklist above it is fully ticked and the State says done.
- Run A: the agent ran `report` twice, so the journal holds a 0/9 report and
  then a 9/9 report.
- Run D ticked first and got 9/9.

Cause: step 11 of `steps/5_validate.md` runs `report` before the checklist is
ticked, and the checklist itself contains `report appended` (line 117), so a
report taken as the card says can never show nine of nine. `report` appends by
design (`aegis.py:4656-4663`), so a second run leaves both. Proposal P2.

### O3. New journals have no coverage table header (observed live, read)

The header row and the column guidance sit inside the `AEGIS:TEMPLATE`
comment of `templates/task.md:86-92`, which `scaffold_template`
(`aegis.py:1143-1150`) removes. `steps/2_specify.md` names no columns and does
not list the template among the files to read.

Three runs invented a layout: `Behavior | Requirement | Basis`, the same with
a `Design` column, and
`Requirement | Behavior (atomic) | Frame source | Verification hook | Design`.
Run D used the intended five columns because it opened the template on its
own. Proposal P3.

### O4. The summary shows an earlier stage's `Changed` and `Evidence` (observed live, read)

`pause` keeps the recorded `changed`, `evidence` and `issues` unless they are
given again (`aegis.py:2051-2073`, `recorded_value` at 1930), and nothing
clears them when the stage changes. In run B the text `4 created, 0 revised`,
written at specify, was shown as `Changed:` at the design stop, at the
validate stop and in the State of the closed task. The design stop had an
empty `Evidence:`. Proposal P5.

### O5. Two summary labels have no space (reproduced)

Every summary block prints `Specification compliance:disabled` and
`Implementation quality:disabled`. `summary_lines` pads labels to 14 columns
and these two are longer (`aegis.py:1963`). Proposal P5.

### O6. A small model drops "summary first" after resuming (observed live)

The root pointer sends an existing task to `brief` and to what its
`Read next` line names: the step card and the journal. The contract is not on
that path, and the rule to show the summary block before anything else lives
only there. The hosted model reopened the contract in every session and always
led with the block. The local Qwen model never reopened it; its four resumed
sessions each replied with a summary of its own. Proposal P7.

### O7. The default layout turns a README update into a warning (observed live, 2 of 4 runs)

The build card asks for usage examples to be updated
(`steps/4_build.md:53-54`). `init` writes `[layout] docs = []`, so the
updated root `README.md` is reported as `outside-layout`. Run C logged a
deviation. Run B edited `.agentic/aegis.toml` on its own to add the file to
`docs`. Proposal P8.

### O8. The recommended focused test command fails by default (observed live, reproduced)

`test --impacted --base HEAD --no-fallback` exits 1 with
`no test_impacted template in .agentic/aegis.toml`, because `init` leaves that
template commented out. The build card qualifies the command; the contract's
command list (`.agentic/AGENTS.md:202`) does not. Runs A and D tried it and
fell back to a native command in one call. The error text is clear, so the
cost is one wasted call per build.

### O9. `status` does not show who is waiting (reproduced)

A row gives the ID, stage, type and title. It does not give the State status
or the pending question, in text or in `--json`. With several tasks the
operator has to run `summary` on each to find the one waiting for them.
`status --all` still says `1 open task journal(s)` for a done task, and with
none open the output ends with `Resume one with: ...` (`aegis.py:1247-1294`).
Proposal P9.

### O10. The report's diff line counts the workflow's own records (observed live, read)

| Run | Product change | Report line |
|---|---|---|
| A | 2 files, +37 | `8 file(s) changed, 257 line(s) added` |
| B | 4 files, +92 | `13 file(s) changed, 457 line(s) added` |
| C | 3 files, +48 | `11 file(s) changed, 286 line(s) added` |
| D | 2 files, +36 | `9 file(s) changed, 308 line(s) added` |

The number includes the journal, requirement files, knowledge pages and
context edits (`aegis.py:4704`). The comment above it says a human approving
the task reads that number. Proposal P10.

### Observations without a proposal

- **Done checklist.** The local Qwen model left every item unticked in frame,
  specify, design and build. `advance` recorded
  `(N Done checklist item(s) left unticked)` each time, as designed, so the
  human can see it in the Log.
- **Requirement granularity.** The same request became 2, 4, 4 and 3
  requirements.
- **Scope.** Accepting the frame also accepts its proposed behaviors. Run B
  proposed a readable discount value; "scope accepted" made it a new public
  function.

## Code findings

### C1. Sections are found by prefix, so journal writers can corrupt a journal (reproduced)

`section_bounds` takes the first level-two heading that equals the wanted name
or starts with it followed by a space (`aegis.py:1664`). The prefix exists for
`## Done checklist (current stage)`. With a Design note that contains
`## State machine` and `## Log format`:

- `pause` wrote the State fields into `## State machine` and deleted the two
  lines that were there; the real `## State` kept its old content, and the
  summary `pause` printed showed that old content;
- `log` appended to `## Log format` instead of `## Log`;
- `brief` showed the stale State and `check` reported `result: ok`.

Any level-two heading inside Design also ends the Design section for the
parser. The design card says "under these headings" and names no level
(`steps/3_design.md:30`). The live runs used level three or bold labels, so
it did not occur there. No test covers it. Proposal P4.

### C2. On Windows, output read through a pipe is not UTF-8 (reproduced)

`main()` sets only `errors="replace"` on the streams (`aegis.py:4933`). A pipe
on Windows then uses the ANSI code page. The journal on disk is correct UTF-8,
but `status`, `brief` and `summary` emit bytes that a harness decoding UTF-8
cannot read: `ș` and `ț` become `?`, and `î`, `é`, `ç`, the CLI's own `—` and
the `…` in diagram labels become invalid sequences. Setting `PYTHONUTF8=1`
fixes it, and the host adapters already do that. An agent that uses the plain
`AGENTS.md` entry reads titles and questions in the operator's language
damaged. Proposal P6.

### C3. An unscoped `check` applies every early-stage journal on the branch (reproduced)

With a second journal at frame on the same branch, `check` printed
`WARN stage-zone ... edited in stage 'frame'` for edits another task made in
build. The message does not name the task (`aegis.py:3257`). The specify,
design and build cards call `check` without `--task`. Proposal P11.

### C4. `secret-in-diff` flags ordinary code (reproduced)

`password = password.strip()` is reported as `possible secret (password
literal)`. The pattern accepts any non-space text after `:` or `=`
(`aegis.py:2547`). Proposal P12.

### C5. The documented lint command fails on a clean checkout (reproduced)

`python -m ruff check .` from `05_Software/aegis` (the command in
`05_Software/aegis/README.md:368`) reports 234 findings and exits non-zero.
No ruff configuration is tracked. `--select F,E9` passes, so none is a
pyflakes error. Most come from the frozen evaluator copies under
`evaluations/baselines/*/sources/`; `aegis.py` has one (ISC004). Proposal
P13.

### C6. Two earlier findings are still open (read)

- Comments cite check numbers that no longer match: `aegis.py:2884`, `2943`,
  `3130`, `3246`.
- Two docstrings use `@raises`: `aegis.py:4166`, `4550`.

### Minor observations

- `advance --skipped` without `--reason` is accepted without a note, and
  `advance` over a `pause --blocked` question prints nothing (reproduced).
- A scaffolded requirement left with its placeholder text passes `check`
  silently while it is a draft (reproduced).
- `kill_tree` imports `os` again inside the function (`aegis.py:3492`).
- Journal writes are not atomic (`aegis.py:279-282`), unlike the JSON
  sidecars. Twelve concurrent `log` calls lost nothing, so this stays
  theoretical.
- `anchor` hashes every file Git can see with no bound, and `fingerprint`
  raises if a file changes while it is hashed (read).
- `init` ends with `Next: ... task "<title>"` and does not point at
  `[commands]` or `[layout]` (`aegis.py:1132`).

## Host integration findings

Run C used the Pi package installed into an isolated configuration folder:
`setup.mjs install` and `doctor` both exited 0. The model called ten of the
twelve operations. The validate job returned an ID at once, was polled twice
and completed with `candidate_unchanged=true`. Non-ASCII text passed through
the adapter intact.

### I1. The adapter refuses task IDs the CLI accepts (reproduced)

`resume` with `438d9c7a` or `TASK-438D9C7A` returns a raw schema error,
`must match pattern /^TASK-[a-f0-9]{4,32}$/`. The CLI accepts both forms. The
pattern is in `shared/adapter.mjs:13`, `shared/operations.mjs:6` and
`opencode/plugin.mjs:10`.

### I2. Nothing compares the adapter version with the payload version (read, observed)

The installer's JSON reports `version` as the host's version, not the
package's. On the review workstation the user-level Pi package was 0.10.0
beside a 0.16.1 payload, and neither `status` nor `doctor` reports such a gap.

### I3. A concurrent `status` can fail while a job starts (read)

The lock file is created at `shared/adapter.mjs:295` and filled at `:309`.
`active()` (`:204-208`) parses it without handling an empty or half-written
file, so `status` or `job` in that window fails with
`Unexpected end of JSON input`.

### I4. Every Git failure reads as a missing installation (read)

`shared/adapter.mjs:54-55` reports any Git error as "Open a Git checkout with
AEGIS installed", including a missing Git or a permission problem.

### I5. The Claude Code installer may be blocked by the host's own files (deduced)

`claude/cache.mjs:12,18-21` hashes every file in the native cache, including
the `.in_use/<pid>` markers Claude Code writes there, so `doctor`, `update`
and `uninstall` (`claude/setup.mjs:42,79`) may refuse while the host runs. Not
run.

### Lower

- A stale lock has no recovery path and its messages give no file path.
- A reused PID keeps a dead job `running` (`shared/adapter.mjs:43-46,198`).
- `run` returns any active job as `duplicate: true`, whatever its task or
  kind (`shared/adapter.mjs:300`).
- A failed Codex registration leaves `update` refused
  (`codex/setup.mjs:56,66-79`).
- `diff` (up to 32 MiB), `job` responses and job logs are unbounded.
- A CLI call that passes its 60 s limit is reported as "Could not run
  installed AEGIS".
- `shared/runtime.mjs:48` says "OpenCode backend" on every host.
- `PYTHONUTF8=1` is inherited by the project's configured test commands.

Still open from 2026-11-17: the case-sensitive path comparison in
`claude/cache.mjs:19`, cancellation outside Windows and Linux
(`shared/process-tree.mjs:12`), install backups that are never pruned
(`shared/install.mjs:74-81`), and the hand-written OpenCode tool schemas
(`opencode/plugin.mjs:24-47`; the missing arguments were added).

No shell use or injection route was found.

## Documentation findings

All 113 documented command lines parse against the argument parser, and the
`--help` of all 20 subcommands runs. 210 links were checked.

Re-checked at the source:

- `README.md:176` says "15-file managed payload"; 18 files are tracked.
- `07_Delivery/README.md:4-6` says 0.16.1 is "not committed, tagged or
  published yet"; commit `107689c` and tag `aegis-0.16.1` exist.
- `07_Delivery/README.md:15-20,22,39,54` link into `07_Delivery/dist/`, which
  `.gitignore:36` ignores. The file says the links refer to a local build, but
  `06_SoftwareDocu/00_Index.md:4-5` sends readers there and a clone has no
  archives.
- `06_SoftwareDocu/09_CLI_Reference.md:1007` and `.agentic/CLI.md:1049` give
  "Exit 124" for a timed-out command. That holds for `test`; `check --run`
  exits 0, or 1 with `--strict`.

From the delegated audit:

- `01_Documentation/Project_Context.md:27-28`, `06_SoftwareDocu/07_FAQ.md:346`
  and `06_SoftwareDocu/00_Index.md:45-46` still imply this repository runs
  AEGIS on itself.
- `06_SoftwareDocu/08_Prompt_Cheatsheet.md:103-104` misdescribes the result of
  a first `check`.
- `06_SoftwareDocu/09_CLI_Reference.md:408-410` and `.agentic/CLI.md:425-427`
  mention an "acceptance criteria" field that does not exist.
- `06_SoftwareDocu/01_Install_and_Setup.md:378-379` omits the `.gitignore`
  block when describing removal.
- The `check --help` epilog calls an unknown task ID "a usage error"; it exits
  1, not 2.
- `00_Planning/03_Companion_CLI.md:40` omits `--dry-run`;
  `00_Planning/02_Artifacts_And_Formats.md:170-171` still describes template
  blocks in the component and spec templates;
  `00_Planning/05_Implementation_Phases.md` contradicts itself (lines 108-110
  and 140-142 against 23).

Gaps for a new operator:

- Guide 01 does not say what to reply at a checkpoint, how to resume in a new
  session, or how to read the summary block.
- Nothing says what to do with `outside-layout` on a first run, or that
  `[commands]` and `[layout]` deserve a look before the first task.
- The first `check` in a repository with no commit prints five `NOTE` lines
  without explanation.
- The pointer hard-codes `python`; some systems only have `python3`.
- Nothing lists which files to commit after a task is done.

## Status of the 2026-11-17 code findings

| Finding | Status |
|---|---|
| C1 secret scan blind under `color.ui` or `diff.external` | fixed (`aegis.py:2574-2576`) |
| C2 `init` traceback on a non-UTF-8 file | fixed (`aegis.py:274-276`) |
| C3 multi-line task title | fixed (`aegis.py:1155`) |
| C4 uninitialised submodule fingerprint | fixed (`aegis.py:659-668`) |
| C5 review rounds stop at 6 | fixed (`aegis.py:1373-1376`) |
| C6 archive documents with dangling links | fixed per the changelog; archives not rebuilt here |
| C7 OpenCode tool arguments | fixed; schemas still hand-written |
| C8 lock kept when the closing fingerprint fails | fixed (`shared/worker.mjs:39-46`) |
| C9 stale check numbers in comments | open (C6 above) |
| C10 `@raises` in two docstrings | open (C6 above) |

## Proposals

Ordered by effect on the ordinary path, then by size. Each is a note, a
default or a format change; none refuses an action.

| # | Change | Addresses | Size |
|---|---|---|---|
| P1 | In checkpoint mode, when `advance` leaves a stage with no pause recorded for it, print a `Note:` and add `(checkpoint: no pause recorded)` to the Log line | O1 | about 10 lines, 2 tests |
| P2 | In the validate card, tick the checklist first and run `report` last; have `report` leave its own `report appended` item out of the count | O2 | card wording, about 5 lines |
| P3 | Keep the coverage table header row in new journals: move it out of the stripped comment | O3 | template only |
| P4 | Match section names exactly, or with a `(` suffix only; add a test with `## State machine` in a Design; say "level-three headings" in the design card | C1 | 1 line, 1 test, 1 phrase |
| P5 | Pad summary labels to the longest one; in `pause`, do not carry `changed`, `evidence` and `issues` from a record of another stage | O4, O5 | about 6 lines |
| P6 | Write UTF-8 to stdout and stderr when they are not a console | C2 | 1 line |
| P7 | After the summary, `pause` prints one `Note:` telling the agent to show the block first and then the choices | O6 | 2 lines |
| P8 | `init` puts `README.md`, and `docs/` when present, into `[layout] docs` | O7 | a few lines |
| P9 | `status` shows the State status and `next` per row and in `--json`; word the header as task journals, not open ones, under `--all` | O9 | about 10 lines |
| P10 | The report's diff line gives product files and workflow records separately | O10 | a few lines |
| P11 | `stage-zone` names the task; the step cards call `check --task TASK-<id>` | C3 | message and card wording |
| P12 | The password pattern requires a quoted literal on the right-hand side | C4 | 1 pattern |
| P13 | Track a ruff configuration that excludes the frozen baseline sources, and fix the one finding in `aegis.py` | C5 | 1 file |
| P14 | Adapter: normalise task IDs as the CLI does; tolerate an empty lock file; print the adapter and payload versions in `status` and `doctor` | I1, I2, I3 | small, per item |
| P15 | Correct the stale statements; add half a page for operators: what to reply at a checkpoint, resuming in a new session, reading the summary, what to commit after done | Documentation | prose only |

P6 has one caveat: Windows PowerShell 5.1 decodes piped output with the
console code page, which already mangles today's output; agent harnesses read
UTF-8.

Working advice that needs no change:

- With a 64K model, keep checkpoint mode and start a new session per stage.
- Reply with the task ID and the decision on one line.
- With a strong model, accepting the frame and asking for autopilot costs two
  operator turns.

## Validation run

- `python -m pytest -q 05_Software/aegis/tests`: 529 passed, 2 skipped in
  256.81 s.
- `python -m ruff check .` in `05_Software/aegis`: 234 findings;
  `--select F,E9` passes.
- `python template/.agentic/aegis.py --help` and the help of all 20
  subcommands run.
- `git status` of this repository was the same before and after the review,
  apart from this file.

## Not verified

- The Codex, OpenCode, Qwen Code and Claude Code hosts were not run; their
  sources were read. I5 is deduced.
- Explicit review (`[review] enabled = true`), `review.mjs`, the adoption
  stages and diagrams were not exercised with a model.
- Slash commands of the Pi package: pi's non-interactive mode passes them to
  the model as text.
- Linux and macOS behavior.
- A repository large enough to press on the context window, and repeated runs
  per configuration.
- A lost update from concurrent journal writes was not reproduced.
- The delivery archives were not rebuilt or inspected.
