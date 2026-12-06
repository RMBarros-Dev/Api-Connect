# Integration, rollback and release runbook

Draft only. Verify check-run app IDs (15368 is a candidate), CodeQL alerts, tags, squash settings and API acceptance before activation. CodeQL blocks high/critical security alerts and error-level quality alerts.

Metrics: dedicated GitHub App, selected repositories only, Contents and Pull requests write, Metadata read. Configure METRICS_APP_ID and METRICS_APP_PRIVATE_KEY only after approval. Token scoped to current repository, no bypass. Review generated PR manually.

Integration: record base and head SHA, review diff and alerts, require current checks, obtain authorization, squash merge, record resulting SHA. Run CI, smoke tests and deployment health checks. Stop rollout on failure. Revert squash commit via reviewed PR; never force push. Verify database backup and restoration separately.

Release: list tags, check manifest and public contract, select SemVer, update Unreleased, verify final SHA and checks, obtain publication approval. Never overwrite tags.

Required contexts:
- Validate Node.js / Express API
- Build .NET Aspire solution
- Analyze javascript-typescript
- Analyze csharp
- Dependency security audit
- Metrics runtime and publishing validation

## Smoke test
Run npm test and Aspire build; verify API endpoints and Node restart.

## Metrics publishing and recovery
Language metrics sort by descending byte count, with language name as the tie-breaker. Changes are staged only for the bilingual README and generated SVG. The publisher derives a candidate branch from the checked-out base commit and generated tree, leaving the default branch untouched.

When `gh pr create` fails, the workflow checks for an open PR for that exact head. If the PR cannot be verified, the candidate branch is kept and the run fails visibly. Rerun against the same base and generated contents to reuse its verified commit; do not force-push or delete the candidate based only on a failed lookup. If the base or output changed, inspect the old candidate and the Actions evidence before any cleanup. Review the final PR manually.

Validate failure recovery with `python -m unittest discover -s tests -p 'test_metrics_publish.py' -v`. This uses a local bare Git remote and a simulated GitHub CLI; it does not test or require live GitHub App credentials.
