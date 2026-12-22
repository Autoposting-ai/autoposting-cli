# Gate timing

Head: 804494724edc7d713bd4ba0dbc8508f5680a2bc7
Script time: 8.9s
Phase time: 10s
Idle time: 308.1s
Budget: WITHIN_BUDGET

## Phases

| Phase | Name | Verdict | Seconds |
|---|---|---|---|
| 0 | preflight | PASS | 0 |
| 1 | spec | PASS | 0 |
| 2 | static | PASS | 3 |
| 3 | tests | PASS | 0 |
| 4 | regression | SKIP | 0 |
| 5 | review | PASS | 0 |
| 6 | zero-tech-debt | PASS | 0 |
| 7 | react-health | SKIP | 0 |
| 8 | security | PASS | 0 |
| 9 | adversarial | PASS | 0 |
| 10 | review-verification | PASS | 0 |
| 11 | final-verification | PASS | 7 |

## Commands

| Command | Seconds | Exit | Timed out |
|---|---|---|---|
| command | 7.9 | 0 | no |
| npm run typecheck | 0.2 | 0 | no |
| baseline-aware lint (HEAD) | 0.4 | 1 | no |
| baseline-aware lint (base) | 0.4 | 1 | no |

## Idle gaps

- 308.1s between phase 3 and phase 4

## Attempts

1 (current: 1797940615000-29017)
