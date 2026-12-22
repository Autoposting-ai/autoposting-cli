# Security evidence

HEAD: 804494724edc7d713bd4ba0dbc8508f5680a2bc7
Base: eb14203192d8f18f34cf7ef0bd2291fab3ad9f1a

## Scanner receipts (written by security-scan.sh)

### Versions

- gitleaks: gitleaks version 8.30.1
- semgrep: 1.180.0
- osv-scanner: osv-scanner version: 2.7.0
- trivy: Version: 0.76.0

### Verdicts

```
  ✓ gitleaks (secrets): clean
  ✓ semgrep (SAST): clean
  ✓ osv-scanner (deps): clean
  ✓ trivy fs: clean
  ✓ offline trust: no new blocking findings; runtime/signing coverage still requires Phase 8 evidence
  · osv: 0 new, 14 inherited from base (report-only)
  · trivy: 0 new, 1 inherited from base (report-only)
```

## Judgment

Scope: manifests, lock file, lint config. No source, auth, network or signing code changed.

| Control | Status | Applicability | Paths | Evidence | Attribution |
|---|---|---|---|---|---|
| 1 Runtime/trust inventory | PASS | dependency change | package-lock.json | ten shipped packages updated; all from registry.npmjs.org with integrity hashes; no deployment image in this repository | diff |
| 2 Compromised keys | N/A | no certificate in the diff | - | diff read | - |
| 3 Actual-client rejection | N/A | no TLS client or trust setting changed | - | diff read | - |
| 4 Verification bypasses | PASS | manifests | all changed files | no SSL bypass or insecure flag | diff |
| 5 Key generation | N/A | not in the diff | packages/sdk/src/client.ts:136 | inherited review note, file unchanged | base |
| 6 Validation regressions | N/A | no validation path changed | - | diff read | - |
| 7 Weak or reused keys | N/A | no key in the diff | - | secret scan clean | - |
| 8 Signing chains | N/A | no signing path changed | - | 88 packages had verified registry attestations | - |
| 9 Freshness | N/A | no certificate content to compare | - | the offline advisory data expired on 2026-11-21, so it proves nothing here | - |
| 10 Bounded proof | PASS | scanners | - | bounded scanner run at this HEAD | - |

Supply chain: no new install scripts. Shipped packages are at least seven days old. npm audit --omit=dev is 0 (was 9 packages).
STRIDE/OWASP: no new input, permission, secret or endpoint. A06 (vulnerable components) improves.
Fourteen osv and one trivy finding are inherited, in development tools only. Report-only.
