# AEGIS 0.17.0 delivery build - 2026-12-25

Local build from `master` commit `2ce97ba`, with no uncommitted source
changes: source-preparation.diff is empty. The source version is 0.17.0 and
its CHANGELOG.md release date is 2026-12-25. Packaging is a repository
operation, so no AEGIS task journal was used.

The commit is pushed to `origin/master`. The annotated tag `aegis-0.17.0`
marks the commit that records this build; the archives stay local.

## Construction

1. `py -3.12 02_Tools/build_aegis_release.py --version 0.17.0` verified the
   18-file payload, ran the complete product suite and wrote the core pair
   with SHA256SUMS, release-manifest.json and RELEASE.md.
2. `python 02_Tools/build_aegis_delivery.py --version 0.17.0` assembled the
   five host packages with `build_agent_plugins.mjs`, added the plugin
   installation collection, Agent_Plugins.md, Project_Context.md and a
   host-specific INSTALLATION_GUIDE.md to each, and archived every host as one
   Windows ZIP and one Linux tar.gz with an executable install.sh. It also
   wrote the documentation ZIP (the 06_SoftwareDocu tree plus the license),
   dist/SHA256SUMS and the delivery records of this folder.

## Verification

- Product suite, run by the core builder: **534 passed, 2 skipped**. The two
  skips are symlink cases that Windows does not support. BUILD_TESTS.txt
  retains the builder output.
- All 13 archives match their SHA-256 in dist/SHA256SUMS, which equals
  DELIVERY_SHA256SUMS, and every ZIP passes its integrity test.
- Core: 36 members in each archive. The packaged CLI reports 0.17.0.
- Host inventories: OpenCode 48, Codex 50, Pi 48, Qwen Code 52, Claude Code 57.
  All five host manifests report 0.17.0.
- 75 packaged JavaScript files pass `node --check`.
- Linux install.sh is 0755 in both the ZIP and the tar.gz archives.
- Documentation ZIP: 41 files.

Not run: native host installation, Desktop GUI acceptance, model-driven
workflows on the packaged archives and Linux execution. The slide decks were
checked by their text and package validation, not rendered. Relative static
imports of the packaged JavaScript and the links inside the documentation ZIP
were not re-checked for this build. The tracked `gpt-6.2-sol` evaluation
reference was measured on an earlier 0.17.0 payload, before the design and
diagram cards took their released wording.

SHA256SUMS and release-manifest.json cover the core pair. DELIVERY_SHA256SUMS
and delivery-manifest.json cover all 13 archives, relative to ../dist/. All
build artifacts remain local; dist/ is ignored by Git. This build replaced
the 0.16.1 dist/SHA256SUMS; those checksums remain in
../aegis-0.16.1/DELIVERY_SHA256SUMS.
