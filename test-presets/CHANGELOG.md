# Test-presets changelog

## Unreleased

- Vitest preset, test only: the e2e test "SIGTERM/SIGINT to the parent kills the build and what it started" waited 5 s for the build's pid file and 3 s for the process to be gone, inside a 10 s test limit; on a loaded runner (about 10 CI runs in parallel) the wait ended with "Matcher did not succeed in time". Both waits now poll for the event (pid file written, process gone) with a 30 s bound and a 60 s test limit; the assertion is unchanged. No change to the package. Refs horizon-surveyor#451.

## 0.8.0 (2026-11-08)

Minor: adds `init/init.mjs` (the Nuxt/TS entry files, horizon-surveyor#387; not in an npm package, run from a checkout at this tag). The vitest preset's `package.json` also moves Playwright (devDependency 1.65.0, peer widened to `>=1.60.0 <1.66.0`); the gates and pytest packages are unchanged except their version.

- `init/init.mjs`: writes a Nuxt repo's entry files (lint and typecheck kinds, no test kind; `eslint.config.mjs` with `@nuxt/eslint-config` standalone only when the repo has none, D-510) and checks them; `--check` also requires the lint and typecheck gates and scripts to run eslint and `nuxt typecheck` or `vue-tsc`. It pins `@dfox288/test-gates` to its own checkout's version, so init run from a release tag needs no repin. `--check` applies Current's kinds-file and map rules (a duplicate key is a miss), requires the lint and typecheck kinds, the tools they run as dependencies, a `pnpm-workspace.yaml` that decides the `esbuild` and `unrs-resolver` builds and holds the release age (D-439), and a `pnpm-lock.yaml` that covers `package.json`; init writes no lockfile, the entry step makes it next (D-500). A kept workspace file that lacks a decision or the hold stops init with the lines to add. `package.json` keeps its indentation, line endings and key order. Not part of an npm package; run from a checkout. Refs horizon-surveyor#387, D-499.
- `init/init.mjs`, after the re-review of #49 (horizon-surveyor#387):
  - `--check` requires `pnpm-lock.yaml` to be made for `package.json`'s `packageManager`: from pnpm 12 on, a pinned `pnpm@X.Y.Z` must be named in the lockfile's first document (`packageManagerDependencies`), else `pnpm install --frozen-lockfile` exits 1 (`ERR_PNPM_FROZEN_LOCKFILE_WITH_OUTDATED_LOCKFILE`). Read statically; a lockfile made before init added `packageManager` is now a miss, not green.
  - `--check` decides only the `esbuild` and `unrs-resolver` builds, and the header and README now say so: a build another dependency of the repo has (`better-sqlite3`, `sharp`) is the repo's to decide and a static check cannot see it. Current accepts the entry commit only by building the dependency image from it (horizon-surveyor#388), not on `--check` alone.
  - The lines init gives for a kept `pnpm-workspace.yaml` go under `allowBuilds` or `minimumReleaseAgeExclude` when the file has that key in block form (a quoted key too); for a flow `{ }` or `[ ]`, or a scalar, init gives the key with its whole new value to put in place of the old one. Never a second key of the same name; both undecided builds come under one `allowBuilds` header.
  - Init's YAML reader refuses flow items with no comma between them (`['a' 'b']`, `{ a: true b: false }`), as pnpm and Current's `yaml` do; it read them as two items or one text before.
  - README, "Not checked": where init's YAML reader differs from Current's, and `package.json` formatting beyond indentation, line endings and key order.
- Vitest preset and the Nuxt fixture: Playwright 1.60.0 → 1.65.0 (devDependencies), because Playwright below 1.61.0 cannot install chromium on GitHub's ubuntu-26.04 runners; the vitest preset's `playwright` peer widens from `1.60.0` to `>=1.60.0 <1.66.0`, so an app on 1.60.0 need not move.

## 0.7.0 (2026-10-12)

Minor, not patch: horizon-surveyor#347 changes how the pytest plugin counts tests (a subtest is not a test), so an app's per-tier counts and floors can change at the repin. The vitest, gates and pytest packages all move to 0.7.0.

- Vitest preset, pre-commit hook: a `.nuxt/` path in a comment of the ESLint config or the tsconfig is no longer read as a file `nuxt prepare` must write (it refused the commit with 'did not write'); only paths in code count. Refs horizon-surveyor#337.
- Vitest preset, checks-map shape test: the glob matcher reads gitignore's backslash escape like Current's (the `ignore` package): `\[hive\]` is a literal `[hive]` directory, so `web/app/pages/\[hive\]/**` matches a file under it (it was read as a character class and matched `h`, `i`, `v`, `e`); `\*`, `\?`, `\]` and `\\` are literal too, and an unescaped `[…]` is still a class. Refs horizon-surveyor#338.
- Pytest preset, count guard: a subtest is not a test. pytest 9 reports each `self.subTest(...)` and `subtests.test(...)` as a `call` report of its test, and the plugin counted every one: tide's medium tier read 452 tests where pytest ran 396 items (pytest's own line for it says "56 subtests passed"). The test is counted by its own report; a failed subtest adds to `failed` (as in pytest's own summary), a skipped one stays in `skips` with its reason. **Behaviour:** a suite that uses subtests reads lower, to the number of items; a floor set from the old count may need a look at the repin. Refs horizon-surveyor#347.

## 0.6.0 (2026-10-10)

The open items of horizon-surveyor#83 (R198, R199, R203). All three packages move to 0.6.0. A repo gets each change by a
repin; the ones that change behaviour are marked.

- Vitest preset, `defineTestConfig`: a `globalSetup` passed through `test:` is kept (it was overwritten and dropped
  silently); the `e2e` option's own `globalSetup` runs first.
- Vitest preset: `sequence.groupOrder` is set by the preset (`unit` and `nuxt` 0, `e2e` 1), so two projects that differ in
  `maxWorkers` no longer make Vitest run 0 files. A different value in a project's `test:` is a config error. **Behaviour:**
  beacon drops its own `groupOrder`.
- Vitest preset, reporter: a run that executes 0 files and hit an unhandled error is red in every path: `[test-preset] FAIL`
  and exit 1, also under `--dangerouslyIgnoreUnhandledErrors`. The run summary has `unhandledErrors`, `tiers.*.failed`,
  `filtered` and `skips`.
- Vitest preset, small's guards: a retry in `unit` or `nuxt` (a test's `retry` option or `--retry`) is refused before the
  body runs, not failed after the run (it is refused when the test starts, not before the whole run: a test's own `retry`
  is only known once its file is collected). A relative fetch that `registerEndpoint` answers in-process is allowed in small
  (while registered); an unregistered relative URL, any absolute URL (the page's origin included) and a localhost port stay
  refused. The exact-hostname rule has a lookalike test (`127.0.0.1.example.com`, `localhost.example.com`, the database
  host with a suffix: refused in medium).
- Vitest preset, `/e2e`: the build is time-bounded. `runBuild` takes `timeoutMs` (default 10 minutes) and kills the
  command's whole process group; `buildOnce` takes `timeoutMs` (default 15 minutes) and rejects when the build has not
  finished. A global setup is otherwise unbounded in Vitest.
- Skipped tests have reasons: the Vitest reporter prints and records one `SKIPPED` line per skipped test (the `ctx.skip`
  text, the quarantine tag, a todo, or "no reason given"), the pytest plugin records `skips` the same way, and the gate
  script prints them, before the `=== gate summary ===` block so that block stays last, and shows the count on the GATE
  line: `GATE GREEN (quarantined: q, flaky: f, skipped: k)`. **Behaviour:** anything that matches the GATE line exactly needs
  the new field. Current reads the `=== gate summary ===` block (the tier lines) from the tail of the output, not the GATE line.
- Gate script: small and medium run in one Vitest process (`vitest run --project unit --project nuxt`) when both are asked
  for, and the counts are split by tier from the preset's summary; the unit files are collected once. **The `unit` and
  `nuxt` projects now run in one Vitest process** (0.5.x: `nuxt` in the medium tier's own process, `unit` in the small
  tier's and again, scanned, in the medium tier's); one log, `.tmp/gates/small-medium.log`, and a crash of the process is
  red for both tiers. Measured on a fixture of beacon's shape (592 small and 14 medium unit files, one run each, loaded
  host): 20 s (small 15 s + medium 5 s) against 15 s with the same counts; beacon's own figure of about 127 s of setup per
  process is from before the 0.5.0 scan and was not reproduced. **The static scan of 0.5.0 is gone** (`vitest list --tags-filter medium` and the
  `mediumFiles` cross-check): it existed to avoid collecting the unit project twice and is not needed when the run is
  shared. `--only=small` or `--only=medium` alone and the narrowed runs of R149 (`--related`, `--tests`, exit 66) are unchanged.
  A summary the gate cannot read is a red tier with the reason, and the GATE line is still printed.
- current-rules' own workflows run on `${{ vars.RUNNER_ANY || 'ubuntu-latest' }}` (#285, part 2).

## 0.5.2 (2026-10-09)

- Vitest preset, the commit hook: it makes `.nuxt/` itself (horizon-surveyor R161). A clone whose install ran without scripts
  has no `web/.nuxt/`, so every web commit was refused with `Cannot find module '.nuxt/eslint.config.mjs'`. The hook now reads
  the `.nuxt/...` paths that `eslint.config.*` (when a file to lint is staged) and `tsconfig.json` (when the typecheck runs)
  point at; if one is missing it prints one line, runs the project's `nuxt prepare` (offline, from `node_modules/.bin`), and
  then runs Prettier, ESLint and the typecheck as before. It runs once: the files exist for the next commit. If `nuxt` is not
  installed, prepare fails, or it does not write the file, the commit is refused naming prepare, its error and the file; never
  a silent skip. A repo with `.nuxt/` pays nothing, and a change that neither ESLint nor the typecheck sees (Markdown, JSON)
  never prepares. Nothing to change in a repo but the repin.
- pytest preset and gate script: version only, no change.

## 0.5.1 (2026-10-09)

- Vitest preset: the shape test as a one-line import file no longer stops the medium tier's static scan (horizon-surveyor#320).
  In 0.5.0 a test file that was only `import '@dfox288/test-preset-vitest/checks-map-test'` made `vitest list --tags-filter
  medium` fail with `No test suite found in file ...` (the scan reads a file's own source, and the test sat behind the
  import), so the test gate was red. `defineTestConfig`'s plugin now expands exactly that file into an `it` the scan sees; the
  test is one `it` (it was two), untagged. A file with anything else in it is unchanged. New export `./checks-map-body`
  (`checksMapTest`, the test's body). A repo's file stays one line; nothing to change but the repin.
- pytest preset, the commit hook: a repo's ruff table with several entries is honoured whole. 0.5.0 passed the repo's
  settings as one dotted `--config` override per key, and ruff keeps only the last override for a table, so a
  `[tool.ruff.lint.per-file-ignores]` with more than one entry applied only its last (a commit that plain `ruff check`
  passes was refused). A table of plain values (`per-file-ignores`, `isort`, `format`) is now passed as one inline table.
- pytest preset, the commit hook: the wiring is two lines. A first line, `git diff --cached ... | grep -q '\.py$' || exit 0`,
  ends a commit with no staged `.py` file before `uv` or ruff start, so a container without `uv` is not refused for a
  web-only commit; a `.py` commit there still fails loudly. README "Commit hooks" and `bindings/python.md` show it; a test reads the
  README block and commits through it.
- Gate script: version only, no change.

## 0.5.0 (2026-10-09)

Shared commit hooks, the gate script's narrowed runs and the shape test of `checks.map.yml` version 2 (horizon-surveyor#318;
rulings R110, R139, R142, R144). All three packages move to 0.5.0. A repo gets each piece by a repin; nothing changes for a
repo that uses none of them.

- Commit hooks, one per toolchain, shipped in the package a repo already pins (`README.md`, "Commit hooks"). Offline, no
  tests, formatted files re-staged, a partly staged file refused by name.
  - `@dfox288/test-preset-vitest`: `hooks/pre-commit` and the `dfox288-pre-commit` bin run Prettier and ESLint on the
    staged files and an incremental typecheck (`vue-tsc -b --noEmit` under project references). New export `./hook`.
  - `dfox288-test-preset`: the `dfox288-pre-commit` script runs `ruff format` and `ruff check` on the staged `.py` files
    with the settings shipped in `dfox288_test_preset/ruff.toml`; the repo's `[tool.ruff]` / `ruff.toml` overrides single
    keys. `ruff==0.16.10` is now a dependency of the package. No Python typecheck (R144).
- Gate script: `--related=<file>`, `--tests=<file>`, `--small-tests=`, `--medium-tests=`, `--large-tests=` (repeatable). A
  Vitest tier given `--related` runs `vitest related --run <files>` (a test file given runs itself); test paths alone
  run `vitest run <files>`; a narrowed tier is not scanned or floor-checked and, selecting nothing, is skipped with the
  changed files named, not red; a narrowed run in which no tier ran a test and nothing is red exits 66 (a mixed run
  stays 0), the contract of `selection.md`, "The gate script's arguments". `large` is never narrowed; `--raise-floors` is refused with either flag; `--related` on the
  pytest stack or on a `commands` tier is a usage error. A run without the flags is unchanged.
- Vitest preset: the shape test of `checks.map.yml` version 2. A repo's test file is
  `import '@dfox288/test-preset-vitest/checks-map-test'`; it is red on every rule of `selection.md`, "Checks of the file".
  New exports `./checks-map` and `./checks-map-test`; new dependency `yaml` (2.9.1).

## 0.4.1 (2026-10-09)

- pytest preset: the worker databases are made and dropped in a child process (ruling R133, from lookout#165). 0.4.0
  imported its own `pg8000` (and `scramp`, `asn1crypto`) into every xdist worker that had `TEST_DATABASE_URL`, so a repo
  that vendors its own driver ran its tests on the preset's and failed its vendor test (`asn1crypto loaded from outside
  _vendor`). Now `pg8000` stays a dependency of the package but is imported only in `python -I -m
  dfox288_test_preset.admin`, a child process; after the plugin's session start the three are not in the worker's
  `sys.modules`. A repo needs no change but the repin.
  - `create_database`, `drop_database` and `drop_databases_starting_with` keep their signatures and go through the same
    child process (the URL by environment, never on the command line or in an error message; a failure raises
    `dfox288_test_preset.db.DatabaseAdminError`). The child costs about 75 ms more per call than an in-process call (90 ms
    per create, 80 ms per drop, against a local Postgres): about 0.3 s per run. `open_test_schema` stays driverless.
  - `admin_connect` is no longer public (R140): no repo used it, and it imported the driver into its caller. The
    preset's own tests take the connection from `dfox288_test_preset.admin`.
  - The rule is in `README.md` ("Parallel runs"): the preset never imports its own dependencies into the process under
    test.
- gate script and Vitest preset: version only, no change.

## 0.4.0 (2026-10-09)

- pytest preset: parallel runs, from what lookout#164 learned (ruling R116). A repo gets all of it by a repin and removes
  its own xdist conftest parts (see `README.md`, "Parallel runs"). The package now depends on `pytest-xdist==3.8.0` and
  `pg8000==1.31.5` (the second only for the worker databases below; `open_test_schema` still takes the repo's driver).
  - A run that sets no `-n` runs as `-n auto --dist=worksteal`; `auto` is one worker per core, at least 4 and at most 6.
    `-n0`, an explicit `-n N`, `--dist=...`, `-p no:xdist` and `PYTEST_XDIST_AUTO_NUM_WORKERS` are the run's own say. A
    repo that must stay serial for now passes `-n0` (or `addopts`); a test that collides under parallel fails and is fixed
    (testing.md, "What a test may fake"; bindings/python.md, "Parallel runs").
  - The count guard is correct under xdist: each report carries its test's tier, `quarantine` and `protected` marks
    (`report.preset_marks`, from the markers in the worker), the controller counts from them, and only the controller
    writes the run summary. Before, the controller counted every test as small and a worker's partial summary could
    overwrite the file. The preset's private `_tiers` dict is gone: a repo's shim on it (lookout's `tests/conftest.py`)
    must be removed with the repin.
  - A database per worker: on an xdist worker with `TEST_DATABASE_URL` set, `dfox288_worker_<run>_<worker>` is created
    from `template0` at the worker's start, `TEST_DATABASE_URL` points at it for the worker and its subprocesses, and it
    is dropped `WITH (FORCE)` at the end; the controller drops a crashed worker's. Nothing is created without xdist or
    without the variable; a worker that cannot create its database errors its tests with the reason, never the URL. The
    role needs `CREATEDB`. New in `dfox288_test_preset.db`: `database_url`, `create_database`,
    `drop_database`, `drop_databases_starting_with`.
  - `dfox288_test_preset.net.free_port()`.
  - A test that sets its own timeout now fails in setup with the message instead of aborting the run as a usage error: a
    worker that raises while collecting takes an xdist run down with an INTERNALERROR and no message.
  - Not done: a template database a repo migrates once per worker (a test still migrates into its own schema); the
    Postgres service's `fsync=off` (Current's service, README).
- gate script and Vitest preset: version only, no change.

## 0.3.0 (2026-10-07)

- both presets: the shape-compare helper for outside-service fakes (`testing.md`, "What a test may fake": each fake has a
  contract check). It compares a fake's answer with a recorded real answer by shape, never by value: the kind of each
  value (null, boolean, number, string, array, object), the keys of each object, and the shape of an array's elements
  (every element is checked; a key some recorded elements lack is optional). Vitest: `@dfox288/test-preset-vitest/shape`
  exports `expectShape(actual, file)`, `shapeDiff(actual, recorded)`, `loadAnswer(file)`, `recordAnswer(file, answer)`.
  pytest: `dfox288_test_preset.shape` exports `expect_shape`, `shape_diff`, `load_answer`, `record_answer`. A mismatch
  lists every difference as `$.path: what`; a missing recording fails and is never created by a test run. The recording
  is a JSON file written only by `recordAnswer` / `record_answer`, which a repo calls from its own record command (the one
  that talks to the real service); that command is the explicit re-record. Nothing changes for a repo that does not
  import it.

## 0.2.0 (2026-10-06)

- vitest preset and gate script: Vitest 5. The peer `vitest` is `5.0.3` (exact, as before: the reporter and plugin use members
  Vitest does not type); an app repins `vitest`, `@vitest/ui` and `@vitest/coverage-v8` to 5.0.3 with it. Vitest 5 needs
  Node >= 22.12, Vite >= 6.4 and `@nuxt/test-utils` >= 4.3.2. Its default changes reach tests, not the preset: `clearMocks`
  is on, a happy-dom/jsdom window is mutable (`globalThis.navigator = ...` now throws, use `Object.defineProperty`), a
  hoisted `vi.mock` outside the top level throws, an unawaited `resolves`/`rejects` fails the test.
- gate script, Vitest stack: the medium run of the tag-selected projects (`unit` and the like; not `nuxt`, which already
  runs whole) is restricted to the files `vitest list --tags-filter medium --project <p> --json` names. That scan is
  static (about 2 s) and sets up no file, where `--tags-filter` on a run sets up every file of the project first (beacon:
  612 files to run 22). The run keeps its `--tags-filter`, so counts, floors, protected counts and the summary are the
  same as before. A `vitest list` that cannot start, exits non-zero or prints no JSON turns the tier red with the reason
  (`vitest list failed: ...`); a scan that finds no file runs nothing and the tier is red as a zero-test tier; neither
  falls back to a full run. The small tier is not scanned (it would save the setup of a few medium files, and a file
  whose tests are all generated, such as `it.each`, is invisible to the static scan). A medium test the scan cannot read (its tag
  set through a variable) is caught by a cross-check: the preset's run summary gains `mediumFiles` (files where the run
  saw a medium-tagged test in a unit-like project, skipped ones included), and when small and medium run together the
  medium gate is red, naming the files, if the scan did not select one of them. The scan is used only when the
  cross-check can run: with `--only=medium` alone, a `commands.small` override, or a summary without `mediumFiles` the
  medium run is not scanned (every file is collected, as before) and the gate says so in one line. A `commands.medium` override still
  replaces the whole selection.
- release: `presets-release.yml` publishes both npm packages to the private registry on a `presets-v*` tag; both `package.json`
  files carry `publishConfig.registry`. (horizon-surveyor#123)
- gate script, both stacks: a new gate `docs` (runs after `typecheck`, before the tiers). It compares the tree with its
  base (`--base=<ref>`, default `origin/main`; `docs.base` in `gates.config.json`) and is red when `README.md`,
  `docs/**/*.md` or `CLAUDE.md` still name, in backticks or as a link target, a path the diff removed or renamed, or a
  `package.json` / `pyproject` (`[project.scripts]`) script it removed or renamed. Each hit is
  `file:line: names <old>, which this change removed|renamed to <new>`. `--all` is the full scan: every backticked path
  in those files that is not in the tree (fenced blocks skipped). `docs.globs` adds doc files, `docs.ignore` keeps a
  name. With no base to compare against (no `--base`, no `origin/main`) and no `--changes`, the gate is red with
  `NOT MEASURED: no base to diff against (pass --base or --changes)`; it never falls back to the full scan. A failing
  `git merge-base` (no common ancestor, shallow history) and an explicit `--base` that does not resolve are the same
  red. `--changes=<file>` takes a `git diff --name-status -M` style list (`R<score>\told\tnew`, `D\tpath`) and needs
  no history (paths only: a script removal cannot be seen without the old package.json). A bare `<repo-name>/` in a
  doc does not count as a hit for a moved folder of that name; `docs.ignore` handles paths inside it. A repo gets the gate by repinning `@dfox288/test-gates`; its
  first run may be red on lines that were already stale, which the repin commit fixes. The rule is in
  `dfox288/standard.md`, "Docs and changelog". (horizon-surveyor#149)

## 0.1.5 (2026-10-05, never tagged: shipped in 0.2.0)

- rename: `presets/` is now `test-presets/`, and the release tag prefix is `test-presets-v*` (this release: `test-presets-v0.1.5`);
  `.github/workflows/presets.yml` and `presets-release.yml` are now `test-presets.yml` and `test-presets-release.yml`.
  Package names are unchanged. Nothing else changed; the versions are bumped to 0.1.5 to match the tag.
  Apps move from the GitHub tarball pins (`github:dfox288/current-rules#presets-v0.1.4&path:/presets/...`) to the
  registry versions (`0.1.5`); the pytest package stays a git dependency (`subdirectory = "test-presets/pytest"`,
  `tag = "test-presets-v0.1.5"`). (horizon-surveyor#183)

## 0.1.4 (2026-10-04)

- vitest preset: an untagged test in the `nuxt` project counts as medium, not small. A `nuxt` test boots Nuxt
  (`mountSuspended`), which `testing.md` calls medium ("an app or server booted in-process"). An untagged `unit` test is
  still small, and the `medium` tag still makes a `unit` test medium. The guards are unchanged: an untagged `nuxt` test
  still runs under the small guards (no network, writes only in the temp dir, no database), so one that needs those
  still carries the `medium` tag. `bindings/nuxt-ts.md` says the same.
  What an app does when it repins: its small floor drops by its `nuxt` test count and its medium floor rises by the
  same number, in the repin commit (the new count shows in the first gate run). The gate never raises a floor by hand.
  The gate script changes with it, so repin the preset and the gate script together: the small run covers the other
  projects (`--tags-filter '!medium'`), the medium run is two runs added into one summary (the other projects with
  `--tags-filter medium`, then the whole `nuxt` project), so what runs in a tier is what is counted in it.
  A repo whose `gates.config.json` sets its own `commands` must do the same split itself.
- both presets: the `protected` tag and marker descriptions follow the overseer-approval rule (the overseer approves
  changes; a removal or weakening needs an independent reviewer's check and is named in the item).
  (horizon-surveyor, testing.md tiers)

## 0.1.3 (2026-10-03)

- gate script, both presets: the gate summary reports the protected count per tier, one stable line per tier
  (`small: 437 tests, 41 protected`). The presets write `protected` per tier into the run summary (pytest: the
  `protected` mark on a test, its class or its module; Vitest: the `protected` tag, also inherited from a `describe`),
  so the count comes from the tier's own run. Reported only; floors are unchanged. A summary from an older preset
  prints `protected not reported`. A repo gets it by repinning both the preset and the gate script to the next tag.
  (horizon-surveyor#113)

## 0.1.2 (2026-10-03)

- vitest preset: the fetch guard resolves a relative URL against `globalThis.location` when there is one, then judges
  the host as before. A relative URL with no location stays refused; an absolute non-loopback URL is still refused in
  medium, and every fetch is still refused in small. (horizon-surveyor#81)
- pytest preset: the small tier's write guard judges the removal of a symlink (`os.remove`/`os.unlink`) by the link's
  own path, not by its target, so a test may remove a link it made inside its `tmp_path`. A write through a link to
  outside the allowed roots is still a violation. (horizon-surveyor#78)

## 0.1.1 (2026-10-03)

- pytest preset: the small tier's write guard allows importlib's atomic bytecode temp file
  (`__pycache__/<name>.pyc.<digits>`) as well as `__pycache__/<name>.pyc`, so a lazy stdlib import in a fresh
  interpreter no longer fails the test. No wider exemption: other names under `__pycache__` and a `.pyc.<digits>`
  name elsewhere are still violations. (horizon-surveyor#76)
