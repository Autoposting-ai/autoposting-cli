# Zero new tech debt
## Intended end state
Published packages link to their site and source, shipped dependencies have no known advisory, and one type checker and one linter are used.
## Real caller search
eslint: no caller, no config file, removed. The turbo lint task: no package had a lint script, removed. tsc: only two old plan documents mention it.
## Compatibility decision
No old script or alias was kept. Runtime API is unchanged.
## Shared-rule ownership
Lint rules live in one root file. Tool versions are pinned once, in the root manifest.
## Resulting product shape
Same commands (lint, typecheck, build, test) with working tools behind them.
## Verification
Type check passes, a planted type error fails it, and a planted unawaited promise fails lint. 1218 inherited lint findings in untouched files are report-only.
