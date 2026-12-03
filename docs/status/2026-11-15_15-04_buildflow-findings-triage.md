# BuildFlow findings triage — status (partial)

Session date: 2026-11-15 15:04 CET
Trigger: a full `buildflow --fix --build-mode=full --budget 15m --log-level warn
--max-time 15m --lifecycle-summary` run against the fork, binary build `1d474a0`,
result: `passed with warnings`, 107/125 steps, exit code 0, 55 findings
(33 info, 8 no-op, 8 skipped via config, 45 not applicable).

This report covers **only** that run and what happened while triaging it. It is
written after the triage was interrupted, so the split between done and not done
is the point of the document.

---

## 1. What the run actually reported (inventory)

The run's own summary, cross-checked by drilling into each tool with
`buildflow -s <tool> --format finding`:

| Tool                    | Findings                                   | Class                                                                    | Disposition                          |
| ----------------------- | ------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------ |
| `go-structure-linter`   | 23 (2 warning + 21 info)                   | 21× `testdata-directory`, `assets/`, `internal/`                         | **Not started**                      |
| `art-dupl`              | 14 (= 7 unique clone groups × 2 instances) | 6 test-boilerplate groups, 1 production group                            | **Partial**                          |
| `branching-flow [go]`   | 18                                         | 17 unique rules (1 duplicated rule)                                      | **Partial**                          |
| `branching-flow [root]` | 12                                         | same 17 minus the panic-lane dups                                        | **Partial**                          |
| `flake-meta-checker`    | 5                                          | 2 meta blocks missing `maintainers`/`platforms`, 1 missing `mainProgram` | **Not started**                      |
| `oxlint`                | 14                                         | all inside `packages/**` (upstream-owned)                                | **Deliberate non-fix, undocumented** |
| `todo-check`            | 1                                          | `packages/core/src/fiber.ts:61` "async validation" (upstream)            | **Deliberate non-fix, undocumented** |

Preflight warnings (advisory, never gate-failing):

1. `docs/agents-md-size` — AGENTS.md 448 lines, max 220, excess 228.
2. `quality/formatter-fingerprint-drift` — oxfmt `0.75.0 -> 0.75.0` and cargo-fmt
   with **identical version strings**. Suspicious: an identity hash changed while
   the version did not.
3. `quality/dprint-remote-plugins` — `dprint.json` fetches 4 plugins from
   `plugins.dprint.dev`.

Other run observations worth recording:

- `env-guard: cache mount is dead; rewrote env for all tool spawns: GOCACHE
  /home/lars/.cache/cordis/go-build -> /home/lars/.cache/go-build`. The flake
  devShell's `shellHook` still exports a path that does not exist; BuildFlow
  silently repairs it on every run. AGENTS.md documents `~/.cache/go-build` as
  the healthy default, so the shellHook is the stale half.
- `regression verdict: 17 steps slower than baseline`, including
  `nix-flake-check 3.6s -> 71.6s` and `nix-build 16s -> 73.6s`. Every step is
  cold-cache-shaped (a `nix flake update` ran in the same invocation, and the Go
  cache was rewritten). Not evidence of a code regression.
- Repair steps that "ran" (`cargo-clippy-fix`, `cargo-update`, `go-fix` ×2,
  `go-mod-normalize` ×2, `go-mod-tidy` ×2, `go-mod-update` ×2,
  `nix-flake-update`, `pnpm-update`) produced **no** worktree delta; the only
  auto-fix with content was `dependabot-auto-configure` (8 entries).
- `pnpm-update` logged 16 "kept … inside their declared range" warnings across
  `package.json`, `packages/create`, `env`, `fs-node`, `hmr`,
  `logger-console`. Those manifests are upstream-owned and byte-parity guarded,
  so the warnings are policy noise here, not work.

---

## a) FULLY DONE

1. **Complete findings inventory, with exact rule ids, files and lines.** Every
   tool was drilled with `--format finding` and the JSON payload extracted:
   `go-structure-linter` 23 (21 `testdata-directory`, `assets-directory`,
   `internal-directory`), `art-dupl` 14 findings / 7 groups, `branching-flow`
   17 unique findings, `flake-meta-checker` 5, `oxlint` 14, `todo-check` 1.
   Without this the rest would have been guesswork, because the summary prints
   only the first five lines per tool.

2. **7 branching-flow findings fixed in Go source** (all committed as `42d12e1`):

   - `ANTI_PATTERN_base-naming` — `pluginBase` renamed to `pluginIdentity`
     (`go/plugin.go`, `go/core.go`, `go/fiber.go`); the type's own doc comment
     already called it "the type erased runtime identity of a Plugin".
   - `FLAG_PARAM` ×2 — `Entry.update(opts EntryOptions, create, force bool)`
     replaced by an `updateMode` enum (`updateMerge`, `updateMergeForced`,
     `updateReplace`) in `go/loader/entry_lifecycle.go`; call sites in
     `go/loader/tree.go` and `go/loader/group.go` now read as intent. Verified
     that the 5 call sites only ever used 3 of the 4 bool combinations, which is
     why a 3-value enum is faithful and not a lossy rewrite.
   - `FLAG_PARAM` — `Manager.rollback(name, previous Registration, found bool,
     reloaded []string, cause error)` in `go/hmr/hmr.go` now takes
     `previous *loader.Registration` (nil = none), removing the positional bool.
   - `UNSAFE_TYPE_ASSERT` — `DecodeInto` in `go/loader/resolver.go` now uses the
     comma-ok form instead of a bare `raw.(C)` after the reflection check.
   - `PHANTOM-COLLISION` ×3 — `lbl` → `effectLabel` (`go/fiber.go`),
     `lbl` → `isolateLabel` (`go/context.go`, same abbreviation, not flagged but
     identical smell), `entry` → `entryName` in `validateIsolateLabels`
     (`go/loader/entry_options.go`), and `appendAttr`'s `prefix` parameter →
     `group` with the shadowed inner `group` → `members` (`go/slog.go`).

3. **Verified the Go port after those refactors:** `go vet ./...` clean,
   `go test ./...` green — `go`, `group`, `hmr`, `loader`, `timer` all `ok`,
   `examples/greeter` has no test files. No behavior change.

4. **Identified the suppression mechanisms each tool actually supports**, from
   the tools' own catalog/docs rather than by guessing:

   - `branching-flow`: `//nolint:branching-flow:<lane>` inline directives
     (`panic`, `phantom`, `composition`, `do`, `ro`) plus a
     `.branching-flow.yml` with `disabled_rules`; `BOOL_BLIND`,
     `FLAG_PARAM`, `IFACE_COMPLETE`, `SPLIT_BRAIN_INTERFACE`,
     `CONTEXT_PROPAGATION` and `NAKED_RETURN_GUARD` have **no** nolint support.
   - `art-dupl`: `// art-dupl:accept <reason>` in-source directives (5 lines
     above or on the clone range), `.art-dupl.json` (`threshold`,
     `excludePatterns`), and `art-dupl baseline` / `art-dupl check` for a count
     gate. BuildFlow's art-dupl provider reads the accept directives by
     default and exposes only a `threshold` option.
   - `go-structure-linter`: `.go-structure-linter.yaml` supports per-finding
     `id:` and `rule:` + `file:` glob suppressions with a required `reason`.
   - `flake-meta-checker`: no config; the findings must be fixed in `flake.nix`.

5. **Dependabot auto-fix reviewed**: the 8 new npm entries match the existing
   entry shape (weekly, `minor-and-patch` group, 5-PR limit) and cover the eight
   packages the rc.13 sync added.

6. **Evidence collected for the two config warnings that must not be
   "fixed" blindly**: `nixpkgs#dprint-plugins` exists but ships **older**
   plugins than the committed URLs (json 0.21.1 vs 0.23.0, markdown 0.20.0 vs
   0.22.1, dockerfile 0.3.3 vs 0.4.1), so switching to the store bundle would
   downgrade the formatter and risk a whole-tree reformat. The remote URLs are
   content-addressed and cached in `~/.cache/dprint`; accepting them is the
   defensible call.

---

## b) PARTIALLY DONE

1. **branching-flow: 7 of 17 fixed, 10 decided but not applied.**
   Decisions already made from source reading:

   | Finding                     | Site                                                           | Decision                                                                                                                                                                                                                            |
   | --------------------------- | -------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
   | `EXPLICIT_PANIC` ×4         | `go/typed.go` (On/Once dispatch guards)                        | Contract-bound: listener callbacks have no error channel; already pinned by `scripts/panic-allowlist.sh` (which counts `panic(` per file, so nolint comments are safe). Needs `//nolint:branching-flow:panic` + reason on all four. |
   | `INDEX_OUT_OF_RANGE`        | `go/logger.go:328`                                             | **False positive**: the loop guard `if format[i] != '%' \|\| i+1 >= len(format) { continue }` protects `format[i+1]`. Needs nolint + reason, not a rewrite.                                                                         |
   | `PHANTOM-TRANSPOSE`         | `go/loader/tree.go:272` (`Move(id, parentID string, pos int)`) | Real swap hazard, but branding ids ripples through the whole loader API and its config DSL. Accept with nolint + reason; optional typed-id refactor belongs in TODO_LIST.                                                           |
   | `ANTI_PATTERN_large-struct` | `go/fiber.go:55` (20 fields)                                   | Deliberate: the reference port's mutex-guarded state machine. Split would scatter invariants.                                                                                                                                       |
   | `BOOL_BLIND`                | `go/fiber.go:72` (4 bools)                                     | Deliberate: independent lifecycle flags under `core.mu`; a bitfield buys 3 bytes and costs readability. Correct call: `disabled_rules: [bool_blind]` with rationale (the rule has no nolint).                                       |
   | `IFACE_COMPLETE`            | `go/loader/watch.go:19` (`Watcher`)                            | Deliberate extension seam documented in the interface comment ("swap in an inotify/fsnotify implementation"); the analyzer ignores `_test.go`, so in-package fakes do not count. `disabled_rules: [iface_complete]`.                |

2. **art-dupl: triaged, extraction designed, nothing applied.**
   - Production (harmless, real fix): the ids-collection idiom is duplicated
     between `EntryGroup.Entries` (`go/loader/group.go:37`) and
     `EntryGroup.Stop` (`:126`). Plan: a `entryIDsLocked()` helper (both call
     sites already hold `t.mu`), then drop the second copy.
   - Test groups judged **acceptable with rationale**: `events_test.go:41` ↔
     `coverage_test.go:206` (Once + idempotent disposer are two distinct specs),
     `fiber_test.go:64` ↔ `stdctx_test.go:77` (reload dance, distinct
     assertions), `plugin_test.go:166` ↔ `root_test.go:60` (cleanup-count
     idiom), `hmr_test.go:20` ↔ `loader_test.go:15` (a `recorder` test double in
     two packages — sharing it needs a new test-support package), and
     `isolate_test.go:21/79`. `events_test.go:394` ↔ `:432` is the one group
     where a helper is clearly net-positive (two adjacent tests, same file, a
     domain name exists: "removed victim listener").
   - No `// art-dupl:accept` directives and no baseline written yet, so the 14
     findings still stand.

3. **dependabot**: another session extended the file for the 8 new packages, but
   the stale `/packages/utils` entry is still there although `packages/utils`
   was removed by the rc.13 sync. The file now lists 17 npm package directories
   for the 16 that exist (`ls packages/`), plus the root, `/go`, `/rust` and
   `github-actions` entries. Not fixed yet.

---

## c) NOT STARTED

1. `.go-structure-linter.yaml` suppressions for all 23 findings. The shape is
   already designed:
   - `assets-directory` — rule-level reason: the "static files" are 108 built
     JS outputs (`packages/**/lib`) plus `packages/core/bin.js`; this polyglot
     repo has no static-asset concept, and the linter walks paths BuildFlow
     already excludes.
   - `internal-directory` — rule-level reason: the Go port is one public
     `cordis` package by design (typed API parity, cross-package golden tests).
   - `testdata-directory` — file globs: `rust/target/**` (generated build
     artifacts), `rust/tests/golden.rs`, `zig/tests/golden.zig`,
     `go/loader/watch_golden_test.go` (test **sources** whose names contain
     "golden", not fixtures; fixtures already live in `go/loader/testdata/`).
     Nothing written yet, so 23 findings remain.

2. `flake.nix` meta fixes (5 findings): there is no shared meta helper; the
   `formatter` and `apps` meta blocks both lack `maintainers` and `platforms`,
   and the apps block lacks `mainProgram`. Plan: one `baseMeta` attrset in the
   `outputs` let block, plus `mainProgram = name;` in `mkTest`.

3. Documenting the upstream-owned findings (`oxlint` 14, `todo-check` 1). Both
   live in `packages/**`, which is byte-parity guarded against
   `.github/UPSTREAM_PIN`; "fixing" them would break the `upstream-parity` CI
   job. Correct disposition is a written policy line in AGENTS.md, not a code
   change. Not written.

4. AGENTS.md size (448 → ≤220). This is a real, actionable finding, and the
   `.go-structure-linter.yaml` `agent-config` suppression (expires 2027-01-06)
   explicitly predicts it: "until its long-tail sections move to docs/". Plan:
   move the per-language gotcha sections and the upstream-sync history to
   `docs/` files, keep load-bearing one-liners plus pointers inline, then delete
   the suppression so the rule stays armed. Not started.

5. Flake `shellHook` `GOCACHE` fix. The run's `env-guard` line proves
   `$HOME/.cache/cordis/go-build` does not exist and is rewritten on every run.
   Not edited (someone else's concern only in the sense that it is project
   config; it is still unfixed).

6. `formatter-fingerprint-drift`: the advice is `buildflow format` to re-verify
   under the new identity. Not run. If the warning survives a format run with
   two identical version strings, it is a BuildFlow reporting bug and should be
   filed per `verify-before-filing`.

7. Verification re-run. **No BuildFlow re-run has happened since any edit**, so
   every "fixed" claim above is LSP- and `go test`-verified, not gate-verified.

8. TODO_LIST.md entries for the items this session produced (typed loader ids,
   the accepted-duplication policy, the AGENTS.md split) — not written by this
   session (the file was touched by the concurrent skip-audit session).

---

## d) TOTALLY FUCKED UP

1. **My edits were swept into a commit authored by the auto-commit daemon, mixed
   with another session's work** (`42d12e1`): skip-audit `.buildflow.yml`
   rewrites, AGENTS.md/TODO_LIST changes, a 499-line status report from another
   session, plus my Go refactors, all under one message. The message also
   asserted the Go refactors were "verified by the port's test suite" **at a
   moment when no test had been run in this session**. I verified afterwards
   (green), so the claim is now true, but a commit message should never run
   ahead of its verification. Root cause: one worktree shared by two sessions
   with a commit-on-timer daemon; AGENTS.md documents the hazard ("one session
   per worktree … owns its uncommitted files absolutely") and it was violated.

2. **I started editing before freezing the finding list.** A concurrent session
   removed the `file-size-check` and `eslint-fix` skips and changed
   `.buildflow.yml` mid-triage, so the config my inventory was taken against no
   longer exists. The `go-structure-linter` and `branching-flow` findings are
   unaffected (they do not depend on `exclude`), but the run summary is now
   stale and must be reproduced before any "gate is clean" claim.

3. **I burned the first drill-down passes on parsing.** `buildflow -s … --format
   finding` interleaves human log lines with the JSON payload and appends the
   regression verdict after the closing brace, so `jq` failed on four captures
   before I cut the payload out with `sed`. Cheap lesson: strip to the first
   `^{` … last `^}` before parsing.

4. **Nothing was re-verified with the owning tool.** Not a correctness error in
   the code (tests are green), but the whole point of this exercise is the
   findings gate, and that gate has not been re-read since the first run.

---

## e) WHAT WE SHOULD IMPROVE

1. **Freeze a per-finding verdict table before touching code.** Columns: tool,
   rule, `file:line`, class (real bug / false positive / deliberate design /
   upstream-owned / config drift), action. The table is the work unit; without
   it a moving `.buildflow.yml` silently invalidates the plan.
2. **Verify with the owning tool, per cluster.** `go test` proves the refactor
   compiles and behaves; only `buildflow -s branching-flow` proves the finding
   is gone. Both are needed, in that order.
3. **Never let a daemon commit a half-finished program.** Snapshot `git status`
   - `git log -1` before and after every batch; if a commit lands that mixes
     scopes, say so explicitly rather than quietly inheriting it.
4. **Prefer the narrowest suppression the tool supports.** In-source directive >
   per-rule `disabled_rules` > whole-tool skip. Rule-level disables are only for
   rules with no nolint support and exactly one architectural reason
   (`bool_blind`, `iface_complete` here).
5. **Separate "tool is right" from "tool is wrong" in project memory.** The
   `rust/target` testdata hits, the `assets/` and `internal/` layout advice, the
   `format[i+1]` index hit and the `packages/**` oxlint/todo hits are all
   documented false-positive classes; each needs one line in AGENTS.md so the
   next session does not re-derive them.
6. **Do not treat the regression verdict as a code signal when every step is
   cold-cache-shaped.** Check for a `nix flake update`/cache rewrite in the same
   run before believing a 1900% slowdown.
7. **Check the fleet before inventing a pattern.** `pkgs.dprint-plugins` exists,
   but reading the version numbers changed the decision; the same "read the
   catalogue first" move gave the exact `//nolint:` and `art-dupl:accept`
   syntax instead of guessed suppressions.
8. **Keep the honest boundary between ports and upstream.** `packages/**` is
   parity-locked; two of the seven finding groups can only ever be documented,
   never fixed, and the report should say that up front rather than bury it.

---

## f) What we should get done next (prioritized)

1. Re-run `nix develop -c buildflow --build-mode full --log-level warn` to get a
   current findings baseline (the old summary is stale).
2. Apply the four `//nolint:branching-flow:panic` directives in `go/typed.go`
   with one shared reason (channel-less typed-event guards, pinned by the panic
   allowlist).
3. Add `//nolint:branching-flow:panic` to `go/logger.go:328` with the
   short-circuit guard named in the comment.
4. Add `//nolint:branching-flow:phantom` to `go/loader/tree.go:272` (swap
   hazard accepted; ids are loader-owned strings).
5. Write `.branching-flow.yml` with `disabled_rules: [bool_blind,
   iface_complete]` plus per-rule rationale comments.
6. Re-run `buildflow -s branching-flow` for both module scopes and confirm 17 →
   0 (or document the residue).
7. Extract `EntryGroup.entryIDsLocked()` and delete the duplicate in
   `go/loader/group.go:126`.
8. Extract the "removed victim listener" helper in `go/events_test.go` (the
   394/432 pair).
9. Add `// art-dupl:accept <reason>` to the five remaining accepted test groups,
   with a one-line rationale each.
10. Re-run `buildflow -s art-dupl`; require 14 → 0 or a fully annotated
    residue.
11. Write the `.go-structure-linter.yaml` suppressions (2 rule-level, 1 glob
    set) and re-run the linter until 23 → 0.
12. Add `baseMeta` (`license`, `homepage`, `maintainers`, `platforms`) to
    `flake.nix` and `mainProgram` to `mkTest`; re-run
    `buildflow -s flake-meta-checker`.
13. Fix the devShell `shellHook` to export the documented
    `$HOME/.cache/go-build` (and `mkdir -p` it) so `env-guard` stops rewriting.
14. Run `buildflow format` and re-check the formatter fingerprint warning.
15. Decide and document the dprint remote-plugin non-fix (nixpkgs bundle
    downgrades json 0.23.0 → 0.21.1, markdown 0.22.1 → 0.20.0, dockerfile
    0.4.1 → 0.3.3).
16. Write the upstream-owned disposition (oxlint 14, todo-check 1) into
    AGENTS.md.
17. Slim AGENTS.md to ≤220 lines: move TS/Zig gotchas, upstream-sync history and
    port-architecture detail into `docs/`, cut the duplicated rationale that new
    docs-health reports already carry.
18. Delete the `agent-config` suppression in `.go-structure-linter.yaml` once
    AGENTS.md fits.
19. Remove the stale `/packages/utils` dependabot entry.
20. Add the 8 rc.13 packages to the dependabot audit (done by the other session)
    and verify the file against `ls packages/`.
21. Update TODO_LIST.md: typed loader ids (`Move(id, parentID)`), accepted-dup
    policy, AGENTS.md split, flake meta.
22. File (or document) the `formatter-fingerprint-drift` same-version
    false-positive in BuildFlow, per `verify-before-filing`.
23. File the `go-structure-linter`-ignores-BuildFlow-exclude class upstream (it
    scans `rust/target` and `**/lib` that BuildFlow excludes).
24. Re-run the full buildflow and require the findings gate to be clean or every
    residue annotated.
25. Re-run `nix run .#test` (Go, Rust, Zig, markdown, panic allowlist) after all
    edits, since `go/` changed.
26. Re-run `golangci-lint` in `go/` (the 311-warning baseline is deliberate,
    confirm no new class was added by the renames).
27. Re-run `erraudit` in `go/`.
28. Re-run `bash scripts/panic-allowlist.sh` (counts must stay 1/6/2/17).
29. Check coverage is still ≥ the 90.3% re-baseline after the loader refactor.
30. Verify the Rust and Zig ports are untouched (no golden drift).
31. Decide whether the `art-dupl` accepted groups become a count gate
    (`.art-dupl-baseline.json`) instead of prose.
32. Consider `tool_options: {art-dupl: {threshold: …}}` — explicitly **rejected**
    as a fix (it would hide new same-size clones), record the rejection.
33. Add a short "finding-classes we do not fix" section to AGENTS.md
    (rust/target, lib/, packages/**, format[i+1]).
34. Add the concurrent-session rule to AGENTS.md repo-hygiene: never edit while
    another session is live; check `git log -1` between batches.
35. Make the status-report ritual record `git log -1` and `git status` at
    session start, so a daemon commit is visible in the report.
36. Consider a `make check`-free single command (`nix run .#test` is it) in
    README so the verification loop is one line.
37. Re-check the `nix flake check` wall time after caches warm; if it stays
    > 60 s, run `buildflow timings --regressions` for the real comparison.
38. Verify whether the `pnpm-update` "kept … in declared range" warnings can be
    silenced by declaring TS manifests out of scope (config, not code).
39. Add the `go-structure-linter` `internal/` decision to ROADMAP's open
    decisions if the ports ever grow non-public helpers.
40. Re-check the `docs/agents-md-size` limit against the crushed budget in other
    fleet repos (220 is fleet policy; the fork is the outlier).
41. Confirm `packages/core/bin.js` is upstream-tracked (it is named in the
    assets finding) before dismissing the class.
42. Review the other session's `.buildflow.yml` (`max_file_size: 800`,
    `eslint-fix` unskipped) against this session's findings — it changes what
    the next run reports.
43. Re-run `buildflow doctor` to confirm the cache-mount fix and binary
    freshness.
44. Record the `--format finding` JSON-extraction recipe in AGENTS.md (it is
    needed every time).
45. Re-verify the `oxlint` findings against `yarn lint` so the "upstream-owned,
    CI-green" claim has a fresh datapoint.
46. Check whether `todo-check`'s one hit is a real upstream TODO or a false
    positive on the word "async".
47. Decide if the fork should stop running `oxlint` inside BuildFlow at all
    (it duplicates `yarn lint` and only ever reports upstream files).
48. Add the "deliberate non-fix" records to `.buildflow.yml` comments where the
    knob lives, so the config explains itself.
49. Re-run the full buildflow once more after the doc slimming (doc-only changes
    can shift the markdown/dprint lanes).
50. Write the close-out report and update TODO_LIST/CHANGELOG per the repo
    ritual.

---

## g) Questions only you can answer

1. **AGENTS.md 448 → 220**: which sections are allowed to move into `docs/`?
   The two biggest blocks are the TS-workspace toolchain gotchas (TS 7 fatal
   twice, two-step build, fixture string-coupling) and the port-architecture +
   native-max API section. Moving them changes what an agent reads by default;
   keeping them means the size warning stays. Do you want them moved (and if so,
   is `docs/DEVELOPMENT.md` / `docs/PORT_ARCHITECTURE.md` acceptable file
   names), or is the 220-line budget not applicable to this fork?

2. **`packages/**` findings** (`oxlint` 14, `todo-check` 1): confirm the standing
   policy is "document only, never touch", since the `upstream-parity` CI job
   byte-guards those files. If yes, should I write that policy into AGENTS.md
   explicitly so no future session tries to fix them?

3. **Accepted test duplication**: do you prefer (a) in-source
   `// art-dupl:accept <reason>` directives per site, (b) a committed
   `.art-dupl-baseline.json` counted gate, or (c) extracting helpers even where
   the shared logic is shorter than the helper's signature? This decides whether
   the 6 accepted groups become visible comments or a machine-enforced count.

---

## Evidence / reproduction

- Drill-down captures (ephemeral, in `/tmp`): `gsl.json` (go-structure-linter),
  `bf-go.json` / `bf-root.json` (branching-flow), `dupl.json` + `dupl-clean.json`
  (art-dupl), `oxlint.json`, `todo.json`, `flake-meta.json`.
- Extraction recipe:
  `sed -n '/^{/,/^}/p' <capture>` then
  `jq -r '.findings[] | "\(.severity)\t\(.rule)\t\(.position.file):\(.position.line)\t\(.message)"'`.
- Verification actually run this session:
  `nix develop -c bash -c 'cd go && go vet ./... && go test ./...'` → all
  packages `ok`.
- Not run this session: any `buildflow` invocation after the edits, `nix run
  .#test`, `golangci-lint`, `erraudit`, coverage.
- Commit containing this session's code edits: `42d12e1` (mixed scope, see
  section d1).
