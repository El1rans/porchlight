# Porchlight

Windows-only WPF app on .NET 10 (`net10.0-windows`). `Porchlight.Core` holds testable logic behind
interfaces; `Porchlight.App` holds views, view models and DI wiring. Details: `CONTRIBUTING.md`,
`docs/specs/00-engineering-standards.md`.

## Commands (PowerShell, repo root)
- Build: `dotnet build -c Release`. Warnings are errors (`TreatWarningsAsErrors`), so a warning fails the build.
- Test everything: `dotnet test -c Release`
- One project: `dotnet test --project tests/Porchlight.Core.Tests -c Release`
- One class: add `--filter-class "*AppDataPathsTests"` (also `--filter-method`, `--filter-namespace`).
  Tests run on Microsoft.Testing.Platform (xUnit v3, set in `global.json`), not VSTest:
  VSTest-era switches such as `--nologo` make test apps exit with "Zero tests ran".
- Coverage (exactly what CI runs; writes `TestResults/<guid>.cobertura.xml`, git-ignored):
  `dotnet test -c Release --coverage --coverage-output-format cobertura --coverage-settings coverage.config`
  Do not change `coverage.config`'s static instrumentation: dynamic (profiler) instrumentation
  makes `ProcessRunnerTests` hang.
- Publish (what CI/release use): `dotnet publish src/Porchlight.App -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -o publish`.
  Close the running app first and publish over the same exe: no `.old`/`.prev` copies.
- Before a PR: `git fetch origin && git rebase origin/main`, then build and test; both need 0 warnings, 0 errors.

## Test conventions
- Time: inject `TimeProvider` and use `FakeTimeProvider` (`Microsoft.Extensions.Time.Testing`). For
  background loops use `TimerCountingTimeProvider` (`tests/Porchlight.App.Tests/Features/Notifications/NotificationFakes.cs`)
  and wait until the loop has armed its timer before `Advance`, otherwise the advance is lost.
- Never sleep for a fixed time to let a background thread finish (flaky on CI, see #88). Poll with
  `BackgroundLoop.WaitUntilAsync(() => condition)` (10 s limit, same file) and assert afterwards.
- In async tests pass `TestContext.Current.CancellationToken` (xUnit v3).
- Code that only wraps a Windows API (WMI, registry, P/Invoke, tray/window plumbing) is not expected
  to be unit-tested; parsers, calculations, state machines, safety rules and view models are.
- Demo mode hides real DI bugs (0.2.0 crashed at startup with all tests green). When adding a
  service, also launch with only `PORCHLIGHT_DATA_DIR` set (real services, isolated folder).

## Running the app for checks (DEBUG builds only)
- `PORCHLIGHT_DEMO_DATA=1` swaps machine-reading services for fakes (`src/Porchlight.Core/**/Demo/`)
  and uses `%TEMP%\Porchlight-demo`. `PORCHLIGHT_DATA_DIR=<absolute path>` picks another data folder.
  Use these for any run or screenshot, and run with `-c Debug`.
- A Release build ignores both variables and uses the real `%APPDATA%\Porchlight`. Never run
  Release for tests or demos; settings.json was lost on 2026-10-01, before the isolation fix (#61).
  If you must touch the real folder, make a verified backup of `settings.json` first.
- Never commit a screenshot taken against the real PC (computer name, drives, installed apps).
  A page whose demo data is missing gets the fake extended, not the screenshot redacted.

## Git and releases
- Never commit to `main`. Branches `feat|fix|chore|docs|test/<short-name>`; Conventional Commits
  `type(scope): subject (#PR)`; PRs are squash-merged and the branch deleted. CI must be green.
- Docs-only PRs skip the Windows CI jobs (paths under `docs/`, `assets/`, `prototype/`, `*.md`, `.claude/`).
- Release: bump `<Version>` in `Directory.Build.props` (single source) together with `CHANGELOG.md`
  (heading exactly `## [X.Y.Z]`), PR `chore(release): bump version to X.Y.Z`, then tag `vX.Y.Z` on
  `main`. See `docs/RELEASING.md`. Releases are currently unsigned (SignPath pending).
- `.editorconfig` is enforced in the build: file-scoped namespaces, CRLF line endings.
- `prototype/` is reference-only and is not built.
