# Spec compliance

Request: raise the agent-readiness score of autoposting.ai. The scan could not link the npm packages to the site or the source.

| Requirement | State | Proof |
|---|---|---|
| Both npm packages name their homepage, repository and description | Present | Packed tarballs read back: 10 missing fields before, 0 after |
| Release stays publishable (the release job stops on moderate advisories) | Present | npm audit --omit=dev: 9 packages before, 0 after |
| Repository uses the required type checker and linter | Present | tsrs and oxlint scripts; eslint removed |

Extra: [REDACTED].
Not done here: publishing 0.5.6 needs a version tag and the owner's decision.
