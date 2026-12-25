# 01 - Workflow and stages

The workflow contract is the installed `.agentic/AGENTS.md` plus one step
file per stage. A task journal records the current stage and evidence. The CLI
writes it when the agent decides (`advance`, `pause`, `log`, `ruling`,
`verdict`); it never advances a stage on its own.

## Scope and operating rule

Use AEGIS for changes that add or change a durable product rule, as
[Admission](#admission) defines; documentation accompanying that implementation
stays with the change. Bug fixes that restore intended behavior, local UI
adjustments, refactors and test, docs or tooling fixes are made directly.
Documentation-only updates in this repository are reviewed directly, outside
AEGIS, under the maintainer's scope instruction. Do not use it for repository-only work,
version assignment, delivery/package construction, publication, or deployment.
Those operations may carry an AEGIS-governed implementation, but are not
themselves a workflow task.

The workflow is advisory. A step can be skipped only by recording the reason
truthfully; `check` reports evidence gaps and configuration issues, while
`check --strict` is the optional CI enforcement boundary.

## Semantic analysis protocol

Frame, Specify, and Design use the shared **Analyze -> Challenge -> Write ->
Audit** cycle. The agent selects relevant evidence, challenges ambiguity and
contradictions, writes the durable stage artifact, and audits the result for
unsupported invention and missing coverage. Material claims are classified as
`STATED`, `OBSERVED`, `INFERRED`, or `UNKNOWN`; observed repository facts cite
paths. This records evidence and decisions without requesting hidden reasoning.

Classify clauses separately. `STATED` carries user words or a cited authoritative
clause without added conclusions. An inspected test definition is `OBSERVED`,
not an executed test. Projecting it into a new interface example is `INFERRED`
and needs its premises. A feature request proves neither a current defect nor
existing storage or accumulated data; unsupported current conditions stay unknown.

An unknown becomes a decision-blocking question only when implementation
cannot proceed safely without an answer. Other unknowns remain explicit in the
Frame, draft requirement/spec, or task design rather than being silently converted into
product behavior.

Save the Frame and pending questions before pausing. Unresolved destructive
targets or recovery policy block scope; permission to defer those questions is
not their answer. On resume, separate the reported Problem from the accepted
Desired outcome. Reuse the created journal after failed edits. Frame records the
existing requirements that already cover the work on the `requirements:` line.

## Ordinary lifecycle

| Stage | Step file | Implemented responsibility |
|---|---|---|
| `frame` | `steps/1_frame.md` | Read current project context and relevant environment references; analyze the idea and evidence; record scope, constraints, success signals, unknowns and proposed behavior in the Frame card. |
| `specify` | `steps/2_specify.md` | Build a behavior inventory and coverage table; map every atomic behavior to exactly one requirement; derive concrete positive, boundary and failure verification; add a spec for exact contracts that do not fit safely in requirement prose. |
| `design` | `steps/3_design.md` | Record the shortest sufficiently constrained, requirement-linked implementation path; scale depth with interface, state, trust, concurrency, migration and operational risk; preserve material open decisions in the task; draw optional diagrams for the human when `[diagrams] enabled = true`. |
| `build` | `steps/4_build.md` | Write and observe the expected failing test before implementation; carry out declared manual/inspection methods after the change; update traceability and affected context as implementation or setup changes. |
| `validate` | `steps/5_validate.md` | Reconcile project/environment context, component knowledge and active contracts with the candidate and authorized intent, editing existing sections in place; retain proposals in task history; complete final strict verification after edits and review; append the report and close the task to `done`. |

## Admission

AEGIS governs changes that add or change a durable product rule: logic, data,
security, performance, integrations, or a product-wide UI rule such as a
theme, layout system, accessibility or interaction convention. A rule applies
to a class of things and a later change could break it, so a test should catch
that. Other changes are made directly, with no journal or requirement: a bug
fix that restores intended behavior, a local UI adjustment (one element's
position, spacing, wording or style), a refactor with no behavior change, or a
test, docs or tooling fix. A fix that contradicts an active requirement, adds
behavior, or touches security or data handling uses AEGIS. The user's explicit
choice wins; otherwise the agent states `LANE: direct|aegis - <why>` in one
line and carries on.

The rule sits where the agent decides to enter: the managed root digest that
`init` writes, the contract's `## Scope`, the Claude session hook and the host
skill descriptions. Requirements therefore accumulate only for rules, and
project context is not loaded for direct changes.

Every task walks one stage order. Specify is skipped when the requirements
frame recorded already cover the change and it adds nothing they do not say;
design has its own skip rule. Frame, build and validate are never skipped. A
skipped stage is still a finished one: in checkpoint mode it pauses for the
user before `advance --skipped`. An
older journal's `path:` header line is kept and no longer changes the order.

For automated requirements, build records the actual failing selector/command,
non-zero exit and expected missing-behavior reason before implementation.
An existing `Manual:` or `Inspection:` verification instead needs a recorded
observation after the change. For governed software work, anchor the starting
tree before implementation, then review evolution after the edits.

Validate corrects first and proves last. Every candidate edit, knowledge and
context pages included, comes before the single final proof; after it only
journal records change, and any other edit needs fresh review and proof. A
wrong assumption goes back with `advance TASK-<id> --to <stage> --reason
"<why>"`, which waits for the user and clears enabled review verdicts while
keeping the consumed round.

Validate then logs the final result, appends the `report` and closes the task.
In checkpoint mode it pauses with "Close the task?" and advances to `done` when
the user closes; in autopilot it advances to `done` when the proof passed and
otherwise pauses as blocked. Committing, pushing and pull requests follow the
repository's procedures. A journal left at the former `deliver` stage closes
through validate with `advance`.

## Project-configured verification

`.agentic/context/project.md` describes the project's current purpose,
responsibilities, constraints and implementation entry points.
`.agentic/context/environment.md` links current setup and verification guidance.
Populate verified facts during frame or adoption, update affected sections when
facts change, and reconcile at validate. Sections are edited in place, never
added per task; `check` reports a page above `[context] page_kb`
(`context-size`) or a level-two heading written twice (`duplicate-heading`). For a new project, add responsibilities
as they are implemented; draft/task records hold planned behavior.

Project documents, component pages and active requirements/specs state current
positive behavior, including meaningful security and failure responses. Journals,
Git and the changelog hold history. A conflict with an established requirement
calls for investigation or an authorized change, not a weaker replacement rule.
Missing or partial context is compatible with the advisory workflow.

Before testing in a new checkout, follow the project's documented readiness
checks from the environment guide and its canonical references for runtimes,
dependencies, services and working directory. Diagnose
missing prerequisites directly. AEGIS supplies no automatic installer or
framework-specific test adapter; setup stays within existing user authority.

During build, use the smallest native command that proves the behavior increment.
Where the configured runner honors selectors, preview and run with:

```text
python .agentic/aegis.py test --impacted --base HEAD --dry-run
python .agentic/aegis.py test --impacted --base HEAD --no-fallback
```

A preview executes nothing and is not proof. Unavailable selection with
`--no-fallback` exits without running tests; choose a focused project command
or defer full verification. The flag cannot make a runner that ignores selectors
focused. Existing callers without it retain full-suite fallback.

Schedule `check --task TASK-<id> --strict --run` after final edits and review.
Avoid a separate full `test` immediately beforehand or an impacted run that
expands to the same full suite. Relevant failures or subsequent candidate
changes require fresh proof. Ordinary prose corrections require semantic and
traceability review rather than an automatic extra runtime run. This scheduling
is agent guidance, not a CLI execution quota or a cache of reusable test results.

Current proof cannot recreate an unrecorded red result or build-start anchor.
Do not create an anchor at Validate to conceal that history gap. Leave an
unperformed evolution item unchecked with its applicability reason or remaining
limitation. Reading test assertions, finding linked tests and receiving static
check exit zero are not test passes. Existing executed tests may verify a repair
when their actual cases and results establish the restored contract.

## Interaction boundaries

Checkpoint mode is the default. It records a `pause` after every stage, shows
the printed summary block and three or four concrete choices, and waits; when
the user continues, `advance` moves the journal on. Choices name the next stage,
a specific revision or earlier-stage route, and pausing the workflow.

The optional `[interaction] autopilot` Boolean in `.agentic/aegis.toml`
defaults to `false`, including when the table or key is missing. An invalid
value also fails safe to off. Autopilot advances between stages; a
decision-blocking question still stops it with `pause --blocked`. Neither mode
commits, pushes or opens pull requests. New journals record the resolved mode;
an explicit user instruction may override the configured default for that
task. Neither child tasks, rulings nor review adds a stop beyond these
configured boundaries.

An explicit stage stop still applies in autopilot and is recorded with
`pause`. An `advance` with no pending decision leaves the State `ready`.
`pause` and `advance` save the State before the reply; its `next` names one
action or scoped decision, while the checkpoint menu belongs in the response.

### Optional Design diagrams

Require the TOML Boolean `[diagrams] enabled = true` and substantive Design.
Missing/non-list `types` defaults to `["structure"]`; `types = []` creates no file
or link. Unknown names are ignored; a list with no known type draws nothing.
A skipped Design draws nothing. Classify structure nodes from
proposed node edits independently of edges: a new connection does not make an
unchanged reused node changed.

Checkpoint responses show the actual fenced summary, every saved diagram heading
and complete Mermaid block, then choices. Autopilot saves diagrams and reports
their path in `changed`, without displaying blocks or adding a stop. An explicit
Design stop still completes applicable artifacts and keeps the header at Design;
it does not select checkpoint display.

Record material accepted deviations immediately and say them in the
conversation:

```text
DEVIATION <stage>: <what> - <why accepted, or what it costs>
```

A deviation exists only when the candidate, agreed scope, design or contract,
or confidence in required verification materially departs from what was
planned. Examples include retaining an implementation outside the agreed
design, weakening or skipping required verification, retiring a requirement,
accepting unexpected candidate files, or retaining unrequested work found in
review.

Corrected shell quoting, failed searches, rejected atomic patches, mistyped
paths, transient command failures, expected red tests, and unrelated findings
are operational details rather than deviations because they do not change the
candidate, scope, or evidence.

## Component knowledge discovery

`python .agentic/aegis.py components` gives agents a deterministic, read-only
list of component titles and repository-relative knowledge-page paths. Frame,
Specify, and Design use it when the relevant page is not already known;
Build and Validate use it only when an additional unnamed component is
discovered; adoption uses it to avoid duplicate pages. The command interprets
titles only, creates no registry or metadata, and leaves the page's Routing
section, exact source, and focused tests authoritative.

## Explicit review is policy, not a stage

The optional `[review]` configuration controls explicit review evidence:

```toml
[review]
enabled = false
max_fix_cycles = 2
```

When enabled, validate follows `steps/review.md`: two independent reviewers
judge the same candidate, and the coordinator records their `spec_compliance`
and `implementation_quality` verdicts with `verdict`, using `approved` or
`changes_required`. A candidate change invalidates both verdicts while retaining
the consumed round and historical findings. The policy permits one
initial review plus up to `max_fix_cycles` fix-and-re-review rounds, then
requires human direction.

This source checkout has no installed policy; the example shows payload defaults.
An installed project's actual configuration determines whether review runs.
Disabling it skips only the explicit verdict contract and bounded loop; it
never skips semantic review, knowledge updates, full validation, strict checks,
or the closing checkpoint.

Reviewers inspect current linked files, including untracked scope, and focused
proof due at that phase. Semantic corrections and current documentation precede
review; final full strict proof follows both approvals. Its pending checklist is
not itself a reason to reject a review. With `max_fix_cycles = 0`, only the initial
round is allowed. An unresolved final round needs the specific human scope/policy
decision; proposing an exception does not accept it.

## Durable resume state

The task journal is the durable history. The agent edits its Frame,
Requirement coverage and Design; the CLI writes the rest:

- **Log:** a compact append-only progress-and-evidence ledger, not an execution
  transcript. `advance` writes stage transitions and `log` adds material
  engineering or scope changes, consolidated verification, blockers, approvals
  and deviations, each prefixed with the date and stage. Routine tool use,
  corrected retries and detail already held elsewhere do not belong there.
- **Rulings:** append-only durable decisions written by `ruling`; a later
  ruling supersedes an earlier one by ID, and earlier lines are never edited.
- **State:** one replaceable resume snapshot written by `advance` and `pause`,
  with `status`, `reported`, `next`, `must_read`, `changed`, `evidence`,
  `issues` and the review fields `verdict` records. It is never edited by hand.

Every session ends with `advance` when the stage is finished, otherwise
`pause`, also after a record-only update or an explicit stop. Both commands
print a summary block that opens the reply. They also print notes, never
refusals, for a record an edit put out of shape: a stage section still empty, a
repeated header key, or Rulings lines that `ruling` did not write. Repair a rejected edit in the same journal rather than
creating another task; `task` refuses a bare task ID as a title.

Older journals stay readable: one with `## Handoff` and `## Stage report`
keeps them until the first `advance` or `pause` replaces both with a State.

Resume safely:

1. Run `python .agentic/aegis.py status` when the task ID is unknown.
2. Run `python .agentic/aegis.py brief TASK-<id>`.
3. Read the project profile and relevant environment sections when present,
   then what `Read next` names: the current step file and the State
   `must_read` paths. While the State waits on the user, `Read next` also
   names the `advance` that moves on when they continue. Confirm relevant
   claims against this checkout; context-file presence alone is not evidence.
4. Read the full journal wherever detail is omitted, stale, unresolved, or
   required by the current stage; then continue at the first open item.

`brief` never proves the recorded state is still true. `summary` prints the
recorded State and never replaces required journal, source, or evidence reads.
In an intact session, reuse unchanged instructions and documents already read.
After compaction or lost context, follow the resume procedure and required full
reads.

## Executing through a host integration

The host's AEGIS agent or skill reads root guidance, the installed contract,
the named task's brief/journal and its current stage. A session-local task
pointer is only a convenience; restarting a host or changing branches requires
rechecking durable state. Codex bridge calls are stateless, so callers supply
the task identifier on each task-scoped operation.

Host `check` operations run static checks only. An advisory exit of zero is
not evidence that tests passed. Host `run` starts either a configured test
command or final `check --task ID --strict --run --json`, returning a job ID.
The coordinator polls `job`, reads the actual output and exit code, checks
whether the candidate changed during execution, and records the result.
Cancellation and interrupted-worker recovery retain enough state to inspect
uncertain processes before another run is allowed.

Claude's `SessionStart` and AEGIS-run `PreToolUse` hooks supply bounded context
and reminders, including the admission rule. They do not write journal state, approve tools, run tests or
advance the task. Host review agents return evidence to the coordinator;
their verdicts do not substitute for final configured verification.

## Adoption and child tasks

Existing-repository adoption follows `steps/adopt.md`:

```text
survey -> components -> close -> done
```

Survey populates current project/environment context from verified repository
facts. Component sessions describe actual positive responsibilities and agreed
behavior from source and tests. Suspected defects and investigation evidence
belong in the journal; confirm intent before activating a disputed new
requirement and preserve existing contracts while investigating. Close reconciles
the context, knowledge pages and register. Adoption keeps its own lifecycle.

Large work may use optional one-level child tasks. A child keeps its own
journal, branch/base, requirements, evidence, validation and closing
checkpoint. The child has the only `parent:` link; creating it never rewrites
the parent. The parent validates the integrated candidate, and visibility is
limited to child journals present in the current checkout. A reviewer session
is not automatically a child task: review of a candidate and independently
scoped implementation work have different records and responsibilities.
