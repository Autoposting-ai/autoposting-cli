# Review verification at HEAD
| Finding | Verdict | Proof |
|---|---|---|
| package.json:12 type-aware flag may be skipped | WRONG | planted unawaited promise is reported |
| packages/cli/package.json:29 tsrs declared only in root | REAL_NON_BLOCKING | works in npm workspaces |
| packages/sdk/package.json:35 tsrs declared only in root | REAL_NON_BLOCKING | works in npm workspaces |
| packages/cli/package.json:43 typescript no longer called | REAL_NON_BLOCKING | dev only |
| oxlint.config.ts:5 repeats preset values | REAL_NON_BLOCKING | no effect on results |
| oxlint.config.ts:1 not type-checked | REAL_NON_BLOCKING | exercised by lint |
| package.json:19 preset wants Node 22.18 | REAL_NON_BLOCKING | warning only |
| package.json:12 lint is not in CI | REAL_NON_BLOCKING | inherited findings must be fixed first |
