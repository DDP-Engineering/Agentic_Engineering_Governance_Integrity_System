# AEGIS

**Agentic Engineering Governance & Integrity System**

AEGIS is a repository-local, offline-first workflow for agent-driven software
development. It gives an agent and its human collaborator a durable way to
record requirements, implementation decisions, validation evidence, and
delivery boundaries. The core needs no hosted service, database, hooks, or
model API and performs no automatic Git actions. Optional integrations connect
this workflow to coding-agent hosts, including host tools and advisory hooks.

The workflow is advisory by default: it helps people and agents notice gaps;
it does not silently block work or grant authority to commit, push, publish,
or deploy. An optional strict check provides a CI boundary when a project
wants one.

## Highlights

- **Plain, portable records:** requirements in TOML; specifications, journals,
  rulings and knowledge pages in Markdown; anchors and evolution evidence in
  JSON.
- **A practical workflow:** five stages—`frame`, `specify`, `design`, `build`
  and `validate`—for changes that add or change a durable product rule; bug
  fixes and local UI adjustments are made directly. Validate closes the task;
  committing and publishing stay with the developer.
- **Agent-friendly continuity:** deterministic `brief` and `summary` views,
  CLI-written journal state (`advance`, `pause`, `log`, `ruling`, `verdict`),
  and optional one-level child tasks support feature-by-feature work across
  sessions and developers on separate branches.
- **Evidence, not theatre:** configured tests, impacted-test selection,
  anchors, evolution reports, and 24 advisory checks keep the work auditable.
- **Optional explicit review:** repositories can enable independent
  specification-compliance and implementation-quality verdicts with a bounded
  fix-and-re-review loop. Review never replaces ordinary validation.

AEGIS includes the core workflow, the five
host integrations, strengthened stage contracts, and configurable checkpoint
or autopilot interaction. No host package has been published to a package registry.
See the [changelog](CHANGELOG.md) for the current version and its changes.

## Install AEGIS in a repository

Copy the reusable payload from this repository into the target repository:

```text
05_Software/aegis/template/.agentic/  ->  <your-repository>/.agentic/
```

Then run this from the target repository root:

```bash
python .agentic/aegis.py init
```

`init` creates missing AEGIS data folders, creates `aegis.toml` only when it
does not already exist, and adds managed guidance blocks to `AGENTS.md`,
`CLAUDE.md`, and `QWEN.md`. It never initializes Git unless you explicitly
ask it to:

```bash
python .agentic/aegis.py init --git
```

For the complete setup, configuration, and upgrade guidance, see
[Install and setup](06_SoftwareDocu/01_Install_and_Setup.md).

## Optional agent plugins

OpenCode, Codex, Pi, Qwen Code and Claude Code integrations are developed under
`05_Software/aegis/integrations/`. They invoke the selected Git checkout's
installed `.agentic/aegis.py`; the repository contract and journal continue to
govern the work.

OpenCode adds an Aegis agent; Codex adds the `aegis:aegis` skill and review
roles; Pi and Qwen add native extensions; Claude Code adds a plugin with
commands, review agents, MCP tools and advisory hooks. These are different host
entry points, so an agent dropdown is not expected in every application.
All five share tracked verification with persistent job logs and duplicate-run
detection. Each user keeps their own host account, model and permissions.

Build and share a **complete package**, not a raw integration source folder:
the builder supplies shared libraries such as `lib/bridge.mjs`. See
[Agent plugins](06_SoftwareDocu/Agent_Plugins.md) for installation and
[implementation status](00_Planning/05_Implementation_Phases.md) for the tested
Windows/Linux environments and remaining Desktop/model-workflow checks.

## First use

Tell your coding agent to use the workflow, for example:

```text
using aegis workflow, implement <your change>
```

Useful commands from the governed repository root:

```bash
python .agentic/aegis.py status
python .agentic/aegis.py brief TASK-<id>
python .agentic/aegis.py check
python .agentic/aegis.py trace --format md
python .agentic/aegis.py test --impacted --task TASK-<id>
```

`brief` is the richer bounded resume view; `summary` prints the recorded State
that `advance` and `pause` write. The authoritative command syntax
is always available through `python .agentic/aegis.py --help`.

## Repository layout

| Path | Purpose |
|---|---|
| [`00_Planning/`](00_Planning/) | Implemented design record and maintenance boundaries. |
| [`01_Documentation/`](01_Documentation/) | Repository standards, including code style. |
| [`02_Tools/`](02_Tools/) | Release-building scripts and development prompt-evaluation tools. |
| [`03_Hardware/`](03_Hardware/) and [`04_HardwareDocu/`](04_HardwareDocu/) | Hardware-related material and supporting documentation. |
| [`05_Software/aegis/`](05_Software/aegis/) | AEGIS product source, template payload, tests, and product README. |
| [`06_SoftwareDocu/`](06_SoftwareDocu/) | User guides, examples, team setup, FAQ, prompt cheatsheet, and CLI reference. |
| [`07_Delivery/`](07_Delivery/) | Versioned archives, checksums, manifests, and publication records. |

The reusable product payload is
[`05_Software/aegis/template/.agentic/`](05_Software/aegis/template/.agentic/).
It is the source of truth for managed AEGIS files. This checkout has no root
`.agentic/` installation: repository maintenance follows the root `AGENTS.md`,
and `.agentic/` paths in these guides describe an installed downstream project.

## Environment and development setup

The AEGIS core runs on **Python 3.11 or newer** and uses only the Python standard
library at runtime. Git is strongly recommended: without it, AEGIS still
works, but diff-based checks, impacted-test selection, anchors, and evolution
reports cannot run.

The optional integrations additionally require **Node.js 22 or newer**, Git,
and a compatible host installation. Their installers record runtime paths;
they do not install a model or configure a provider. CLI and Desktop can share
an integration when they use the same supported local backend/configuration.
Remote or WSL CLI environments need their own installation; Claude Desktop WSL
plugin sessions are currently unsupported.

For product development, make Node.js 22+ and Git available, create an isolated
Python environment, and install `pytest` and `ruff` from your approved package
source or local cache. The product suite includes the JavaScript integrations:

```powershell
Set-Location 05_Software/aegis
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install pytest ruff
python -m pytest -q tests
python template/.agentic/aegis.py --help
```

On macOS or Linux, activate the environment with
`source .venv/bin/activate`. The runtime payload itself has no package-install
step.

## Validation and releases

For changes to the AEGIS product, run the product suite from
`05_Software/aegis/`:

```bash
python -m pytest -q tests
python template/.agentic/aegis.py --help
```

Versioning and release construction are repository operations, not AEGIS task
stages. Maintainers build verified Windows and Linux archives from the
repository root with:

```powershell
py -3.12 02_Tools/build_aegis_release.py --version <x.y.z>
```

The builder validates the 18-file managed payload, runs the product suite,
checks both archive inventories, and writes checksums and release metadata
under `07_Delivery/`.

With the core archives built, assemble the host archives, the documentation
ZIP and the delivery records of the same version:

```powershell
python 02_Tools/build_aegis_delivery.py --version <x.y.z>
```

This builder adds the installation manuals to each host package and writes the
checksums of all archives. It does not publish. The
[tools guide](02_Tools/README.md) describes both builders.

Assemble the agent package directories on their own, outside a delivery and
without assigning a version:

```bash
node 02_Tools/build_agent_plugins.mjs --output <fresh-output-directory>
```

This builder copies the native host resources and shared runtime into five
complete package directories. It refuses to overwrite an existing host package
directory and does not publish packages or replace runtime verification.

## Documentation

Start with the [user documentation index](06_SoftwareDocu/00_Index.md). It
covers installation, the file layout, feature and direct-change examples,
repository adoption, team CI, the FAQ, prompt cheatsheet, and full CLI
reference.

When the user documentation differs from the installed payload, the payload
(`.agentic/AGENTS.md`, its stage files, and `aegis.py --help`) is authoritative.

## License

AEGIS is licensed under the [PolyForm Noncommercial License 1.0.0](LICENSE.txt).
Commercial use requires a separate license; see the license file for contact
details and terms. Licensing is declared once in [REUSE.toml](REUSE.toml); the
payload copied into other repositories keeps a short SPDX tag in each file, and
the bundled third-party modules keep their own MIT notices.
